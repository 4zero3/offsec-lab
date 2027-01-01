# Investigation Writeup: Windows Endpoint Triage, LOKI & YARA

**Zielsystem:** Isolierte THM-Instanz (Windows Server 2016, Build `10.0.14393`; Hostname/IP geschwärzt)  
**Kontext:** TryHackMe – Endpoint Investigation / Threat Hunting (Sysinternals, Process Hacker 2, LOKI, YARA)  
**Datum:** 01.01.2027

> Öffentliche Portfolio-Fassung. Instanzkennungen, C2-Ziel und ausführbare Angriffsdetails wurden entfernt. Die Findings und die defensive Auswertung bleiben erhalten.

---

## 1. Überlegung & Vorgehen

Die Triage folgte einem dreistufigen Ansatz von der Live-Analyse über automatisiertes IOC-Scanning bis hin zum Detection Engineering:

1. **Live-Prozess- & Disk-Analyse:** Sichtung laufender Prozesse, Parent-Child-Beziehungen und Festplattenaktivitäten über Sysinternals (`procexp64.exe`), Resource Monitor (`resmon.exe`) und Process Hacker 2 zur schnellen Identifikation offensichtlicher Anomalien (u. a. `mim.exe` in `C:\TMP`).
2. **Systemweiter IOC-Scan mit LOKI:** Ausführung von `loki.exe` mit direkter Umleitung in ein Logfile (`C:\Users\Administrator\Desktop\loki_scan.log`), um WMI-Persistenz, manipulierte Prozesse (PE-Sieve) und Dateisystem-Artefakte strukturiert per PowerShell (`Select-String`) auswerten zu können.
3. **Gap-Analyse & Detection Engineering:** Abgleich der LOKI-Ergebnisse gegen den tatsächlichen Verzeichnisinhalt von `C:\TMP`. Identifikation der übersehenen Binary (`mim.exe`), statische String-Extraktion mit `strings64.exe` und Vervollständigung der benutzerdefinierten YARA-Regel (`test.yar`).

---

## 2. Probleme, Hürden & Workarounds

* **WMI-Killswitch gegen Analyse-Tools:** Das Analysewerkzeug wurde beim Start sofort beendet. LOKI identifizierte einen WMI-EventFilter und zugehörigen EventConsumer, die auf die Beendigung des Analyseprozesses zielten.
  *Workaround:* Ausweichverfahren für die zugelassene Laboranalyse genutzt; die ursprüngliche Störung und der zugehörige WMI-Befund wurden dokumentiert.
* **Process Hacker 2 Crash im Disk-Tab:** Beim Wechsel auf den Reiter *Disk* stürzte Process Hacker 2 reproduzierbar ab (ETW-Treiberproblem auf älteren EC2-Windows-Instanzen).  
  *Workaround:* Gegenprüfung der Disk-Aktivität über `resmon.exe` und Ableitung des Process-Hacker-Eintrags für verwaiste I/O-Zugriffe (`No process`).
* **PowerShell-QuickEdit pausierte den LOKI-Scan:** Ein Klick ins Konsolenfenster schaltete die Titelleiste auf `Select Administrator: Windows PowerShell` und fror den Scan unbemerkt ein.  
  *Workaround:* Fortsetzen per `Enter`/`Esc` und parallele Auswertung des laufenden Logfiles in einer zweiten PowerShell-Instanz.
