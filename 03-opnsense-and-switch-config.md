# Konfiguracja Sieci - OPNsense i Switch TP-Link TL-SG108E

## 1. Maszyna wirtualna OPNsense (`VMID 100`, `opnsense-fw`)

### Interfejsy i adresacja
- **`vtnet0` (`WAN`, mostek `vmbr1`):** adres z sieci domowej (`192.168.1.63`).
- **`vtnet1` (`LAN`, mostek `vmbr2`):** statyczny adres `10.10.1.1/24` (untagged VLAN 1 - sieć zarządzająca).
- **Podinterfejsy VLAN na `vtnet1` (`Interfaces -> Devices -> VLAN`):**
  - `vlan01` (Tag `10`, `LAB_SRVS`): `10.10.10.1/24`
  - `vlan02` (Tag `20`, `DMZ_PUBLIC`): `10.10.20.1/24`
  - `vlan03` (Tag `30`, `QUARANTINE`): `10.10.30.1/24`
- **Proxmox Firewall na VM 100:** wyłączony na obu kartach sieciowych (`net0`, `net1`).
- **Zdalny dostęp VPN:** wtyczka VPN została odinstalowana z OPNsense; rolę bramy zdalnego dostępu pełni dedykowany kontener LXC `101` (`jump-host`).

### Ustawienia systemowe dla środowiska wirtualnego
- **Offloading (`Interfaces -> Settings`):** zaznaczono wszystkie trzy opcje wyłączające sprzętowe odciążanie:
  - `Disable hardware checksum offload` (CRC)
  - `Disable hardware TCP segmentation offload` (TSO)
  - `Disable hardware large receive offload` (LRO)
- **Routing zwrotny WAN (`Firewall -> Settings -> Advanced`):** zaznaczono `Disable reply-to` (`Disable reply-to on WAN rules`), aby zapewnić stabilną komunikację SSH z podsieci `192.168.1.0/24`.

---

## 2. Usługi DNS i DHCP w OPNsense

### Unbound DNS (`Services -> Unbound DNS -> General`)
- Aktywny jako główny resolver DNS na porcie **53** dla wszystkich interfejsów VLAN.

### Dnsmasq DHCP (`Services -> Dnsmasq DNS & DHCP`)
- Wykorzystywany wyłącznie jako serwer DHCP dla sieci LAN i VLAN (usługa **Kea DHCP** pozostaje wyłączona, aby uniknąć konfliktu na porcie UDP 67).
- **Listen Port (DNS):** ustawiony na **`0`** (brak konfliktu z Unbound DNS).
- **Aktywne pule DHCP:**
  - `LAN` (VLAN 1): `10.10.1.100` - `10.10.1.200`
  - `LAB_SRVS` (VLAN 10): `10.10.10.100` - `10.10.10.200`
  - `DMZ_PUBLIC` (VLAN 20): `10.10.20.100` - `10.10.20.200`
  - `QUARANTINE` (VLAN 30): `10.10.30.100` - `10.10.30.200`
- **Adresacja hostów statycznych:**
  - `LAB_SRVS` (VLAN 10): ręczna adresacja statyczna w systemach operacyjnych w zakresie `10.10.10.10` - `10.10.10.50` (`wazuh-siem`, `win-dc01`, `win-client01`, `nsm-sensor`, `kali-lab`), poza zakresem dynamicznym DHCP.
  - `DMZ_PUBLIC` (VLAN 20): statyczny adres `10.10.20.10` dla kontenera `proxy-ts` (`apt-cacher-ng`).

---

## 3. Reguły zapory sieciowej i izolacja

### Zestaw reguł na interfejsie `LAB_SRVS` (VLAN 10)
Reguły przetwarzane od góry w następującej kolejności:

| Kolejność | Akcja | Protokół | Źródło | Cel | Port docelowy | Logowanie | Opis |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **1** | `Pass` | `TCP/UDP` | `LAB_SRVS network` | `This Firewall` | `53` (`domain`) | Nie | Dostęp klientów VLAN do lokalnego resolvera DNS w OPNsense |
| **2** | `Pass` | `TCP` | `LAB_SRVS network` | `10.10.20.10/32` | `3142` | Nie | Dostęp do lokalnego cache APT (`proxy-ts`) |
| **3** | `Block` | `any` | `LAB_SRVS network` | `RFC1918_Private` | `any` | **Tak** | Całkowita izolacja od pozostałych VLAN-ów, sieci LAN (`10.10.1.0/24`) i WAN (`192.168.1.0/24`) |
| **4** | `Block` | `any` | `10.10.10.50/32` | `any` | `any` | **Tak** | Zablokowanie bezpośredniego ruchu `kali-lab` do Internetu |
| **5** | `Pass` | `any` | `LAB_SRVS network` | `any` | `any` | Nie | Zezwolenie na wyjście do Internetu dla pozostałych hostów VLAN 10 |

