# Windows endpoint triage — LOKI and YARA

[← TryHackMe studies](../../README.md) · [Portfolio](../../../../README.md)

**Endpoint investigation · Threat hunting · Detection engineering**

| Context | Status |
| --- | --- |
| TryHackMe · Endpoint investigation / threat hunting | Training case |
| Environment | Isolated THM instance · Windows Server 2016, build `10.0.14393` (hostname/IP redacted) |
| Tools | Sysinternals, Process Hacker 2, LOKI, YARA |
| Date | 1 January 2027 |

> Public portfolio version. Instance identifiers, the C2 destination and executable attack details have been omitted. The findings and defensive analysis remain intact.

## 1. Approach and methodology

Triage followed a three-stage approach, from live analysis through automated IOC scanning to detection engineering:

1. **Live process and disk analysis:** Review running processes, parent-child relationships and disk activity using Sysinternals (`procexp64.exe`), Resource Monitor (`resmon.exe`) and Process Hacker 2 to identify obvious anomalies, including `mim.exe` in `C:\TMP`.
2. **System-wide IOC scan with LOKI:** Run `loki.exe` with output redirected to a log file (`C:\Users\Administrator\Desktop\loki_scan.log`), enabling structured PowerShell (`Select-String`) analysis of WMI persistence, manipulated processes (PE-Sieve) and file-system artifacts.
3. **Gap analysis and detection engineering:** Compare LOKI results against the actual contents of `C:\TMP`. Identify the missed binary (`mim.exe`), extract static strings with `strings64.exe` and complete the custom YARA rule (`test.yar`).

## 2. Constraints and workarounds

- **WMI kill switch targeting analysis tools:** The analysis tool terminated immediately on startup. LOKI identified a WMI EventFilter and associated EventConsumer targeting the analysis process.
  *Workaround:* An alternative procedure was used for the authorized lab analysis; the original disruption and associated WMI finding were documented.
- **Process Hacker 2 crash in the Disk tab:** Switching to the *Disk* tab repeatedly caused Process Hacker 2 to crash (reported ETW driver issue on older EC2 Windows instances).  
  *Workaround:* Cross-check disk activity using `resmon.exe` and infer the Process Hacker entry for orphaned I/O activity (`No process`).
- **PowerShell QuickEdit paused the LOKI scan:** Clicking the console changed the title bar to `Select Administrator: Windows PowerShell` and silently suspended scanning.  
  *Workaround:* Resume using `Enter`/`Esc` and analyze the ongoing log in a second PowerShell instance.
- **Nested directory structure and typographical errors:** `Procmon64.exe` initially failed because of a typo (`SysinternalSuit` instead of `SysinternalsSuite`); `loki.exe` was located one level deeper under `loki_0.33.0\loki\`.
- **Incomplete module and finding filters:** LOKI console output omits internal module names. Log analysis revealed the sequence `Init` → `PESieve` → `WMIScan` → `ProcessScan`; `PESieve` belongs to initialization, with `WMIScan` identified as the first actual scan module. An `Alert:`-only filter also excluded the hacktool `en-US.js` because its score of 70 was logged as `Warning:`; filtering by the path `C:\Users\Public\` included all findings.

## 3. Findings

| Category | Location / artifact | Observation and mechanism | Security relevance |
| --- | --- | --- | --- |
| **WMI persistence** | `root\cimv2` | LOKI reported suspicious WMI subscriptions and indications of external beaconing (C2 destination redacted). | Potential fileless persistence and C2 communication |
| **Defense evasion** | `root\cimv2` (`ProcessStartTrigger`, `__FilterToConsumerBinding`) | Suspicious WMI event binding correlated with repeated termination of analysis processes. | Targeted disruption of incident response tools |
| **Credential dumping** | `C:\TMP\mim.exe` (PID `4460`) | Indicators of credential access; identified in memory by PE-Sieve as `IMPLANTED PE: 1` but **missed** by the LOKI file scan. | Risk of credential exfiltration; detection gap |
| **Network reconnaissance** | `C:\TMP\nbtscan.exe` (score `160`) | `FIRST_BYTES`: `4d5a90000300000004000000ffff0000b8000000`. Match on `Known Bad / Dual use classics` and a SHA-256 hash from the Emissary Panda toolset. | Internal NetBIOS scanning / lateral movement preparation |
| **Lateral movement** | `C:\TMP\p.exe` (score `105`) | YARA match `APT_Cloaked_PsExec` (`Str1: psexesvc.exe`, `Str2: Sysinternals PsExec`). | Disguised PsExec associated with remote command execution |
| **Persistence / dump** | `C:\TMP\schtasks-backdoor.ps1` and `somethingwindows.dmp` (score `60`) | Suspicious PowerShell script and 40 MB dump; LOKI reported an association between the artifacts. | Indicators of persistence and a potential memory dump |
| **Trojan / loader** | `C:\TMP\xCmd.exe` (score `60`) | Match on `XOR_4byte_Key` (executable using four-byte XOR encryption, known from the Derusbi Trojan). | Disguised remote-execution or Trojan component |
| **Masquerading** | `C:\Users\Public\svchost.exe` (score `155`) | Masquerades as a legitimate Windows system process (legitimate location: `C:\Windows\System32`). Suspicious path (`Stuff running where it normally shouldn't`) and size (`8192` bytes, `Suspicious_Size_svchost_exe`). | Concealing malicious execution as a system service |
| **Payload staging** | `C:\Users\Public\en-US.js` (score `70`) | YARA match `CACTUSTORCH`. | Suspected payload staging; classified as a warning |
| **Additional findings** | `C:\Users\Public\procdump64.exe`, `C:\inetpub\wwwroot\{b,test4}.jsp`, `PowerGUI\...\mk.ps1` | Misused Sysinternals dump tool, JSP web shells (Laudanum) and remnants of Base64-encoded Empire `Invoke-Mimikatz.ps1`. | Initial access (web shells) and additional credential-access indicators |

