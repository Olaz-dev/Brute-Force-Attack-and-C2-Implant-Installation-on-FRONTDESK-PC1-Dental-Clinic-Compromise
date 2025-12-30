# Brute-Force-Attack-and-C2-Implant-Installation-on-FRONTDESK-PC1-Dental-Clinic-Compromise
## **Report Title**

Brute-Force Attack and C2 Implant Installation on FRONTDESK-PC1 – Dental Clinic Compromise

---

## **Date of Report**

04/12/2025

---

## **Reported By**

MahCyberDefense SOC Analyst (incident escalation from local administrator)

---

## **Severity Level**

**CRITICAL**

---

## **Summary of Findings**

A brute-force attack against the domain user account KCD\Ryan.Adams led to a successful network logon (type 3) to workstation FRONTDESK-PC1 from DESKTOP-924H12  172[.]16[.]0[.]184. During this session, a malicious python.exe executable was downloaded from an external IP (172[.]16[.]0[.]184:9999) via Chrome, saved to C:\Users\Ryan.Adams\Music\python.exe, executed, and used to establish encrypted C2 communications on port 8888 checked filehash. It was clean, but malicious activities were performed by the exe. Persistence was created via a scheduled task named “PythonUpdate” configured to run python.exe as SYSTEM at system startup.

---

## **Investigation Timeline**

| **Time (UTC)** | **Event Description** |
| --- | --- |
| 2025-10-15 12:50–12:52 | Multiple failed logons (4625) against KCD\Ryan.Adams from DESKTOP-924H12 (172[.]16[.]0[.]184) ( brute-force attack detected.) |
| 2025-10-15 12:52:12 | Successful network logon (4624 – LogonType 3) for KCD\Ryan.Adams to FRONTDESK-PC1 (172[.]16[.]0[.]110) from DESKTOP-924H12. |
| 2025-10-15 12:55:17 | Last known logon from DESKTOP-924H12 in this window; attacker session active on FRONTDESK-PC1. |
| 2025-10-15 12:57:00 | Sysmon Event ID 11: Chrome writes C:\Users\Ryan.Adams\Music\python.exe (unsigned binary). |
| 2025-10-15 12:59:00–12:59:25 | Zeek HTTP logs: GET /python.exe from 172[.]16[.]0[.]110 to 157[.]245[.]46[.]190:9999; HTTP 200 response; 15 MB application/x-dosexec payload transferred. |
| 2025-10-15 13:00:33–13:00:35 | Sysmon Event ID 3: python.exe initiates outbound TCP connections (172[.]16[.]0[.]110 → 157[.]245[.]46[.]190 ports 8888, and internal comms to 172.16.0.7 port 135,49669). |
| 2025-10-15 13:00:34–13:03:29 | Suricata TLS logs: Encrypted C2 channel established from python.exe on FRONTDESK-PC1 to 157[.]245[.]46[.]190:8888. |
| 2025-10-15 13:04:08 | Sysmon Event ID 1: powershell.exe launched from explorer.exe as KCD\Ryan.Adams; interactive session opened in C:\Users\Ryan.Adams\Music. |
| 2025-10-15 13:04:59 | Sysmon Event ID 1 / PowerShell 4104: schtasks.exe executed to create scheduled task "PythonUpdate" to run python.exe as SYSTEM at system startup. |
| 2025-10-15 onwards | Persistent C2 implant "PythonUpdate" task configured; malware retains high-privilege access on every boot. |

---

## **Who, What, When, Where, Why, How**

**WHO:**

- **Compromised account:** KCD\Ryan.Adams (domain user, low privilege on normal operations).
- **Affected host (primary victim):** FRONTDESK-PC1 (172[.]16[.]0[.]110) – dental clinic workstation.
- **Lateral-movement source:** DESKTOP-924H12 (172[.]16[.]0[.]184) – already compromised internal host (initial access vector unknown).
- **C2 infrastructure:** 157[.]245[.]46[.]190 (attacker-controlled server).

**WHAT:**