* **Versteckte Pfadstruktur & Tippfehler:** `Procmon64.exe` scheiterte zunächst an einem Typo (`SysinternalSuit` statt `SysinternalsSuite`); `loki.exe` lag eine Ebene tiefer unter `loki_0.33.0\loki\`.
* **Unvollständige Modul- und Fund-Filter:** Die Konsolenausgabe von LOKI blendet interne Modulnamen aus; erst die Log-Auswertung zeigte die Sequenz `Init` → `PESieve` → `WMIScan` → `ProcessScan` (wobei `PESieve` noch zur Initialisierung zählt und `WMIScan` das erste eigentliche Scan-Modul war). Zudem schloss ein reiner `Alert:`-Filter das Hacktool `en-US.js` aus, da es mit Score 70 nur als `Warning:` geloggt wurde – erst der Pfad-Filter auf `C:\Users\Public\` lieferte alle Treffer.

---

## 3. Findings (Wo, Wie, Was, Warum)

| Kategorie | Fundort / Artefakt | Was & Wie (Mechanismus) | Warum relevant (Impact) |
| :--- | :--- | :--- | :--- |
| **WMI-Persistenz** | `root\cimv2` | LOKI meldete verdächtige WMI-Abonnements und Hinweise auf externes Beaconing (C2-Ziel geschwärzt). | Potenziell dateilose Persistenz und C2-Kommunikation |
| **Defense Evasion** | `root\cimv2` (`ProcessStartTrigger`, `__FilterToConsumerBinding`) | Verdächtige WMI-Ereignisbindung korrelierte mit wiederholt beendeten Analyseprozessen. | Blockiert gezielt Incident-Response-Tools |
| **Credential Dumping** | `C:\TMP\mim.exe` (PID `4460`) | Hinweise auf Credential Access; im RAM von PE-Sieve als `IMPLANTED PE: 1` erkannt, im LOKI-FileScan jedoch **übersehen**. | Risiko des Abflusses von Zugangsdaten; Detection Gap |
| **Netzwerk-Recon** | `C:\TMP\nbtscan.exe` (Score `160`) | `FIRST_BYTES`: `4d5a90000300000004000000ffff0000b8000000`. Match auf `Known Bad / Dual use classics` sowie SHA256-Hash aus Emissary-Panda-Toolset. | Internes NetBIOS-Scanning / Lateral-Movement-Vorbereitung |
| **Lateral Movement** | `C:\TMP\p.exe` (Score `105`) | YARA-Match `APT_Cloaked_PsExec` (`Str1: psexesvc.exe`, `Str2: Sysinternals PsExec`). | Verschleiertes PsExec zur Remote-Befehlsausführung |
| **Persistenz / Dump** | `C:\TMP\schtasks-backdoor.ps1` & `somethingwindows.dmp` (Score `60`) | Auffälliges PowerShell-Skript und 40-MB-Dump; LOKI meldete eine Verbindung zwischen den Artefakten. | Hinweise auf Persistenz und potenziellen Speicher-Dump |
| **Trojaner / Loader** | `C:\TMP\xCmd.exe` (Score `60`) | Match auf `XOR_4byte_Key` (4-Byte-XOR-verschlüsselte Executable, bekannt vom Derusbi-Trojaner). | Verschleierte Remote-Execution- oder Trojaner-Komponente |
| **Masquerading** | `C:\Users\Public\svchost.exe` (Score `155`) | Gibt sich als legitimer Windows-Kernprozess aus (legitim: `C:\Windows\System32`). Auffällig durch Pfad (`Stuff running where it normally shouldn't`) und Größe (`8192` Bytes, `Suspicious_Size_svchost_exe`). | Tarnung bösartiger Ausführung als Systemdienst |
| **Payload Staging** | `C:\Users\Public\en-US.js` (Score `70`) | YARA-Match `CACTUSTORCH`. | Verdacht auf Payload Staging; als Warning klassifiziert |
| **Nebenfunde** | `C:\Users\Public\procdump64.exe`, `C:\inetpub\wwwroot\{b,test4}.jsp`, `PowerGUI\...\mk.ps1` | Missbrauchtes Sysinternals-Dump-Tool, JSP-Webshells (Laudanum) und Base64-kodierte Empire-`Invoke-Mimikatz.ps1`-Reste. | Initial Access (Webshells) & weitere Credential-Access-Spuren |

---

## 4. Detection Engineering: YARA-Regel (`test.yar`)

Da LOKI `C:\TMP\mim.exe` beim Dateisystem-Scan nicht meldete, wurde die vorbereitete Regel unter `C:\Users\Administrator\Desktop\Tools\yara-v4.0.4-1544-win64\test.yar` analysiert. Sie enthielt drei Platzhalter-Strings (`??.??1`, `??.?x?`, `v?.?.?????7`).

Mittels `strings64.exe` und gezieltem Regex-Filter auf `C:\TMP\mim.exe` wurden die fehlenden Artefakte extrahiert:

```powershell
C:\Users\Administrator\Desktop\Tools\SysinternalsSuite\strings64.exe -nobanner C:\TMP\mim.exe | Select-String -Pattern '(^|\s)([a-zA-Z0-9]{2}\.[a-zA-Z0-9]{2}[1l]|[a-zA-Z0-9]{2}\.[a-zA-Z0-9]x[a-zA-Z0-9]|v.\..\.....7)($|\s)'
```

**Vervollständigte Regel-Strings:**
* `$s1 = "mk.ps1"`
* `$s2 = "mk.exe"`
* `$s3 = "v2.0.50727"`

---

## 5. TryHackMe Fragestellungen & Antworten

| Fragestellung | Antwort |
| :--- | :--- |
| Disk-Aktivität ohne zugehörigen Prozess (Process Hacker 2) | `No process` |
| Welches LOKI-Modul läuft direkt nach `Init`? | `WMIScan` |
| Wie heißt der EventFilter in Bezug auf die 2. Warnung? | `ProcessStartTrigger` |
| Wie lautet der Klassenname für die 4. Warnung? | `__FilterToConsumerBinding` |
| Welcher binäre Alarm hat `4d5a90000300000004000000ffff0000b8000000` als `FIRST_BYTES`? | `nbtscan.exe` |
| Wie lautet den Ergebnissen zufolge die Beschreibung für Grund 1? | `Known Bad / Dual use classics` |
| Welcher binäre Alarm ist als APT Cloaked markiert? | `p.exe` |
| Was sind die Matches? (`str1, str2`) | `psexesvc.exe, Sysinternals PsExec` |
| Welcher binäre Alarm ist mit `somethingwindows.dmp` in `C:\TMP` verknüpft? | `schtasks-backdoor.ps1` |
| Welche Binärdatei ist verschlüsselt, die einem Trojaner ähnelt? | `xCmd.exe` |
| Vollständiger Pfad der Binärdatei, die sich als legitimer Windows-Kernprozess ausgibt? | `C:\Users\Public\svchost.exe` |
| Vollständiger Pfadstandort für die legitime Version? | `C:\Windows\System32` |
| Wie lautet die Beschreibung für Grund 1? | `Stuff running where it normally shouldn't` |
| Hacktool-Datei am selben Ordnerspeicherort? | `en-US.js` |
| Wie heißt das Yara Rule MATCH? | `CACTUSTORCH` |
| Welche Binärdatei wurde in den Loki-Ergebnissen nicht angezeigt? | `mim.exe` |
| Welche 3 Zeichenfolgen vervollständigen die YAR-Regeldatei? | `mk.ps1, mk.exe, v2.0.50727` |
