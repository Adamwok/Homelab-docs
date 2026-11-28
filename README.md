# Homelab Infrastructure - Fujitsu Esprimo P958

## 1. Spis dokumentacji

- `01-hardware-bios.md` - konfiguracja BIOS i plan magazynów danych
- `02-proxmox-host.md` - konfiguracja hosta Proxmox VE, mostków sieciowych, WoL, offloadingu, Tailscale, Proxmox Firewall oraz kontenera zarządzającego `jump-host`
- `03-opnsense-and-switch-config.md` - konfiguracja OPNsense, sieci VLAN, Dnsmasq DHCP, firewalla oraz switcha TP-Link

---

## 2. Sprzęt i zasoby

| Rola | Urządzenie | Specyfikacja | Uwagi |
| :--- | :--- | :--- | :--- |
| **Hypervisor** | Fujitsu Esprimo P958 | Intel Core i5-8600, 16 GB RAM | Proxmox VE (UEFI, Secure Boot: Disabled, Network Stack: Disabled) |
| **NIC (PCIe)** | Intel I350-T4 | 4x 1GbE (`nic1`-`nic4`) | Wyłączony PXE w BIOS |
| **Dysk OS/VM** | Micron NVMe | 256 GB (`ext4` / `LVM-Thin`) | System Proxmox VE + VM/LXC |
| **Switch zarządzalny** | TP-Link TL-SG108E | 8x 1GbE (802.1Q VLAN) | Zarządzanie: `http://10.10.1.2` (VLAN 1) |
| **Router / Firewall** | OPNsense (VM `100`) | VirtIO (`vtnet0`, `vtnet1`) | Router-on-a-stick, izolacja VLAN-ów, DNS/DHCP |
| **Jump Host / VPN** | `jump-host` (LXC `101`) | Debian 13, 1 vCPU, 512 MB RAM, 4 GB | Tailscale Subnet Router (`10.10.1.0/24`) + Tailscale SSH |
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
| **1** | `LAN` (Mgmt) | `10.10.1.0/24` | `10.10.1.1` | - | Sieć zarządzająca (OPNsense `10.10.1.1`, Switch `10.10.1.2`, `jump-host` `10.10.1.10`) |
| **10** | `LAB_SRVS` | `10.10.10.0/24` | `10.10.10.1` | `.100` - `.200` | Serwery i usługi labowe (izolowane od RFC1918) |
| **20** | `DMZ_PUBLIC` | `10.10.20.0/24` | `10.10.20.1` | `.100` - `.200` | Usługi wystawiane publicznie (izolowane od RFC1918) |
| **30** | `QUARANTINE` | `10.10.30.0/24` | `10.10.30.1` | `.100` - `.200` | Urządzenia niezaufane / testy (izolowane od RFC1918) |

