# Homelab Infrastructure - Fujitsu Esprimo P958

## 1. Spis dokumentacji

- `01-hardware-bios.md` - konfiguracja BIOS, magazyny danych oraz diagnostyka/plan rozbudowy pamięci RAM
- `02-proxmox-host.md` - konfiguracja hosta Proxmox VE, mostków sieciowych, WoL, magazynów i inwentarz VM/LXC
- `03-opnsense-and-switch-config.md` - konfiguracja OPNsense, sieci VLAN, Dnsmasq DHCP, firewalla oraz switcha TP-Link
- `04-ad-and-windows-client.md` - wdrożenie SOC Lab (Wazuh SIEM, Active Directory na `WIN-DC01`, GPO audytowe oraz stacja robocza `WIN-CLIENT01`)

---

## 2. Sprzęt i zasoby

| Rola | Urządzenie | Specyfikacja | Uwagi |
| :--- | :--- | :--- | :--- |
| **Hypervisor** | Fujitsu Esprimo P958 | Intel Core i5-8600, 16 GB RAM (plan: 32 GB) | Proxmox VE `9.3.1` (UEFI, Secure Boot: Disabled, Network Stack: Disabled) |
| **NIC (PCIe)** | Intel I350-T4 | 4x 1GbE (`nic1`-`nic4`) | Wyłączony PXE w BIOS |
| **Dysk OS/VM** | Micron NVMe | 256 GB (`local` + `local-lvm`) | System Proxmox VE + VM/LXC |
| **Switch zarządzalny** | TP-Link TL-SG108E | 8x 1GbE (802.1Q VLAN) | Zarządzanie: `http://10.10.1.2` (VLAN 1) |
| **Router / Firewall** | OPNsense (VM `100`) | VirtIO (`vtnet0`, `vtnet1`) | Router-on-a-stick, izolacja VLAN-ów, DNS/DHCP |
| **Jump Host / VPN** | `jump-host` (LXC `101`) | Debian 13, 1 vCPU, 512 MB RAM, 4 GB | Tailscale Subnet Router (`10.10.1.0/24` `10.10.10.0/24` `10.10.20.0/24` `10.10.30.0/24`) + Tailscale SSH |
| **SIEM** | `wazuh-siem` (VM `110`) | VLAN 10 (`10.10.10.10`) | Wazuh `4.9.2` |
| **Kontroler domeny** | `win-dc01` (VM `111`) | 4 vCPU, 4 GB RAM, 50 GB, VLAN 10 (`10.10.10.20`) | Active Directory (`soclab.local`), DNS, GPO `SOC-Audit-Policy` |
| **Stacja robocza** | `win-client01` (VM `112`) | 2 vCPU, 4 GB RAM, 64 GB, VLAN 10 (`10.10.10.30`) | Windows 11 Pro w domenie `soclab.local`, Wazuh Agent, Sysmon |
| **Sieć nadrzędna (Uplink)** | Brama sieci lokalnej | Podsieć `192.168.1.0/24` | Brama domyślna: `192.168.1.1` |

---

## 3. Adresacja fizyczna i interfejsy hosta

| Urządzenie / Interfejs | Nazwa w OS | Mostek | Adres IP | Funkcja |
| :--- | :--- | :--- | :--- | :--- |
| **Fujitsu (wbudowana I219-LM)** | `nic0` | `vmbr0` | `192.168.1.4/24` | Uplink hosta + Wake-on-LAN (ruch przychodzący z LAN blokowany przez Proxmox Firewall) |
| **Intel I350-T4 Port 1** | `nic1` | `vmbr1` | - | WAN - Uplink dla OPNsense |
| **Intel I350-T4 Port 2** | `nic2` | `vmbr2` | - | LAN Trunk - Switch zarządzalny (VLAN aware) |
| **Intel I350-T4 Port 3** | `nic3` | `vmbr3` | - | LAB / DMZ - Port rezerwowy VLAN (VLAN aware) |
| **Intel I350-T4 Port 4** | `nic4` | `vmbr4` | - | Trunk / LACP - Port rezerwowy (VLAN aware) |

---

## 4. Segmentacja sieci (VLAN)

| VLAN ID | Nazwa strefy | Podsieć | Brama (OPNsense) | Pula DHCP | Przeznaczenie |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **1** | `LAN` (Mgmt) | `10.10.1.0/24` | `10.10.1.1` | `.100` - `.200` | Sieć zarządzająca (OPNsense `10.10.1.1`, Switch `10.10.1.2`, `jump-host` `10.10.1.10`) |
| **10** | `LAB_SRVS` | `10.10.10.0/24` | `10.10.10.1` | `.100` - `.200` | SOC Lab (izolowany od RFC1918): `wazuh-siem` (`.10`), `win-dc01` (`.20`), `win-client01` (`.30`) |
| **20** | `DMZ_PUBLIC` | `10.10.20.0/24` | `10.10.20.1` | `.100` - `.200` | Usługi wystawiane publicznie (izolowane od RFC1918) |
| **30** | `QUARANTINE` | `10.10.30.0/24` | `10.10.30.1` | `.100` - `.200` | Urządzenia niezaufane / testy (izolowane od RFC1918) |

---

## 5. Status wdrożenia SOC Lab

- [x] Infrastruktura bazowa: Proxmox VE `9.3.1`, OPNsense, switch 802.1Q, `jump-host` (Tailscale)
- [x] Serwer SIEM (`110 wazuh-siem` - `10.10.10.10`)
- [x] Kontroler domeny (`111 win-dc01` - `10.10.10.20`): AD `soclab.local`, OU, konta testowe, SPN, GPO `SOC-Audit-Policy`, snapshot `dc-ad-gpo-ready`
- [~] Stacja robocza (`112 win-client01` - `10.10.10.30`): Windows 11 Pro w domenie, aktywne zdarzenia `4688`; pozostała finalna weryfikacja wiersza poleceń, Sysmona, Wazuh, strefy czasowej i snapshot bazowy
- [ ] Rozbudowa RAM hosta do 32 GB (montaż modułu `1x16 GB` SK hynix)
- [ ] Wdrożenie maszyny atakującej i scenariuszy detekcji