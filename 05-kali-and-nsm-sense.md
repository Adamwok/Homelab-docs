# Konfiguracja Proxy APT, Maszyny Atakującej (`kali-lab`) i Sensora NSM (`nsm-sensor`)

## 1. Proxy APT (`LXC 102`, `proxy-ts`)

- **Sieć:** VLAN 20 (`DMZ_PUBLIC`), statyczny adres `10.10.20.10`, port `3142`.
- **Usługa:** `apt-cacher-ng` obsługująca cache pakietów APT dla maszyn laboratoryjnych.
- **Nasłuch (`BindAddress`):** w `/etc/apt-cacher-ng/zzz-tailscale.conf` skonfigurowano nasłuch na interfejsie Tailscale oraz VLAN 20 (`BindAddress: 100.78.105.3 10.10.20.10`).
- **Kontrola tunelowania HTTPS (`PassThroughPattern`):** w `/etc/apt-cacher-ng/acng.conf` ograniczono metodę `CONNECT` wyłącznie do jawnej białej listy domen repozytoriów na porcie `443` (uniemożliwiając wykorzystanie `proxy-ts` jako otwartego proxy przez `kali-lab`):
  ```text
  PassThroughPattern: ^(packages\.wazuh\.com|rules\.emergingthreats\.net|download\.opensuse\.org|kali\.download|pkgs\.tailscale\.com):443$
  ```

---

## 2. Maszyna atakująca (`VM 113`, `kali-lab`)

### Konfiguracja systemu i sieci
- **System:** Kali Linux ze środowiskiem graficznym Xfce, strefa czasowa `Europe/Warsaw`, aktywny `qemu-guest-agent`, dysk `50 GiB` przeniesiony na `tank-mirror` w celu odciążenia puli NVMe i `scratch-ssd`.
- **Sieć (statyczna, VLAN 10):**
  - IP: `10.10.10.50/24`
  - Brama domyślna: `10.10.10.1`
  - DNS: `10.10.10.20` (`soclab.local`)
- **Proxy APT:** skonfigurowano `/etc/apt/apt.conf.d/00proxy` z wpisem `Acquire::http::Proxy "http://10.10.20.10:3142";`, co umożliwia aktualizację pakietów HTTP przez `proxy-ts` przy zachowaniu blokady bezpośredniego wyjścia do Internetu.
- **Dostęp zdalny:** SSH oraz RDP (`xrdp` + `xrdp-sesman`, użytkownik `xrdp` w grupie `ssl-cert`).

### Narzędzia i weryfikacja
- **Narzędzia pod scenariusze Active Directory:** `netexec`, `evil-winrm`, `impacket-scripts`, `ldap-utils`, `smbclient` oraz rozpakowana lista słów `/usr/share/wordlists/rockyou.txt`.
- **Weryfikacja izolacji:**
  - Potwierdzono brak dostępu z VLAN 10 do sieci zarządzającej (`10.10.1.1`) oraz interfejsu hosta Proxmox (`192.168.1.4:8006`).
  - Potwierdzono blokadę bezpośredniego wyjścia `kali-lab` do Internetu przez OPNsense (`curl -m 5 https://example.com` -> timeout).
  - Potwierdzono odrzucanie nieautoryzowanego tunelowania HTTPS przez `proxy-ts` (`curl -I -x http://10.10.20.10:3142 https://example.com` -> `403 CONNECT denied`) przy poprawnym działaniu `sudo apt update`.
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
- **Format, filtrowanie i sumy kontrolne (`/opt/zeek/share/zeek/site/local.zeek`):**
  - Logowanie JSON: `@load policy/tuning/json-logs.zeek`
  - Filtr przechwytu: `redef PacketFilter::default_capture_filter = "not (host 10.10.10.10 and (port 1514 or port 1515))";`
  - Obsługa ruchu VirtIO z lustra `tc`: `redef ignore_checksums = T;` (zapobiega odrzucaniu pakietów East-West z nieobliczonymi sumami kontrolnymi TX przed analizatorami AD: Kerberos, LDAP, SMB, NTLM).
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
  - `/opt/zeek/logs/current/smb_mapping.log`
  - `/opt/zeek/logs/current/smb_files.log`
  - `/opt/zeek/logs/current/dce_rpc.log`
  - `/opt/zeek/logs/current/ntlm.log`
  - `/opt/zeek/logs/current/ldap.log`
  - `/opt/zeek/logs/current/ldap_search.log`

### Weryfikacja i kopia bazowa
- Potwierdzono status `active` agenta `nsm-sensor` oraz napływ zdarzeń Suricata i Zeek (w tym `ldap_search.log`, `ntlm.log`, `smb_mapping.log` z regułami `100603`, `100605`, `100607`) w panelu Wazuh (`Discover`).
- Odłączono nośnik ISO w Proxmox i utworzono snapshot bazowy VM 114: `nsm-ready` (bez RAM).