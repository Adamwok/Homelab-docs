# Raport z incydentu SOC #01: Próba ataku Kerberoasting (`T1558.003`)

- **Data:** 2026-12-13 (strefa czasowa logów: UTC)
- **Środowisko:** `LAB_SRVS` (`VLAN 10`, `10.10.10.0/24`), domena `soclab.local`
- **Host źródłowy:** `kali-lab` (`10.10.10.50`, porty efemeryczne Kerberos/LDAP)
- **Host docelowy:** `win-dc01` (`10.10.10.20`, KDC / LDAP / DNS)
- **Konto atakującego:** `j.kowalski@SOCLAB.LOCAL`
- **Konto docelowe (SPN):** `soclab.local\admin.wsparcia`
- **Technika MITRE ATT&CK:** `T1558.003` (*Steal or Forge Kerberos Tickets: Kerberoasting*), powiązany rekonesans: `T1087.002` (*Account Discovery: Domain Account*)
- **Werdykt:** True Positive — próba ataku Kerberoasting; wydanie biletu TGS z szyfrowaniem RC4 (`0x17`) odrzucone przez KDC kodem `0xE` (`KDC_ERR_ETYPE_NOSUPP`)

---

## 1. Streszczenie zdarzenia

Z maszyny `kali-lab` (`10.10.10.50`) przeprowadzono aktywność Kerberos z wykorzystaniem konta domenowego `j.kowalski` wobec kontrolera domeny `win-dc01` (`10.10.10.20`), obejmującą uwierzytelnianie wstępne (`AS-REQ` / TGT) oraz żądanie biletu usługowego (`TGS-REQ`) dla konta uprzywilejowanego `soclab.local\admin.wsparcia` z żądaniem typu szyfrowania niezgodnego z polityką KDC (`0xE` / `KDC_ERR_ETYPE_NOSUPP`).

W trakcie weryfikacji powiązanych scenariuszy z `kali-lab` w sieci `LAB_SRVS` odnotowano również próbę wyjścia bezpośredniego do Internetu (`curl` na port `443`), która została odrzucona na zaporze OPNsense (`10.10.10.1`, reguła `100111`).

---

## 2. Oś czasu (UTC)

| Czas (UTC) | Źródło | Zdarzenie / Reguła | Szczegóły |
| :--- | :--- | :--- | :--- |
| `15:51` | `win-dc01` (`Security`) | `Event ID 4768` | Żądanie TGT (`AS-REQ`) dla `j.kowalski` z `10.10.10.50` (port źródłowy `45228`) |
| `15:51` | `win-dc01` (`Security`) | `Event ID 4769` | Żądanie biletu TGS dla `soclab.local\admin.wsparcia` z `10.10.10.50`; status `0xE` (`KDC_ERR_ETYPE_NOSUPP`) |
| `15:51` | `nsm-sensor` (`Suricata`) | `SID 2019922` | Alert IDS powiązany z ruchem Kerberos / żądaniem biletu z `10.10.10.50` |
| `19:49:39.860` | `nsm-sensor` (`Zeek kerberos.log`) | Reguła `100600` | `AS-REQ` dla `j.kowalski/SOCLAB.LOCAL` (`10.10.10.50:51276 -> 10.10.10.20:88`), odpowiedź `KDC_ERR_PREAUTH_REQUIRED` |
| `19:49:39.867` | `nsm-sensor` (`Zeek kerberos.log`) | Reguła `100600` | Udany `AS-REQ` dla `j.kowalski/SOCLAB.LOCAL` (`10.10.10.50:51284 -> 10.10.10.20:88`), szyfr `aes256-cts-hmac-sha1-96` |
| `19:49:39.871` | `nsm-sensor` (`Zeek kerberos.log`) | Reguła `100600` | `TGS-REQ` dla `soclab.local\admin.wsparcia` (`10.10.10.50:51296 -> 10.10.10.20:88`), błąd `KDC_ERR_ETYPE_NOSUPP` |
| `19:49:39.747` | `win-dc01` (`Security`) | Reguła `100612` | Potwierdzony test weryfikacyjny odrzuconego żądania TGS (`4769`, status `0xE`) dla `j.kowalski@SOCLAB.LOCAL` -> `soclab.local\admin.wsparcia` (port `51296`) |

---

## 3. Dowody i telemetria

- **Windows Security (`win-dc01`):**
  - Zdarzenia `4768` (wymiana TGT) oraz `4769` (żądanie TGS z podaniem `Service Name: soclab.local\admin.wsparcia`, `Client Address: ::ffff:10.10.10.50` oraz kodem błędu `0xE`, oznaczającym brak obsługi żądanego typu szyfrowania przez KDC).
