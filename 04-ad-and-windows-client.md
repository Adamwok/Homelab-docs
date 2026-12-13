# Konfiguracja SOC Lab - Serwer SIEM, Active Directory i Stacja Robocza Windows

## 1. Hosty w sieci `LAB_SRVS` (VLAN 10 - `10.10.10.0/24`)

| VMID | Hostname | Adres IP | Rola | System / Wersja |
| :--- | :--- | :--- | :--- | :--- |
| `110` | `wazuh-siem` | `10.10.10.10/24` | Serwer SIEM (dysk `50 GiB` na `scratch-ssd`) | Ubuntu + Wazuh `4.9.2` |
| `111` | `win-dc01` | `10.10.10.20/24` | Kontroler domeny (`soclab.local`) + DNS | Windows Server 2022 |
| `112` | `win-client01` | `10.10.10.30/24` | Stacja robocza w domenie | Windows 11 Pro (`pl-pl`, build `26300`) |
| `113` | `kali-lab` | `10.10.10.50/24` | Maszyna atakująca / testy AD (dysk `50 GiB` na `tank-mirror`) | Kali Linux (Xfce, RDP/SSH) |
| `114` | `nsm-sensor` | `10.10.10.40/24` | Sensor NSM (Suricata, Zeek, Wazuh Agent, dysk `40 GiB` na `scratch-ssd`) | Ubuntu `26.04.1` LTS |

---

## 2. Serwer SIEM (`WAZUH-SIEM`, `10.10.10.10`)

### Optymalizacja, retencja i zabezpieczenie przed przepełnieniem dysku
- **Wyłączenie modułu Vulnerability Detection:** w `/var/ossec/etc/ossec.conf` ustawiono `<enabled>no</enabled>` w sekcji `<vulnerability-detection>` oraz wyczyszczono katalog tymczasowy `/var/ossec/queue/vd_updater/tmp` (który przy przerywanych aktualizacjach bazy CTI/CVE potrafił zająć 30 GB).
- **Polityka retencji ISM (OpenSearch):** wdrożono politykę `wazuh-alerts-retention-30d` (State Management Policies), automatycznie usuwającą indeksy `wazuh-alerts-*` starsze niż 30 dni.
- **Monitoring zajętości partycji i katalogu `vd_updater`:**
  - Dodano katalog `/var/ossec/queue/vd_updater/tmp` do monitorowania integralności plików (`<syscheck>` z opcją `realtime="yes"`), aby natychmiast wykryć ewentualne wznowienie pobierania baz CVE.
  - W `/var/ossec/etc/rules/local_rules.xml` zdefiniowano własną regułę alarmową (`ID 100531`, poziom `10`) uruchamianą przy zajętości partycji `/` w zakresie `75-89%` (przed wbudowanym progiem blokady zapisu OpenSearch wynoszącym `95%`).
- **Migracja i zarządzanie blokami dyskowymi:** przeniesiono dysk VM `110` z `local-lvm` na `scratch-ssd` z aktywnymi opcjami `Discard` (`discard=on`) i `SSD emulation` (`ssd=1`).

### Własne reguły detekcji (`/var/ossec/etc/rules/local_rules.xml`)
- **OPNsense (`100110`, `100111`):**
  - `100110` (poziom `7`): nieudane logowania do panelu webowego OPNsense (`Web GUI authentication error`, kategoria `audit`), zweryfikowane po zawężeniu aplikacji syslogu.
  - `100111` (poziom `6`, grupa `opnsense,firewall`): alertowanie pojedynczych zdarzeń `block` z `filterlog` dla ruchu pochodzącego z podsieci `LAB_SRVS` (`10.10.10.0/24`), zapobiegające ukrywaniu prób wyjścia z `kali-lab` poniżej progu alertowania.
- **Zeek NSM (`100600`–`100608`):** reguły przetwarzające logi JSON z `nsm-sensor` (`kerberos.log`, `notice.log`, `ldap_search.log`, `smb_mapping.log`, `smb_files.log`, `ntlm.log`, `dce_rpc.log`), w tym wyciszona reguła `100601` (`level="0"`, wzorzec `.+`) dla rutynowych zapytań DNS w celu ograniczenia zużycia dysku oraz reguła **`100604`** (poziom `8`, MITRE `T1558.003` / `T1087.002`) wykrywająca niezaszyfrowaną enumerację atrybutu `servicePrincipalName` w filtrach LDAP.
- **Kerberoasting (`100610`–`100612`):** detekcja żądań biletów TGS (`Event ID 4769`) kierowanych na konta usługowe (z wykluczeniem kont maszynowych `$` i `krbtgt`), z podbiciem priorytetu dla wydania biletu RC4 `0x17` (**`100611`**, poziom `10`) oraz odrzucenia `0xE` `KDC_ERR_ETYPE_NOSUPP` (**`100612`**, poziom `8`, MITRE `T1558.003`).
- **Weryfikacja:** potwierdzono wyzwalanie reguł `100110`, `100111`, `100600`, `100603`, `100605`, `100607` oraz `100612` w Wazuh Discover.

