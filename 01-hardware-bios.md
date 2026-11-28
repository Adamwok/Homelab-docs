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

## 2. Magazyny danych (stan i plan)

| Dysk | Pojemność | Stan | Docelowa konfiguracja w Proxmox |
| :--- | :--- | :--- | :--- |
| **Micron NVMe** (`/dev/nvme0n1`) | 256 GB | Podpięty | `ext4` / `LVM-Thin` - System Proxmox VE + VM/LXC |
| **2x HDD SATA** | 2x 500 GB | Odpięte | ZFS Mirror (RAID 1, ~500 GB) - dane masowe |
| **1x HDD SATA** | 1000 GB (7200 RPM) | Odpięty | `ext4` (Directory) - kopie zapasowe VZDump, ISO, szablony |
| **1x SSD SATA** | 120 GB | Odpięty | `ext4` lub `LVM-Thin` - magazyn roboczy / scratch |