## 4. Detection engineering: YARA rule (`test.yar`)

Because LOKI did not report `C:\TMP\mim.exe` during its file-system scan, the prepared rule at `C:\Users\Administrator\Desktop\Tools\yara-v4.0.4-1544-win64\test.yar` was reviewed. It contained three placeholder strings (`??.??1`, `??.?x?`, `v?.?.?????7`).

The missing artifacts were extracted using `strings64.exe` and a targeted regular-expression filter against `C:\TMP\mim.exe`:

```powershell
C:\Users\Administrator\Desktop\Tools\SysinternalsSuite\strings64.exe -nobanner C:\TMP\mim.exe | Select-String -Pattern '(^|\s)([a-zA-Z0-9]{2}\.[a-zA-Z0-9]{2}[1l]|[a-zA-Z0-9]{2}\.[a-zA-Z0-9]x[a-zA-Z0-9]|v.\..\.....7)($|\s)'
```

**Completed rule strings:**

- `$s1 = "mk.ps1"`
- `$s2 = "mk.exe"`
- `$s3 = "v2.0.50727"`

## 5. TryHackMe questions and answers

| Question | Answer |
| --- | --- |
| Disk activity without an associated process (Process Hacker 2) | `No process` |
| Which LOKI module runs immediately after `Init`? | `WMIScan` |
| What is the EventFilter name associated with the second warning? | `ProcessStartTrigger` |
| What is the class name associated with the fourth warning? | `__FilterToConsumerBinding` |
| Which binary alert has `4d5a90000300000004000000ffff0000b8000000` as its `FIRST_BYTES`? | `nbtscan.exe` |
| What is the description of reason 1 in the results? | `Known Bad / Dual use classics` |
| Which binary alert is marked as APT Cloaked? | `p.exe` |
| What are the matches (`str1, str2`)? | `psexesvc.exe, Sysinternals PsExec` |
| Which binary alert is associated with `somethingwindows.dmp` in `C:\TMP`? | `schtasks-backdoor.ps1` |
| Which encrypted binary resembles a Trojan? | `xCmd.exe` |
| What is the full path of the binary masquerading as a legitimate Windows system process? | `C:\Users\Public\svchost.exe` |
| What is the full path to the legitimate version? | `C:\Windows\System32` |
| What is the description of reason 1? | `Stuff running where it normally shouldn't` |
| Which hacktool file is in the same folder? | `en-US.js` |
| What is the YARA rule match? | `CACTUSTORCH` |
| Which binary was absent from the LOKI results? | `mim.exe` |
| Which three strings complete the YARA rule file? | `mk.ps1, mk.exe, v2.0.50727` |
