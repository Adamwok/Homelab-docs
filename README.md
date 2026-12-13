# Homelab Infrastructure - Fujitsu Esprimo P958

## Architektura sieci

```mermaid
flowchart TD
    INET["Internet / Home LAN<br/>192.168.1.0/24 (GW: 192.168.1.1)"]

    subgraph PVE ["Proxmox VE 9.3.1 (pve.lan)"]
        HOST["Host Mgmt (vmbr0 / nic0)<br/>192.168.1.4/24"]
        OPN["OPNsense Firewall (VM 100)<br/>WAN: 192.168.1.63 (vmbr1)<br/>LAN Trunk: vmbr2 (802.1Q)"]
        SW["TP-Link TL-SG108E<br/>Switch 802.1Q (10.10.1.2)"]
        MIRROR["vmbr99 (NSM Mirror Sink)<br/>tc ingress mirror"]

        subgraph VLAN1 ["VLAN 1 - MGMT (10.10.1.0/24)"]
            JUMP["jump-host (LXC 101)<br/>10.10.1.10 / Tailscale VPN"]
        end

        subgraph VLAN10 ["VLAN 10 - LAB_SRVS (10.10.10.0/24, RFC1918 Blocked)"]
            WAZUH["wazuh-siem (VM 110)<br/>10.10.10.10<br/>Wazuh 4.9.2 SIEM"]
            DC["win-dc01 (VM 111)<br/>10.10.10.20<br/>AD soclab.local / DNS / Sysmon / PS 4104"]
            CLIENT["win-client01 (VM 112)<br/>10.10.10.30<br/>Win11 / Sysmon / PS 4104 / Wazuh Agent"]
            NSM["nsm-sensor (VM 114)<br/>10.10.10.40 (ens18)<br/>Suricata 8.0.3 / Zeek / Wazuh Agent"]
            KALI["kali-lab (VM 113)<br/>10.10.10.50<br/>Attacker VM (No Internet)"]
        end

        subgraph VLAN20 ["VLAN 20 - DMZ_PUBLIC (10.10.20.0/24)"]
            PROXY["proxy-ts (LXC 102)<br/>10.10.20.10:3142<br/>apt-cacher-ng (Whitelist)"]
        end

        subgraph VLAN30 ["VLAN 30 - QUARANTINE (10.10.30.0/24)"]
            QUAR["Izolowana strefa testowa"]
        end
    end

    INET --> HOST
    INET --> OPN
    OPN <-->|Trunk 802.1Q| SW
    OPN --> VLAN1
    OPN --> VLAN10
    OPN --> VLAN20
    OPN --> VLAN30

    OPN -.->|Syslog 514/UDP| WAZUH
    DC -.->|Security + Sysmon + PS 4104| WAZUH
    CLIENT -.->|Security + Sysmon + PS 4104| WAZUH
    NSM -.->|Suricata eve.json + Zeek JSON| WAZUH

    OPN -.->|tc mirror| MIRROR
    DC -.->|tc mirror| MIRROR
    CLIENT -.->|tc mirror| MIRROR
    KALI -.->|tc mirror| MIRROR
    MIRROR ==>|ens19 PROMISC| NSM
```

---

## 1. Spis dokumentacji

| Dokument | Zakres |
| :--- | :--- |
| [01-hardware-bios.md](./01-hardware-bios.md) | Konfiguracja BIOS, magazyny danych oraz konfiguracja pamięci RAM (32 GB) |
| [02-proxmox-host.md](./02-proxmox-host.md) | Konfiguracja hosta Proxmox VE, mostków sieciowych, WoL, mirroringu ruchu (`tc`) oraz optymalizacji dysków |
| [03-opnsense-and-switch-config.md](./03-opnsense-and-switch-config.md) | Konfiguracja OPNsense, sieci VLAN, Dnsmasq DHCP, firewalla, syslogu do SIEM oraz switcha TP-Link |
| [04-ad-and-windows-client.md](./04-ad-and-windows-client.md) | Wdrożenie SOC Lab (Wazuh SIEM, Active Directory na `WIN-DC01`, GPO audytowe oraz stacja robocza `WIN-CLIENT01`) |
| [05-kali-and-nsm-sense.md](./05-kali-and-nsm-sense.md) | Wdrożenie `proxy-ts`, maszyny atakującej `kali-lab` oraz sensora NSM (`nsm-sensor` z Suricata, Zeek i Wazuh Agent) |

---

## 2. Testowane incydenty (SOC)

