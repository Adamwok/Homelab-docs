# Konfiguracja Sprzętowa i BIOS - Fujitsu Esprimo P958

## 1. Ustawienia BIOS

### Power
* **Power Failure Recovery:** `Always On` (automatyczny start po przywróceniu napięcia)
* **USB/PS2 Power:** `Always On` (stałe zasilanie 5V po wyłączeniu PC)
* **USB Type-C Connector Power Limit:** `max. 3A / 15W`
* **Wake-Up Resources -> LAN:** `Enabled` (obsługa Wake-on-LAN na wbudowanym porcie I219-LM)
* **Wake On LAN boot:** `Boot Sequence`

### Security
* **Secure Boot:** `Disabled`

### Advanced
* **Network Stack:** `Disabled` (wyłączenie rozruchu PXE na karcie Intel I350-T4 w celu skrócenia czasu POST)

### Boot
* **Boot Option #1:** `proxmox` (dysk NVMe `/dev/nvme0n1`)

---

## 2. Magazyny danych i alokacja zasobów

| Dysk | Pojemność | Stan | Konfiguracja w Proxmox i przeznaczenie |
| :--- | :--- | :--- | :--- |
| **Micron NVMe** (`/dev/nvme0n1`) | 256 GB | Aktywny | `local` (`ext4`) + `local-lvm` (`LVM-Thin`, 152.04 GB) - System Proxmox VE + kluczowe VM (`opnsense-fw`, `win-dc01`, `win-client01`) i kontenery LXC |
| **1x SSD SATA** | 120 GB | Aktywny | `scratch-ssd` (`Directory`) - maszyny wymagające wysokiego IOPS (`wazuh-siem`, `nsm-sensor`) |
| **2x HDD SATA** | 2x 500 GB | Aktywny | `tank-mirror` (ZFS Mirror / RAID 1, ~500 GB) - maszyny doraźne (`kali-lab`) oraz dane masowe |
| **1x HDD SATA** | 1000 GB (7200 RPM) | Aktywny | `backups-1tb` (`ext4`, Directory) - pełne kopie zapasowe VZDump (`ZSTD`), obrazy ISO, szablony |

---

## 3. Pamięć RAM

* **Stan obecny:** 32 GB DDR4 w trybie Dual Channel (rozbudowa z 16 GB zrealizowana przez montaż pojedynczego modułu **SK hynix 16 GB DDR4-2400 CL17 2Rx8 UDIMM (`HMA82GU6AFR8N-UH`)** obok dwóch modułów 8 GB).
* **Usterka sprzętowa:** Gniazdo `DIMM CHB2` na płycie głównej (Fujitsu D3602-A15) nie wykrywa modułów pamięci po czyszczeniu slotu oraz weryfikacji pinów podstawki LGA 1151.
* **Obsadzenie slotów (32 GB, Dual Channel):**
  * `DIMM CHA1`: 8 GB
  * `DIMM CHA3`: 8 GB
  * `DIMM CHB4`: 16 GB
  * `DIMM CHB2`: pusty (uszkodzony)