- Brute-force password attack against different accounts, but successful KCD\Ryan.Adams.
- Successful network logon to FRONTDESK-PC1 using compromised credentials.
- Download of malicious Windows executable (python.exe) from attacker's HTTP server.
- Execution of python.exe as a C2 implant / remote-access trojan (RAT).
- Establishment of encrypted command-and-control channel (TLS on port 8888).
- Privilege escalation and persistence: scheduled task "PythonUpdate" configured to run python.exe as SYSTEM at system startup.

**WHEN:**

- Initial brute-force: 2025-10-15 12:50 UTC.
- Successful logon: 2025-10-15 12:52:12 UTC.
- File create/download: 2025-10-15 12:57–12:59 UTC
- C2 activation: 2025-10-15 13:00:33 UTC – ongoing.
- Persistence configured: 2025-10-15 13:04:59 UTC.

**WHERE:**

- Endpoint: FRONTDESK-PC1, workstation in the dental clinic's internal network (IP 172[.]16[.]0[.]110).
- Lateral-movement origin: DESKTOP-924H12 (IP 172[.]16[.]0[.]184).
- C2 server: 157[.]245[.]46[.]190 (external, attacker-controlled).
- File location on frontdesk-pc1: C:\Users\Ryan.Adams\Music\python.exe.

**WHY:**

- Attacker objective: Establish persistent, high-privilege remote access to an internal clinic workstation to enable:
    - Ongoing command-and-control and lateral movement.
    - Credential harvesting and data theft.
    - Potential deployment of ransomware or additional malware.
    - Maintaining a stable beachhead within the clinic's network.

**HOW:**

