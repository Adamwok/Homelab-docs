# Konfiguracja Proxy APT, Maszyny Atakującej (`kali-lab`) i Sensora NSM (`nsm-sensor`)

## 1. Proxy APT (`LXC 102`, `proxy-ts`)

- **Sieć:** VLAN 20 (`DMZ_PUBLIC`), statyczny adres `10.10.20.10`, port `3142`.
- **Usługa:** `apt-cacher-ng` obsługująca cache pakietów APT dla maszyn laboratoryjnych.
- **Tunelowanie HTTPS:** w konfiguracji `apt-cacher-ng` ustawiono `PassThroughPattern: .*`, umożliwiając pobieranie kluczy GPG, reguł Suricata (`suricata-update`) oraz paczek z repozytoriów HTTPS (Wazuh, Zeek).

---

## 2. Maszyna atakująca (`VM 113`, `kali-lab`)

### Konfiguracja systemu i sieci
- **System:** Kali Linux ze środowiskiem graficznym Xfce, strefa czasowa `Europe/Warsaw`, aktywny `qemu-guest-agent`, dysk `50 GiB` przeniesiony na `tank-mirror` w celu odciążenia puli NVMe i `scratch-ssd`.
- **Sieć (statyczna, VLAN 10):**
  - IP: `10.10.10.50/24`
  - Brama domyślna: `10.10.10.1`
  - DNS: `10.10.10.20` (`soclab.local`)
- **Dostęp zdalny:** SSH oraz RDP (`xrdp` + `xrdp-sesman`, użytkownik `xrdp` w grupie `ssl-cert`).

### Narzędzia i weryfikacja
- **Narzędzia pod scenariusze Active Directory:** `netexec`, `evil-winrm`, `impacket-scripts`, `ldap-utils`, `smbclient` oraz rozpakowana lista słów `/usr/share/wordlists/rockyou.txt`.
- **Weryfikacja izolacji:** potwierdzono brak dostępu z VLAN 10 do sieci zarządzającej (`10.10.1.1`) oraz interfejsu hosta Proxmox (`192.168.1.4:8006`).
- **Kopia bazowa:** wyczyszczono pamięć podręczną APT, odłączono nośnik ISO i utworzono snapshot w Proxmox: `clean-base` (bez RAM).

---

## 3. Sensor NSM (`VM 114`, `nsm-sensor`)

### Zasoby VM i konfiguracja bazowa
- **Specyfikacja:** 2 vCPU (`host`), 4 GB RAM, dysk `40 GB` na `scratch-ssd` (`discard=on`, `ssd=1`, pełna partycja `/` bez LVM), maszyna `q35`, aktywny `qemu-guest-agent`.
- **System:** Ubuntu `26.04.1` LTS Server, strefa czasowa `Europe/Warsaw`, proxy APT skonfigurowane na `http://10.10.20.10:3142` (z obejściem `DIRECT` dla `download.opensuse.org` w `/etc/apt/apt.conf.d/99zeek-direct`).
- **Interfejsy sieciowe (Proxmox Firewall wyłączony na obu):**
  - `ens18` (`net0`, `vmbr2`, VLAN Tag `10`): `10.10.10.40/24`, brama `10.10.10.1`, DNS `10.10.10.1`, domena wyszukiwania `soclab.local` - zarządzanie i komunikacja z SIEM.
  - `ens19` (`net1`, `vmbr99`, bez tagu VLAN, IPv4/IPv6 wyłączone): interfejs nasłuchowy.
- **Konfiguracja karty nasłuchowej (`nsm-nic.service`):** usługa systemd uruchamiająca `ens19` w trybie `PROMISC` oraz wyłączająca sprzętowy offloading (`rx`, `tx`, `sg`, `tso`, `ufo`, `gso`, `gro`, `lro`) w celu poprawnej rekonstrukcji strumieni TCP.
- **Weryfikacja lustra ruchu:** potwierdzono odbiór lustrzanych pakietów z hosta `pve` na interfejsie `ens19` za pomocą `tcpdump`.

### Suricata (IDS)
- **Wersja i reguły:** Suricata `8.0.3` z zestawem reguł pobranym przez `suricata-update` (konfiguracja zweryfikowana przez `suricata -T`).
- **Kluczowe ustawienia (`/etc/suricata/suricata.yaml`):**
  - `HOME_NET: "[10.10.10.0/24,10.10.20.0/24,10.10.30.0/24]"`
  - `af-packet`: `interface: ens19`, filtr BPF `not (host 10.10.10.10 and (port 1514 or port 1515))` (wykluczenie ruchu telemetrii agentów Wazuh)
  - `vlan.use-for-tracking: false` (spójne śledzenie sesji dla pakietów z tagiem 802.1Q i bez tagu)

### Zeek LTS (metadane sieciowe JSON)
- **Wersja i konfiguracja:** `zeek-lts` (`9.0.2`), nasłuch na `ens19`, definicje podsieci w `/opt/zeek/etc/networks.cfg`.
- **Format i filtrowanie (`/opt/zeek/share/zeek/site/local.zeek`):**
  - Logowanie JSON: `@load policy/tuning/json-logs.zeek`
  - Filtr przechwytu: `redef PacketFilter::default_capture_filter = "not (host 10.10.10.10 and (port 1514 or port 1515))";`
- **Nadzór i rotacja:** zadanie cron w `/etc/cron.d/zeek` uruchamiające `/opt/zeek/bin/zeekctl cron` co 5 minut.

### Wazuh Agent (`4.9.2`) i wysyłka logów
- **Instalacja:** `wazuh-agent=4.9.2-1` (zablokowany przed aktualizacją przez `apt-mark hold`), podpięty do managera `10.10.10.10` (status `active` w panelu Wazuh).
- **Źródła logów JSON dodane w `/var/ossec/etc/ossec.conf` (`<log_format>json</log_format>`):**
  - `/var/log/suricata/eve.json`
  - `/opt/zeek/logs/current/conn.log`
  - `/opt/zeek/logs/current/dns.log`
  - `/opt/zeek/logs/current/http.log`
  - `/opt/zeek/logs/current/ssl.log`
  - `/opt/zeek/logs/current/kerberos.log`
  - `/opt/zeek/logs/current/notice.log`

### Weryfikacja i kopia bazowa
- Potwierdzono status `active` agenta `nsm-sensor` oraz napływ zdarzeń w panelu Wazuh (`Discover`).
- Odłączono nośnik ISO w Proxmox i utworzono snapshot bazowy VM 114: `nsm-ready` (bez RAM).