- **Network Security Monitoring (`nsm-sensor`):**
  - Suricata `8.0.3` (`SID 2019922`) zarejestrowała sygnaturę powiązaną z aktywnością Kerberos z `10.10.10.50`.
  - Zeek `9.0.2` (`kerberos.log`, po włączeniu `redef ignore_checksums = T;` dla pakietów VirtIO z lustra `tc`) zarejestrował pełny przebieg `AS-REQ` (`KDC_ERR_PREAUTH_REQUIRED` oraz `aes256-cts-hmac-sha1-96`) i `TGS-REQ` (`KDC_ERR_ETYPE_NOSUPP`), przekazywany do Wazuh przez regułę `100600`.
  - W `ldap.log` zaobserwowano powiązane połączenia LDAP na port `389` (m.in. `bind SASL` z mechanizmem `GSS-SPNEGO`), natomiast zapytania wykonane w zaszyfrowanej sesji SASL nie pojawiają się w otwartym tekście w `ldap_search.log`.

---

## 4. Detection Engineering (Wazuh `local_rules.xml`)

Wdrożono i zweryfikowano dedykowane reguły w `/var/ossec/etc/rules/local_rules.xml` na `wazuh-siem` (`10.10.10.10`):

- **`100600` (poziom `3`, grupa `zeek,nsm`):** rejestrowanie aktywności protokołu Kerberos z `/opt/zeek/logs/current/kerberos.log`.
- **`100603` / `100604` (poziom `3` / `8`, grupa `zeek,nsm`):** przetwarzanie zapytań z `/opt/zeek/logs/current/ldap_search.log` oraz wykrywanie filtrów zawierających `servicePrincipalName` (`T1558.003`, `T1087.002`) w niezaszyfrowanych zapytaniach LDAP.
- **`100610` (poziom `3`, grupa `windows,kerberoasting`):** bazowa reguła dla zdarzeń `4769` dotyczących kont niebędących kontami maszynowymi (`$`) ani `krbtgt`.
- **`100611` (poziom `10`, grupa `windows,kerberoasting`):** wykrycie wydania biletu TGS (`status: 0x0`) z szyfrowaniem RC4 (`0x17`) (`T1558.003`).
- **`100612` (poziom `8`, grupa `windows,kerberoasting`):** wykrycie żądania TGS odrzuconego przez KDC kodem `0xE` (`KDC_ERR_ETYPE_NOSUPP`) dla konta usługowego (`T1558.003`).

---

## 5. Detection Gaps (Ograniczenia widoczności)

- **Szyfrowanie sesji LDAP (SASL / LDAPS):** gdy narzędzie negocjuje szyfrowanie sesji LDAP (np. `GSS-SPNEGO` / SASL sealing), Zeek nie widzi treści filtra wyszukiwania `servicePrincipalName` w `ldap_search.log` — reguła `100604` zadziała wyłącznie przy ruchu niezaszyfrowanym. W takich przypadkach detekcja opiera się na korelacji `kerberos.log` (`100600`) oraz zdarzeń `4768`/`4769` na kontrolerze domeny.
- **Brak podglądu wyjścia z `impacket-GetUserSPNs`:** aktywność po stronie `kali-lab` nie jest monitorowana agentem hostowym SIEM, dlatego ewentualne zapisanie lub łamanie hasha (np. za pomocą Hashcat) nie jest widoczne w telemetrii hosta atakującego.
- **Brak scenariusza weryfikującego regułę `100611` (RC4 `0x17`):** dotychczasowe testy potwierdziły odrzucenie żądania przez KDC (`0xE`, reguła `100612`); pełna walidacja reguły `100611` wymaga testu na koncie usługowym z włączonym szyfrowaniem RC4, dla którego KDC zwróci bilet (`0x0`).

---

## 6. Containment i działania naprawcze

### Poprawki sieciowe (uwzględnienie ruchu East-West w VLAN 10)
- Reguła blokująca na zaporze OPNsense (`10.10.10.1`) filtruje ruch przekraczający granice interfejsów/VLAN-ów oraz ruch kierowany na zewnątrz podsieci — **nie zatrzymuje bezpośredniego ruchu East-West** między `kali-lab` (`10.10.10.50`) a `win-dc01` (`10.10.10.20`) w ramach tej samej podsieci `10.10.10.0/24` (`vmbr2`).
- Skuteczna izolacja hosta atakującego lub ofiary wymaga w tym środowisku:
  - przeniesienia portu / interfejsu VM do strefy `QUARANTINE` (`VLAN 30`, `10.10.30.0/24`) albo odłączenia wirtualnej karty sieciowej w Proxmox,
  - albo zastosowania reguł **Proxmox Firewall** na poziomie interfejsu VM / wbudowanego firewalla hosta docelowego.

### Rekomendacje hardeningowe dla `soclab.local` i SOC
1. Utrzymanie polityki szyfrowania Kerberos wymuszającej silne algorytmy (`AES128` / `AES256`) i ograniczającej użycie RC4 (`0x17`) dla kont domenowych i usługowych.
2. Przegląd kont posiadających atrybut `servicePrincipalName` (w tym `admin.wsparcia`) pod kątem zasady najmniejszych uprawnień oraz stosowanie silnych, losowych haseł lub kont zarządzanych (`gMSA`).
3. Weryfikacja w środowisku testowym reguły `100611` dla udanego wydania biletu TGS (`0x17`, `status: 0x0`) oraz dodanie reguł korelacyjnych łączących zapytania LDAP/Kerberos (`4768` -> `4769`) z jednego adresu IP w krótkim oknie czasowym.