---

## 3. Kontroler domeny (`WIN-DC01`, `10.10.10.20`)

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
- **PowerShell Script Block Logging:** włączone rejestrowanie bloków skryptów (`EnableScriptBlockLogging = 1`, `Event ID 4104` w dzienniku `Microsoft-Windows-PowerShell/Operational`).

### Telemetria, weryfikacja i kopia bazowa
- **Sysmon64 (`v15.22`):** zainstalowany w `C:\Sysmon\` z konfiguracją SwiftOnSecurity (`C:\Temp\sysmonconfig.xml`, schemat `4.50`, hashowanie `MD5,SHA256,IMPHASH`, monitorowanie połączeń sieciowych i zapytań DNS).
- **Wazuh Agent:** zarejestrowany w SIEM; w `ossec.conf` skonfigurowano zbieranie dzienników `Security`, `Microsoft-Windows-Sysmon/Operational` oraz `Microsoft-Windows-PowerShell/Operational`.
- Potwierdzono rejestrowanie zdarzeń `Security`, `Sysmon` (`Event ID 1`) oraz `PowerShell` (`Event ID 4104`) na `WIN-DC01`.
- Utworzono snapshot VM 111 w Proxmox: `dc-ad-gpo-ready`.

---

## 4. Stacja robocza Windows (`WIN-CLIENT01`, `10.10.10.30`)

### Instalacja i konfiguracja bazowa
- **Obraz instalacyjny:** `Windows11_Client_x64_pl-pl_26300_9457.iso` (bez skryptów debloatujących w celu zachowania spójnej telemetrii).
- **Sterowniki:** `virtio-win-0.1.302.iso` (sterownik dysku `vioscsi\w11\amd64` + pakiet `virtio-win-guest-tools.exe`).
- **Konto lokalne (OOBE):** utworzono tymczasowe konto `localadmin` przez `start ms-cxh:localonly`.
- **Sieć (statyczna w systemie):**
  - IP: `10.10.10.30/24`
  - Brama domyślna: `10.10.10.1`
  - DNS: `10.10.10.20`
- **Domena:** stacja zmieniona na `WIN-CLIENT01` i dołączona do `soclab.local`; wykonano pierwsze logowanie na konta `soclab\j.kowalski` oraz `soclab\Administrator`.
- **Konfiguracja dysku i czasu:**
  - Odłączono obrazy ISO z napędów `ide0` i `ide2` w Proxmox.
  - Zweryfikowano opcje `discard=on` i `ssd=1` na `scsi0` oraz aktywność TRIM w czasie rzeczywistym (`NTFS DisableDeleteNotify = 0`).
  - Potwierdzono poprawną strefę czasową i synchronizację zegara systemowego.
- **Telemetria (stan obecny):**
  - Zainstalowany i zarejestrowany w SIEM agent Wazuh (`4.9.2`).
  - W `ossec.conf` skonfigurowano zbieranie dzienników `Security`, `Microsoft-Windows-Sysmon/Operational` oraz `Microsoft-Windows-PowerShell/Operational` (`Event ID 4104` z GPO `SOC-Audit-Policy`).
  - W Podglądzie zdarzeń (`Zabezpieczenia`) potwierdzono napływ zdarzeń `4688` (*Process Creation*).

### Zakończone czynności na `WIN-CLIENT01`
- [x] Zweryfikować obecność obiektu `WIN-CLIENT01` w `OU=Workstations` na `WIN-DC01`.
- [x] Wyłączyć lub zabezpieczyć hasłem lokalne konto `localadmin` (`lusrmgr.msc`).
- [x] Potwierdzić obecność pola `Wiersz polecenia procesu` w zdarzeniach `4688`.
- [x] Zweryfikować działanie usługi Sysmon (konfiguracja SwiftOnSecurity, dziennik `Microsoft-Windows-Sysmon/Operational`) oraz wpisy `<localfile>` w `ossec.conf` dla Sysmon i `Microsoft-Windows-PowerShell/Operational`.
- [x] Potwierdzić napływ logów Security, Sysmon i PowerShell w panelu Wazuh (`10.10.10.10`).
- [x] Wykonać snapshot bazowy VM 112 bez RAM (`baseline-client-sysmon`).