# Konfiguracja Hosta Proxmox VE

## 1. Dane podstawowe
- **Wersja:** Proxmox VE `9.3.1`
- **Hostname (FQDN):** `pve.lan`
- **Pamięć RAM:** `32 GB` DDR4
- **Adres fizyczny (`vmbr0`):** `192.168.1.4/24` (brama `192.168.1.1`, ruch przychodzący zablokowany przez firewall)

---

## 2. Repozytoria APT
- Wyłączono płatne repozytoria `pve-enterprise` oraz `ceph-tentacle` (`enterprise`).
- Dodano darmowe repozytorium `pve-no-subscription`.

---

## 3. Konfiguracja sieci i mostków (`/etc/network/interfaces`)
- Włączono przypięcie nazw interfejsów (*Interface Name Pinning*):
  - `nic0` - wbudowana karta Intel I219-LM.
  - `nic1`-`nic4` - porty karty PCIe Intel I350-T4.
- Zarezerwowano IP `192.168.1.4` na serwerze DHCP sieci domowej.

### Mostki Linux Bridge

| Mostek | Port fizyczny | VLAN aware | Funkcja |
| :--- | :--- | :--- | :--- |
| `vmbr0` | `nic0` | Nie | Uplink hosta Proxmox VE (`192.168.1.4/24`) + Wake-on-LAN |
| `vmbr1` | `nic1` | Nie | WAN - Uplink dla OPNsense |
| `vmbr2` | `nic2` | **Tak** | LAN Trunk - połączenie ze switchem TP-Link TL-SG108E (Port 1) |
| `vmbr3` | `nic3` | **Tak** | LAB / DMZ - port rezerwowy VLAN |
| `vmbr4` | `nic4` | **Tak** | Trunk / LACP - port rezerwowy |
| `vmbr99` | brak (`bridge-ports none`) | Nie | NSM Mirror Sink - izolowany mostek lustrzany dla `nsm-sensor` (`VM 114`) |

### Wake-on-LAN (`nic0`)
Wymuszenie nasłuchu Magic Packet (`wol g`) na `nic0` poprzez pakiet `ethtool`:
```text
iface nic0 inet manual
    post-up /sbin/ethtool -s nic0 wol g