### Zestaw reguł na interfejsach `DMZ_PUBLIC` (VLAN 20) oraz `QUARANTINE` (VLAN 30)
Reguły przetwarzane od góry w następującej kolejności:

| Kolejność | Akcja | Protokół | Źródło | Cel | Port docelowy | Opis |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **1** | `Pass` | `TCP/UDP` | `<VLAN> network` | `This Firewall` | `53` (`domain`) | Dostęp klientów do lokalnego resolvera DNS w OPNsense |
| **2** | `Block` | `any` | `<VLAN> network` | `RFC1918_Private` | `any` | Całkowita izolacja między VLAN-ami, od sieci LAN (`10.10.1.0/24`) i WAN (`192.168.1.0/24`) |
| **3** | `Pass` | `any` | `<VLAN> network` | `any` | `any` | Zezwolenie na wyjście do internetu |

---

## 4. Zdalne logowanie (Syslog -> Wazuh SIEM)

Skonfigurowano przekierowanie logów systemowych i zapory w `System -> Settings -> Logging / targets` (`Remote`):
- **Cel i transport:** `10.10.10.10`, port `514`, protokół `UDP(4)` (`Wazuh SIEM`).
- **Format:** BSD Syslog (RFC3164, opcja `RFC5424` odznaczona dla pełnej kompatybilności z dekoderami Wazuha); `Suppress duplicate messages` odznaczone.
- **Poziomy (`Levels`):** `info`, `notice`, `warn`, `error`, `critical`, `alert`, `emergency` (wyłączony poziom `debug`).
- **Aplikacje (`Applications`):** zawężone m.in. do `audit` (uwierzytelnianie SSH/Web GUI), `filterlog` (zdarzenia zapory) oraz `lighttpd`, co całkowicie wyeliminowało szum generowany przez `devd` oraz `cron`.
- **Weryfikacja:** potwierdzono czysty strumień `filterlog` w `syslog.log` na `nsm-sensor` oraz indeksowanie zdarzeń z `OPNsense.internal` w Wazuh Discover.

---

## 5. Konfiguracja switcha TP-Link TL-SG108E (`http://10.10.1.2`)

Włączono tryb **802.1Q VLAN** oraz zapisano konfigurację w pamięci trwałej (`System -> Save Config`).

### Tablica VLAN 802.1Q

| VLAN ID | Nazwa | Porty Tagged (Trunk) | Porty Untagged (Access) |
| :--- | :--- | :--- | :--- |
| **1** | `Default` (Mgmt) | - | `1`, `8` |
| **10** | `LAB_SRVS` | `1` | `2`, `3` |
| **20** | `DMZ_PUBLIC` | `1` | `4`, `5` |
| **30** | `QUARANTINE` | `1` | `6`, `7` |

### Przypisanie portów fizycznych i PVID (`802.1Q PVID Setting`)

| Port | Tryb | PVID | Przeznaczenie |
| :--- | :--- | :--- | :--- |
| **Port 1** | Trunk | `1` | Uplink do Proxmox VE (`nic2` / `vmbr2`) - Untagged VLAN 1, Tagged VLAN 10, 20, 30 |
| **Port 2-3** | Access | `10` | Urządzenia fizyczne w sieci `LAB_SRVS` (`10.10.10.0/24`) |
| **Port 4-5** | Access | `20` | Urządzenia fizyczne w sieci `DMZ_PUBLIC` (`10.10.20.0/24`) |
| **Port 6-7** | Access | `30` | Urządzenia fizyczne w sieci `QUARANTINE` (`10.10.30.0/24`) |
| **Port 8** | Access | `1` | Awaryjny port zarządzający (`10.10.1.0/24`) |

---

## 6. Kopie zapasowe stanu bazowego
- **Proxmox Snapshot (`VM 100`):** wykonano migawkę dysku (bez RAM) dla czystego punktu przywracania.
- **OPNsense:** eksport konfiguracji XML (`System -> Configuration -> Backups`).
- **Switch TP-Link:** zapis konfiguracji (`System -> Save Config`) oraz kopia lokalna (`Backup Config`).

