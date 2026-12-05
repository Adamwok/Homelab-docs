# Konfiguracja SOC Lab - Active Directory i Stacja Robocza Windows

## 1. Hosty w sieci `LAB_SRVS` (VLAN 10 - `10.10.10.0/24`)

| VMID | Hostname | Adres IP | Rola | System / Wersja |
| :--- | :--- | :--- | :--- | :--- |
| `110` | `wazuh-siem` | `10.10.10.10/24` | Serwer SIEM | Wazuh `4.9.2` |
| `111` | `win-dc01` | `10.10.10.20/24` | Kontroler domeny (`soclab.local`) + DNS | Windows Server |
| `112` | `win-client01` | `10.10.10.30/24` | Stacja robocza w domenie | Windows 11 Pro (`pl-pl`, build `26300`) |
| `113` | `kali-lab` | `10.10.10.50/24` | Maszyna atakująca / testy AD | Kali Linux (Xfce, RDP/SSH) |
| `114` | `nsm-sensor` | `10.10.10.40/24` | Sensor NSM (Suricata, Zeek, Wazuh Agent) | Ubuntu `26.04.1` LTS |

---

## 2. Kontroler domeny (`WIN-DC01`, `10.10.10.20`)

### Struktura Active Directory (`soclab.local`)
- **Jednostki organizacyjne (OU):**
  - `OU=Workstations,DC=soclab,DC=local`
  - `OU=CorpUsers,DC=soclab,DC=local`
  - `OU=CorpAdmins,DC=soclab,DC=local`
- **Konta domenowe:**
  - `j.kowalski` (`CorpUsers`, `Domain Users`) - standardowe konto użytkownika stacji roboczej.
  - `admin.wsparcia` (`CorpAdmins`, `Domain Admins`, ustawiony atrybut SPN dla SQL) - konto do scenariuszy eskalacji uprawnień i Kerberoastingu.

### Audyt i zasady grupy (`SOC-Audit-Policy`)
Polityka GPO podpięta pod główny poziom domeny `soclab.local` ze statusem `Enforced`:
- **Security Options:** wymuszenie nadpisywania kategorii audytu przez podkategorie (`Force audit policy subcategory settings to override audit policy category settings`).
- **Audit Process Creation:** włączone rejestrowanie argumentów wiersza poleceń (`Include command line in process creation events`).
- **Advanced Audit Policy Configuration:** granularne logowanie zdarzeń z obszarów *Account Logon* (Kerberos), *Account Management*, *Detailed Tracking* (`4688`), *Logon/Logoff* (`4624`, `4672`), *Policy Change* oraz *Privilege Use*.

### Weryfikacja i kopia bazowa
- Potwierdzono rejestrowanie zdarzeń Security na `WIN-DC01` oraz rejestrację agenta Wazuh.
- Utworzono snapshot VM 111 w Proxmox: `dc-ad-gpo-ready`.

---

## 3. Stacja robocza Windows (`WIN-CLIENT01`, `10.10.10.30`)

### Instalacja i konfiguracja bazowa
- **Obraz instalacyjny:** `Windows11_Client_x64_pl-pl_26300_9457.iso` (bez skryptów debloatujących w celu zachowania spójnej telemetrii).
- **Sterowniki:** `virtio-win-0.1.302.iso` (sterownik dysku `vioscsi\w11\amd64` + pakiet `virtio-win-guest-tools.exe`).
- **Konto lokalne (OOBE):** utworzono tymczasowe konto `localadmin` przez `start ms-cxh:localonly`.
- **Sieć (statyczna w systemie):**
  - IP: `10.10.10.30/24`
  - Brama domyślna: `10.10.10.1`
  - DNS: `10.10.10.20`
- **Domena:** stacja zmieniona na `WIN-CLIENT01` i dołączona do `soclab.local`; wykonano pierwsze logowanie na konta `soclab\j.kowalski` oraz `soclab\Administrator`.
- **Telemetria (stan obecny):**
  - Zainstalowany i zarejestrowany w SIEM agent Wazuh (`4.9.2`).
  - W Podglądzie zdarzeń (`Zabezpieczenia`) potwierdzono napływ zdarzeń `4688` (*Process Creation*).

### Pozostałe czynności do wykonania na `WIN-CLIENT01`
- [ ] Zweryfikować obecność obiektu `WIN-CLIENT01` w `OU=Workstations` na `WIN-DC01`.
- [ ] Wyłączyć lub zabezpieczyć hasłem lokalne konto `localadmin` (`lusrmgr.msc`).
- [ ] Sprawdzić i skorygować strefę czasową na `(UTC+01:00) Warszawa` (zegar systemowy wykazywał przesunięcie względem `WIN-DC01`).
- [ ] Potwierdzić obecność pola `Wiersz polecenia procesu` w zdarzeniach `4688`.
- [ ] Zweryfikować działanie usługi Sysmon (konfiguracja SwiftOnSecurity, dziennik `Microsoft-Windows-Sysmon/Operational`) oraz wpis `<localfile>` w `ossec.conf`.
- [ ] Potwierdzić napływ logów Security i Sysmon w panelu Wazuh (`10.10.10.10`).
- [ ] Odłączyć obrazy ISO z napędów `ide0` i `ide2` w Proxmox oraz zweryfikować opcję `discard=on` na dysku `scsi0`.
- [ ] Wykonać snapshot bazowy VM 112 bez RAM (`baseline-client-sysmon`).