| ID | Raport | Technika MITRE ATT&CK | Źródła detekcji | Werdykt | Data |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **#01** | [Próba ataku Kerberoasting](./incidents/01-kerberoasting-kali/01-kerberoasting-kali.md) | `T1558.003` (Kerberoasting) | Wazuh SIEM (`Event ID 4769`), Suricata IDS (`SID 2019922`) | True Positive (Attempted / Blocked by KDC) | 2026-12-13 |

---

## 3. Sprzęt i zasoby

| Rola | Urządzenie | Specyfikacja | Uwagi |
| :--- | :--- | :--- | :--- |
| **Hypervisor** | Fujitsu Esprimo P958 | Intel Core i5-8600, 32 GB RAM | Proxmox VE `9.3.1` (UEFI, Secure Boot: Disabled, Network Stack: Disabled) |
| **NIC (PCIe)** | Intel I350-T4 | 4x 1GbE (`nic1`-`nic4`) | Wyłączony PXE w BIOS |
| **Dysk OS/VM** | Micron NVMe | 256 GB (`local` + `local-lvm` 152.04 GB) | System Proxmox VE + kluczowe VM (`opnsense-fw`, `win-dc01`, `win-client01`) i LXC |
| **Dysk SSD Roboczy** | SSD SATA | 120 GB (`scratch-ssd`) | VM wymagające wysokiego IOPS (`wazuh-siem`, `nsm-sensor`) |
| **Macierz HDD** | 2x HDD SATA | 2x 500 GB (`tank-mirror` ZFS RAID 1) | VM doraźne (`kali-lab`) + dane masowe |
| **Switch zarządzalny** | TP-Link TL-SG108E | 8x 1GbE (802.1Q VLAN) | Zarządzanie: `http://10.10.1.2` (VLAN 1) |
| **Router / Firewall** | OPNsense (VM `100`) | VirtIO (`vtnet0`, `vtnet1`), 32 GiB (`local-lvm`) | Router-on-a-stick, izolacja VLAN-ów, DNS/DHCP, zdalny syslog do Wazuh (`514/UDP`, od `info` w górę) |
| **Jump Host / VPN** | `jump-host` (LXC `101`) | Debian 13, 1 vCPU, 512 MB RAM, 4 GB | Brama zdalnego dostępu i routingu do podsieci VLAN (`10.10.1.0/24` - `10.10.30.0/24`) |
| **APT Proxy** | `proxy-ts` (LXC `102`) | VLAN 20 (`10.10.20.10:3142`) | `apt-cacher-ng` z białą listą domen HTTPS (`PassThroughPattern`) i `BindAddress` dla Tailscale + VLAN 20 |
| **SIEM** | `wazuh-siem` (VM `110`) | 4 vCPU, 6 GB RAM, 50 GiB (`scratch-ssd`), VLAN 10 (`10.10.10.10`) | Wazuh `4.9.2`, wyłączone CVE (`vd_updater`), alert FIM + próg dysku 75%, własne reguły Zeek NSM i Kerberoasting (`local_rules.xml`) |
| **Kontroler domeny** | `win-dc01` (VM `111`) | 4 vCPU, 4 GB RAM, 50 GiB (`local-lvm`), VLAN 10 (`10.10.10.20`) | Active Directory (`soclab.local`), DNS, GPO `SOC-Audit-Policy`, Sysmon64, PowerShell `4104` |
| **Stacja robocza** | `win-client01` (VM `112`) | 2 vCPU, 4 GB RAM, 64 GiB (`local-lvm`), VLAN 10 (`10.10.10.30`) | Windows 11 Pro w domenie `soclab.local`, Wazuh Agent, Sysmon, PowerShell `4104`, TRIM (`DisableDeleteNotify = 0`), snapshot `baseline-client-sysmon` |
| **Maszyna atakująca** | `kali-lab` (VM `113`) | 50 GiB (`tank-mirror`), VLAN 10 (`10.10.10.50`) | Kali Linux (Xfce, RDP/xrdp), narzędzia AD, DNS `soclab.local`, APT przez `proxy-ts`, blokada Internetu na OPNsense, snapshot `clean-base` |
| **Sensor NSM** | `nsm-sensor` (VM `114`) | 2 vCPU, 4 GB RAM, 40 GiB (`scratch-ssd`), VLAN 10 (`10.10.10.40`) + `vmbr99` | Ubuntu `26.04.1` LTS, Suricata `8.0.3`, Zeek LTS (`ignore_checksums = T`, logi AD: SMB/LDAP/NTLM/DCE-RPC), Wazuh Agent `4.9.2`, snapshot `nsm-ready` |
| **Sieć nadrzędna (Uplink)** | Brama sieci lokalnej | Podsieć `192.168.1.0/24` | Brama domyślna: `192.168.1.1` |

---