- Attacker obtained (or guessed) credentials for KCD\Ryan.Adams, evidenced by brute-force failures.
- From DESKTOP-924H12 (already inside the network), attacker performed a **network logon (LogonType 3)** to FRONTDESK-PC1 using those credentials.
- On FRONTDESK-PC1, acting as Ryan.Adams, attacker used **Chrome** to navigate to hxxp[://]157[.]245[.]46[.]190:9999 and downloaded hxxp[://]157[.]245[.]46[.]190:9999/python[.]exe.
- File was saved to C:\Users\Ryan.Adams\Music\python.exe and executed.
- python.exe initiated **outbound HTTP (port 9999) and TLS (port 8888)** connections, establishing encrypted C2 communications.
- Attacker opened an **interactive PowerShell session** and executed:
    
    **`schtasks.exe /create /tn "PythonUpdate" /tr "C:\Users\Ryan.Adams\Music\python.exe" /sc onstart /ru SYSTEM /f`**
    
    This created a scheduled task running at system startup under SYSTEM privilege, ensuring persistence across reboots.
    

---

## **MITRE ATT&CK Techniques**

| **Tactic** | **Technique ID** | **Technique Name** | **Evidence** |
| --- | --- | --- | --- |
| **Initial Access** | T1199 | Trusted Relationship | Credentials for trusted domain user KCD\Ryan.Adams compromised. |
| **Lateral Movement** | T1021.006 | Remote Service – Windows Admin Shares / RDP | Network logon (LogonType 3) from DESKTOP-924H12 to FRONTDESK-PC1; credential reuse. |
| **Execution** | T1059.001 | Command and Scripting Interpreter – PowerShell | Interactive PowerShell session opened; schtasks.exe executed to create task. |
| **Execution** | T1204.002 | User Execution – Malicious File | User (attacker) browsed to malicious URL and downloaded/executed python.exe. |
| **Defense Evasion** | T1036 | Masquerading | python.exe disguised as legitimate Python interpreter, placed in user Music folder (unsigned). |
| **Defense Evasion** | T1140 | Deobfuscation | Attacker used standard Windows tools (Chrome, PowerShell, schtasks) to avoid anomalous signatures. |
| **Command and Control** | T1071.001 | Application Layer Protocol – HTTP/HTTPS | C2 beaconing over HTTP (port 9999) and encrypted TLS (port 8888) to 157.245.46.190. |
| **Command and Control** | T1105 | Ingress Tool Transfer | python.exe downloaded from external C2 server. |
| **Persistence** | T1053.005 | Scheduled Task/Job – Scheduled Task | Scheduled task "PythonUpdate" configured to run python.exe as SYSTEM at system startup. |
| **Privilege Escalation** | T1053.005 | Scheduled Task/Job (as SYSTEM) | Task runs malware with SYSTEM privileges. |

---

## **Impact Assessment**

**Confirmed Impact:**

- **Workstation compromise:** FRONTDESK-PC1 is fully compromised with persistent high-privilege access.
- **Account compromise:** KCD\Ryan.Adams credentials are known to the attacker possible risk of further lateral movement using this account.
- **Network access:** Attacker has C2 channel to an internal clinic workstation, allowing:
    - Remote code execution.
    - Process injection and privilege escalation.
    - File access and potential data exfiltration.
    - Lateral movement to other clinic systems (file shares, servers, domain controller).

**Potential Impact (if not contained):**

- **Data breach:** Patient records, dental records, personal health information (PHI) stored on or accessible from FRONTDESK-PC1 could be stolen (regulatory/HIPAA implications).
- **Ransomware deployment:** Attacker could use this foothold to deploy ransomware across the clinic's network.
- **Credential theft:** Attacker could harvest credentials from memory, browser caches, or domain logon cache.
- **Lateral movement:** Attacker could move to other workstations, file servers, or domain controllers using compromised credentials or post-exploitation tools.
- **Operational disruption:** Clinic patient care systems could be disrupted.

**Risk Rating:** **CRITICAL** – Active remote control, high privilege, healthcare data at risk.

---

## **Recommendations / Next Steps**

## **Immediate Actions (within 1 hour):**

1. **Isolate FRONTDESK-PC1 immediately:**
    - Disconnect from network (physically pull cable or disable NIC at switch).
    - Prevent any further C2 communications or lateral movement.
2. **Reset the password for KCD\Ryan.Adams and related accounts:**
    - Force immediate password reset for every user via Active Directory and add MFA.
    - Revoke all active sessions for this user across the domain.
    - Monitor for re-compromise attempts.
    - Disable the account after multiple attempts
3. **Contain and block C2:**
    - Block IP 157[.]245[.]46[.]190 at firewall/proxy (deny all inbound/outbound).
    - Block ports **9999**, **8888,** and any other ports if not already restricted.
    - Alert: Monitor for any internal hosts attempting to contact this IP.
4. **Remove malware task (after imaging):**
    - Acquire full forensic image of FRONTDESK-PC1 before remediation.
    - Delete scheduled task "PythonUpdate" via **`schtasks.exe /delete /tn PythonUpdate /f`**.
    - Delete C:\Users\Ryan.Adams\Music\python.exe.
    - Run full malware scan (Windows Defender full scan, or third-party EDR/AV in Safe Mode).

---

## **Short-Term Investigation (within 24 hours):**

1. **Investigate source host DESKTOP-924H12:**
    - Isolate DESKTOP-924H12 and acquire forensic image.
    - Search logs for:
        - Initial compromise vector (phishing, malicious attachment, exposed RDP, VPN abuse, etc.).
        - Any tools, scripts, or processes related to brute-forcing, remote access, or C2.
        - Outbound communications to 157[.]245[.]46[.]190 or other suspicious IPs.
        - Timeline: when was DESKTOP-924H12 first compromised? How far back?
    - Review email/browser history for phishing or suspicious downloads.
2. **Threat hunt for lateral movement:**
    - Search all domain logs for:
        - LogonType 3 (network) logons using KCD\Ryan.Adams from other IPs/hosts.
        - Any failed or successful logons to domain controller, file servers, other workstations.
        - Scheduled tasks created with unusual names or from user profile paths.
        - PowerShell Script Block 4104 events showing C2 communication patterns or reconnaissance commands.
3. **Hunt for related IOCs across the environment:**
    - Search for SHA256 hash of python.exe on all endpoints (EDR, AV, SIEM).
    - Search for python.exe in user-writable paths (Downloads, Temp, Music, AppData).
    - Search for "PythonUpdate" scheduled task on other hosts.
    - Search for any network connections to 157[.]245[.]46[.]190 from other internal IPs.
    - If any additional hosts found, isolate and investigate immediately.

---

## **Blocklist & Prevention (within 24–48 hours):**

1. **Block IOCs:**
    - **IP if applicable:**  157[.]245[.]46[.]190 – add to firewall blocklist, proxy blocklist, and threat intelligence feeds.
    - **Hash (SHA256):** 06FAA5CF306B536E90B34CFBF4CA08D11C6F0906FA88FADE6AF09C430BFD9415– add to EDR blocklist, AV blocklist, and threat feeds.
    - Checked 157[.]245[.]46[.]190  using mxtoolbox just to make sure IP doesn't resolve to any domain; At the moment NO, but if any are found in future block those domains as well.
    - **Filename:** Flag C:\Users*\Music\python.exe as suspicious in file integrity monitoring / EDR.  This is a bit tricky and should only be done if no one within the organisation is using Python path can be flagged instead.

---

## **Hardening & Detection Improvements (ongoing):**

1. **Enable comprehensive logging:**
    - Ensure **Sysmon** is installed on all endpoints (Event IDs 1, 3, 7, 11, 15, 22 minimum).
    - Ensure **PowerShell Script Block Logging (4104)** and **Module Logging** are enabled.
    - Ensure **Windows Security logs** (4624, 4625, 4672, 4720–4738) are collected and monitored.
    - Ensure **network traffic** from EDR/NDR is available (HTTP, TLS, DNS, connections).
2. **Strengthen access controls:**
    - Enforce **strong password policy** (minimum 14 characters, complexity, no dictionary words).
    - Implement **account lockout** after 5 failed logons within 15 minutes (or similar).
    - Require **MFA (multi-factor authentication)** for all domain users, especially high-value accounts.
    - Restrict **network logon (LogonType 3)** and **RDP access** to workstations by firewall rules (allow only from approved admin hosts).
    - Disable **Run as Administrator** and **UAC** bypass techniques via Group Policy.
3. **Application whitelisting:**
    - Prevent unsigned executables from running in user profile paths (e.g., Music, Downloads, AppData).
    - Consider AppLocker or Windows Defender Application Guard policies.
4. **Endpoint detection & response (EDR):**
    - If EDR not deployed, prioritize deployment on all endpoints.
    - Configure alerts for:
        - Unsigned executables in user profile paths.
        - Scheduled tasks created from user contexts.
        - PowerShell with suspicious command lines (e.g., schtasks, net user, /create, /delete).
        - Network connections to non-standard ports from suspicious processes.
5. **Network segmentation:**
    - Isolate workstations from file servers and domain controllers where feasible.
    - Restrict SMB (ports 445, 139) between workstations and from workstations to servers.
    - Use VLANs or firewall rules to limit lateral movement.

---

## **Attachments / Evidence**

| Evidence Type         | Description                                                                                      | SPL Used / Command Artifact                                                                                                                                                                                                                                                                                                           |
| --------------------- | ------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Sysmon EventID 1      | Process creation: chrome.exe downloading python.exe (~12:57 UTC)                                 | index=mysec-soc sourcetype="WinEvent:Sysmon" EventCode=1 User="KCD\\\\Ryan.Adams" \| table _time Image CommandLine Hashes ParentImage ProcessGuid \| rename Hashes as Hashes_All \| eval SHA256=mvfilter(match(Hashes_All,"SHA256=")) \| eval IMPHASH=mvfilter(match(Hashes_All,"IMPHASH=")) \| sort +_time ppl-ai-file-upload.s3.amazonaws​ |
| Sysmon EventID 3      | Network connection: python.exe → 157.245.46.190:8888 (~13:00:33 UTC)                             | index=mysec-soc sourcetype="WinEvent:Sysmon" EventCode="3" User="KCD\\\\Ryan.Adams" ppl-ai-file-upload.s3.amazonaws​                                                                                                                                                                                                                  |
| Sysmon EventID 7      | Image load: Unsigned python.exe module identified                                                | index=mysec-soc sourcetype="WinEvent:Sysmon" EventCode="7" User="KCD\\\\Ryan.Adams"                                                                                                                                                                                                                                                   |
| Sysmon EventID 11     | File create: C:\\Users\\Ryan.Adams\\Music\\python.exe (~12:57:00 UTC)                            | index=mysec-soc sourcetype="WinEvent:Sysmon" EventCode="11" User="KCD\\\\Ryan.Adams" python.exe                                                                                                                                                                                                                                       |
| Windows Security 4624 | Network logon for KCD\\Ryan.Adams to FRONTDESK-PC1 (~12:52:12 UTC)                               | index=mysec-soc sourcetype="WinEvent:Security" EventCode=4624 user="Ryan.Adams" Logon_Type=3 ppl-ai-file-upload.s3.amazonaws​                                                                                                                                                                                                         |
| Windows Security 4625 | Failed logons (brute-force) against KCD\\Ryan.Adams (12:50–12:52 UTC)                            | index=mysec-soc sourcetype="WinEvent:Security" EventCode=4625 user="Ryan.Adams" ppl-ai-file-upload.s3.amazonaws​                                                                                                                                                                                                                      |
| PowerShell 4104       | Script block: schtasks.exe /create command for "PythonUpdate" task (~13:04:59 UTC)               | "C:\\Windows\\system32\\schtasks.exe" /create /tn PythonUpdate /tr C:\\Users\\Ryan.Adams\\Music\\python.exe /sc onstart /ru SYSTEM /f"                                                                                                                                                                                                |
| Zeek HTTP log         | GET /python.exe from 172.16.0.110 → 157.245.46.190:9999; HTTP 200; 15 MB payload (~12:59:25 UTC) | -                                                                                                                                                                                                                                                                                                                                     |
| Suricata TLS log      | Encrypted C2 session: 172.16.0.110 → 157.245.46.190:8888 (~13:00:34–13:03:29 UTC)                | -                                                                                                                                                                                                                                                                                                                                     |
| Forensic Image        | Full disk image of FRONTDESK-PC1 (preserved for long-term investigation)                         | -                                                                                                                                                                                                                                                                                                                                     |
| Hash (SHA256)         | [populate after Get-FileHash or forensic extraction of python.exe]                               | Get-FileHash C:\\Users\\Ryan.Adams\\Music\\python.exe -Algorithm SHA256                                                                                                                                                                                                                                                               |


---
<img width="1892" height="544" alt="image (7)" src="https://github.com/user-attachments/assets/5b09ea0c-0e90-4365-9b1a-f1fbc989b7a4" />
<img width="1892" height="430" alt="image (8)" src="https://github.com/user-attachments/assets/990e9ba2-4416-4aac-a5ae-bcf7a9b8032a" />
<img width="1892" height="748" alt="image (9)" src="https://github.com/user-attachments/assets/7faa6e30-6fb3-447c-8249-5ebf49d631c7" />
<img width="1892" height="468" alt="image (10)" src="https://github.com/user-attachments/assets/8d0c4744-9d92-43ee-84fd-e2aa4eed3d44" />
<img width="1892" height="246" alt="image (11)" src="https://github.com/user-attachments/assets/10eade5c-92bd-482f-8570-82cb80ccf109" />



## **Report Status**

**OPEN – ESCALATED**

- **Status:** Active incident under active remediation.
- **Priority:** CRITICAL.
- **Next review:** 24 hours post-containment (to confirm no C2 re-establishment).

---

## 13. **Reviewed By**

| **Role** | **Name / ID** | **Date** | **Signature/Approval** |
| --- | --- | --- | --- |
| **Primary Analyst** | Olaitan Ajibola (SOC68) | 2025-10-15 |  |
| **SOC Lead / Supervisor** |  |  |  |
