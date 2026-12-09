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
```

---

## 4. Mirroring ruchu sieciowego (`tc`) dla NSM
- Wdrożono skrypt `/usr/local/sbin/nsm-mirror.sh` oraz regułę `udev` `/etc/udev/rules.d/99-nsm-mirror.rules`, automatycznie odtwarzającą lustro po każdym uruchomieniu lub restarcie maszyn wirtualnych.
- Mirroring obejmuje ruch `ingress` z interfejsów `tap100i1` (OPNsense na `vmbr2`), `tap111i0`, `tap112i0`, `tap113i0` oraz `tap115i0`, kierowany akcją `mirred egress mirror` na interfejs `tap114i1` (mostek `vmbr99`, interfejs `ens19` na `nsm-sensor`).
- Zastosowanie wyłącznie kierunku `ingress` przechwytuje ruch East-West (wewnątrz VLAN 10) i North-South (między VLAN/WAN) bez duplikowania pakietów.

---

## 5. Zarządzanie przestrzenią dyskową i kopiami zapasowymi
- **Rozdział dysków VM (zapobieganie przepełnieniu `local-lvm`):**
  - `local-lvm` (NVMe, 152.04 GB): `100 opnsense-fw` (`32 GiB`), `111 win-dc01` (`50 GiB`), `112 win-client01` (`64 GiB`) - łącznie `146 GiB` (poniżej fizycznego limitu puli).
  - `scratch-ssd` (SATA SSD, 120 GB): `110 wazuh-siem` (`50 GiB`), `114 nsm-sensor` (`40 GiB`).
  - `tank-mirror` (ZFS Mirror HDD): `113 kali-lab` (`50 GiB`).
- **TRIM / Discard:** na dyskach maszyn wirtualnych włączono opcje `Discard` (`discard=on`) oraz `SSD emulation` (`ssd=1`). W systemach Linux stosowane jest `fstrim -av`, a w Windows potwierdzono aktywny TRIM w czasie rzeczywistym na warstwie NTFS (`fsutil behavior query DisableDeleteNotify` zwraca `0`).
- **Snapshoty vs VZDump:** na szybkich nośnikach SSD/NVMe utrzymywany jest maksymalnie 1 snapshot bazowy na maszynę (w celu uniknięcia blokowania zwalniania bloków w `LVM-Thin`), natomiast pełne kopie zapasowe (`ZSTD`) przechowywane są na dysku `backups-1tb`.