## 4. Adresacja fizyczna i interfejsy hosta

| Urządzenie / Interfejs | Nazwa w OS | Mostek | Adres IP | Funkcja |
| :--- | :--- | :--- | :--- | :--- |
| **Fujitsu (wbudowana I219-LM)** | `nic0` | `vmbr0` | `192.168.1.4/24` | Uplink hosta + Wake-on-LAN (ruch przychodzący z LAN blokowany przez Proxmox Firewall) |
| **Intel I350-T4 Port 1** | `nic1` | `vmbr1` | - | WAN - Uplink dla OPNsense |
| **Intel I350-T4 Port 2** | `nic2` | `vmbr2` | - | LAN Trunk - Switch zarządzalny (VLAN aware) |
| **Intel I350-T4 Port 3** | `nic3` | `vmbr3` | - | LAB / DMZ - Port rezerwowy VLAN (VLAN aware) |
| **Intel I350-T4 Port 4** | `nic4` | `vmbr4` | - | Trunk / LACP - Port rezerwowy (VLAN aware) |
| **Wirtualny mostek lustrzany** | - | `vmbr99` | - | NSM Mirror Sink - izolowany mostek nasłuchowy dla `nsm-sensor` |

---

## 5. Segmentacja sieci (VLAN)

| VLAN ID | Nazwa strefy | Podsieć | Brama (OPNsense) | Pula DHCP | Przeznaczenie |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **1** | `LAN` (Mgmt) | `10.10.1.0/24` | `10.10.1.1` | `.100` - `.200` | Sieć zarządzająca (OPNsense `10.10.1.1`, Switch `10.10.1.2`, `jump-host` `10.10.1.10`) |
| **10** | `LAB_SRVS` | `10.10.10.0/24` | `10.10.10.1` | `.100` - `.200` | SOC Lab (izolowany od RFC1918): `wazuh-siem` (`.10`), `win-dc01` (`.20`), `win-client01` (`.30`), `nsm-sensor` (`.40`), `kali-lab` (`.50`) |
| **20** | `DMZ_PUBLIC` | `10.10.20.0/24` | `10.10.20.1` | `.100` - `.200` | Usługi współdzielone/DMZ (izolowane od RFC1918): `proxy-ts` (`.10`) |
| **30** | `QUARANTINE` | `10.10.30.0/24` | `10.10.30.1` | `.100` - `.200` | Urządzenia niezaufane / testy (izolowane od RFC1918) |

---

## 6. Status wdrożenia SOC Lab

- [x] Infrastruktura bazowa: Proxmox VE `9.3.1`, OPNsense (z odfiltrowanym syslogiem do SIEM), switch 802.1Q, `jump-host`, `proxy-ts` (`apt-cacher-ng` z białą listą HTTPS)
- [x] Rozbudowa RAM hosta do 32 GB (montaż modułu `1x16 GB` SK hynix) oraz optymalizacja rozkładu dysków (`local-lvm`, `scratch-ssd`, `tank-mirror`, `Discard`, `ssd=1`)
- [x] Serwer SIEM (`110 wazuh-siem` - `10.10.10.10`): Wazuh `4.9.2`, migracja na `scratch-ssd`, zabezpieczenie przed przepełnieniem `vd_updater`, monitorowanie zajętości dysku, własne reguły Zeek NSM i Kerberoasting (`local_rules.xml`)
- [x] Kontroler domeny (`111 win-dc01` - `10.10.10.20`): AD `soclab.local`, OU, konta testowe, SPN, GPO `SOC-Audit-Policy`, Sysmon64, PowerShell `4104`, snapshot `dc-ad-gpo-ready`
- [x] Stacja robocza (`112 win-client01` - `10.10.10.30`): Windows 11 Pro w domenie, aktywny TRIM, wiersz poleceń `4688`, Sysmon, PowerShell `4104`, Wazuh Agent, snapshot `baseline-client-sysmon`
- [x] Maszyna atakująca (`113 kali-lab` - `10.10.10.50`): Xfce, RDP (`xrdp`), narzędzia AD, DNS `soclab.local`, APT przez `proxy-ts`, blokada Internetu na OPNsense, dysk na `tank-mirror`, snapshot `clean-base`
- [x] Sensor NSM (`114 nsm-sensor` - `10.10.10.40`): mirroring `tc` na `vmbr99`, Suricata `8.0.3`, Zeek LTS (`ignore_checksums = T`, rozszerzone logi AD: SMB/LDAP/NTLM/DCE-RPC), Wazuh Agent `4.9.2`, snapshot `nsm-ready`
- [ ] Realizacja scenariuszy detekcji i testów ataków AD