# Raport incydentu #01: Próba ataku Kerberoasting (MITRE T1558.003)

## 1. Metadane incydentu

| Parametr | Wartość |
| :--- | :--- |
| **Data zdarzenia** | 2026-12-13 (okno czasowe: 15:50 - 15:52) |
| **Klasyfikacja (Werdykt)** | True Positive (Attempted / Blocked by KDC) |
| **Technika MITRE ATT&CK** | `T1558.003` - Steal or Forge Kerberos Tickets: Kerberoasting |
| **Host źródłowy (Atakujący)** | `kali-lab` (`10.10.10.50`) |
| **Host docelowy** | `win-dc01.soclab.local` (`10.10.10.20`) |
| **Konto użyte do ataku** | `j.kowalski@SOCLAB.LOCAL` |
| **Konto docelowe (SPN)** | `soclab.local\admin.wsparcia` (`Domain Admins`, SPN: `MSSQLSvc/win-dc01.soclab.local:1433`) |
| **Źródła telemetrii** | Wazuh SIEM (`win-dc01` Security Logs) + NSM Sensor (`nsm-sensor` Suricata IDS) |

---

## 2. Przebieg symulacji ataku

Z maszyny atakującej `kali-lab` (`10.10.10.50`) wykonano enumerację kont domenowych z przypisanym atrybutem SPN oraz próbę pobrania biletu TGS przy użyciu narzędzia `impacket-GetUserSPNs` (Impacket `v0.13.1`) w kontekście przejętego, zwykłego konta domenowego `j.kowalski`:

```bash
impacket-GetUserSPNs soclab.local/j.kowalski:'<REDACTED>' -dc-ip 10.10.10.20 -request
```

---

## 3. Detekcja i korelacja logów (NSM + Host)

### 3.1. Warstwa sieciowa (Suricata IDS na `nsm-sensor`)

Sensor NSM (10.10.10.40, interfejs nasłuchowy ens19) wykrył ruch protokołu krb5 z adresu 10.10.10.50:45228 i wygenerował alert o najwyższym priorytecie (severity: 1, Major, tag CISA_KEV):

- **Czas**: 2026-12-13 15:51:48.092
- **Sygnatura**: SID 2019922 - ET EXPLOIT Possible GoldenPac Priv Esc in-use
- **Kategoria**: Attempted Administrator Privilege Gain

- **Zapytanie DQL (Wazuh Discover)**:

    ```text
    agent.name: "nsm-sensor" and data.event_type: "alert" and (data.src_ip: "10.10.10.50" or data.dest_ip: "10.10.10.50")
    ```

### 3.2. Warstwa hosta (Windows Security Log na `win-dc01`)

Korelacja z logami kontrolera domeny `win-dc01` ujawniła zdarzenie **Event ID 4769** (A Kerberos service ticket was requested) pochodzące z tego samego adresu IP:

- **Account Name**: j.kowalski@SOCLAB.LOCAL
- **Service Name**: soclab.local\admin.wsparcia (Service ID: S-1-0-0)
- **Client Address / Port**: ::ffff:10.10.10.50 / 45234
- **Ticket Options**: 0x40810010
- **Ticket Encryption Type**: 0xFFFFFFFF
- **Session Encryption Type**: 0x2D
- **Failure Code**: 0xE (KDC_ERR_ETYPE_NOSUPP)

---

## 4. Analiza SOC L1

1. **Weryfikacja fałszywej klasyfikacji IDS**: Sygnatura Suricata `2019922` sugerowała użycie exploita GoldenPac (podatność MS14-068). Narzędzia z pakietu Impacket generują specyficzną strukturę pakietów Kerberos, co powoduje wyzwalanie tej reguły. Oparcie się wyłącznie na alercie sieciowym prowadziłoby do błędnej eskalacji incydentu.

2. **Potwierdzenie właściwej techniki**: Korelacja alertu IDS ze zdarzeniem `4769` na kontrolerze domeny potwierdziła, że zdarzenie stanowiło próbę **Kerberoastingu** (`T1558.003`). Zwykły użytkownik (`j.kowalski`) odpytał KDC o bilet usługowy dla konta uprzywilejowanego (`admin.wsparcia`) z nieautoryzowanego hosta w sieci (`10.10.10.50`).

3. **Skuteczność ataku**: Atak nie powiódł się na etapie wydania biletu (`Failure Code: 0xE, Ticket Encryption Type: 0xFFFFFFFF`), ponieważ KDC odrzucił żądany typ szyfrowania. Mimo braku wycieku hasha TGS incydent wymaga natychmiastowej reakcji ze względu na potwierdzoną kompromitację poświadczeń `j.kowalski` oraz obecność nieautoryzowanej maszyny w VLAN 10.

---

## 5. Działania zaradcze

- **Containment (Izolacja)**:
    - Zablokowanie dostępu sieciowego dla hosta 10.10.10.50 (przeniesienie do VLAN 30 QUARANTINE lub blokada na OPNsense).
    - Wymuszenie natychmiastowego resetu hasła oraz unieważnienie aktywnych biletów Kerberos dla konta j.kowalski.

- **Eradication & Hardening (Utwardzenie)**:
    - Usunięcie konta usługowego admin.wsparcia z grupy Domain Admins (zasada najmniejszych uprawnień).
    - Zastąpienie standardowego konta domenowego z SPN kontem typu gMSA (Group Managed Service Account) lub wymuszenie długiego, losowego hasła (>25 znaków) oraz szyfrowania wyłącznie AES256.

- **Detection Engineering**:
    - Utworzenie dedykowanej reguły w Wazuh (`local_rules.xml`) podnoszącej priorytet zdarzeń `4769` dla żądań biletów usługowych kierowanych na konta inne niż maszynowe (brak znaku `$` na końcu Service Name) oraz z kodami błędów `0xE` lub szyfrowaniem RC4 (`0x17`).