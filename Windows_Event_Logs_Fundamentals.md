
### Windows Event Logs Fundamentals
- Three primary **log categories** in Windows
  - **Security** log → authentication, access control, privilege changes
  - **System** log → OS & service events (starts/stops, driver issues)
  - **Application** log → software/application-specific events
- **Event Viewer** → native GUI tool for viewing, filtering, and exporting logs
- Logs serve as core data source for → monitoring, threat detection, incident response, forensics, compliance auditing

### Critical Logon Event IDs
- **4624** → successful logon
  - Key field → **Logon Type** (determines access method)
  - → investigate unusual time, IP, geolocation, or type mismatches
- **4625** → failed logon
  - → high volume in short time → brute-force or credential-stuffing attack indicator
  - → focus on privileged accounts (admin) failures
- **4648** → explicit credentials used for logon
  - → common in lateral movement (runas, PsExec, WMI, scheduled tasks with stored creds)
  - → red flag when followed by suspicious process creation
- **4634** → logoff event
  - → pair with 4624 → calculate session duration (suspicious if extremely short/long)
- **4672** → special privileges assigned at new logon
  - → SeDebugPrivilege, SeTakeOwnership etc. granted → privilege escalation signal

### Process Creation & Termination Monitoring
- **4688** → new process created
  - Valuable fields → Process Name, **Parent Process**, Command Line, User
  - → detect LOLBins (rundll32, cmstp, regsvr32), cmd/powershell chains, unusual paths
- **4689** → process terminated
  - → watch for termination of security tools (AV, EDR agents)

### Account & Group Change Events (Top Security IDs)
- **4720** → new user account created
- **4726** → user account deleted
- **4732** → member added to security-enabled local group
  - → unexpected additions to **Administrators** group → privilege escalation
- **4738** → user account changed (password reset, enabled/disabled)
- **4740** → account locked out (after repeated failures)

### RDP-Specific Monitoring
- **4624** with **Logon Type 10** → successful Remote Desktop login
- **TerminalServices-LocalSessionManager** events
  - 21 → RDP session logon
  - 22 → RDP shell start
  - 23 → RDP logoff
  - 24/25 → session disconnect/logoff
- → combine RDP events with 4624 Type 10 + source IP for unauthorized remote access detection

### Logon Types Cheat (Most Important for Detection)
- Type 2 → Interactive (console/keyboard login)
- Type 3 → Network (SMB shares, mapped drives)
- Type 5 → Service start
- Type 7 → Workstation unlock
- Type 10 → Remote Desktop (RDP) → highest monitoring priority for external compromise

### Key SOC L1 Detection Patterns
- Multiple **4625** in short window from same IP → brute force
- **4624** Type 10 from unusual IP/country/time → unauthorized RDP
- **4648** → **4688** chain → credential reuse + malicious execution
- **4672** on non-admin accounts → unexpected privilege grant
- **4688** with suspicious parent-child (explorer → cmd → powershell)
- Short-lived sessions (4624 → quick 4634) → possible scanning/testing
- Correlate with → firewall logs, proxy logs, EDR telemetry for full picture

### Mitigation & Hardening Recommendations
- Enforce **MFA** on all accounts (especially RDP/admin)
- Implement **account lockout** policy after 5–10 failed attempts
- Restrict **RDP** → VPN/jump host only, IP allow-listing
- Apply **least privilege** → limit admin accounts & rights
- Enable **command-line auditing** & process creation logging
- Deploy **EDR** → deeper visibility than native logs
- Use **SIEM** (Splunk etc.) → alert on anomalies (unusual logon type/IP, privilege changes)

### Analyst Practical Tips
- Master top 10–15 Event IDs first → 4624, 4625, 4648, 4672, 4688 most impactful
- Baseline normal behavior → detect deviations (time, IP, process paths)
- Filter in Event Viewer or forward to SIEM → reduce noise
- Document → create personal runbook (Event ID → meaning → detection rule → response steps)

### Windows Logs Detection Cheatsheet (Quick Revision / Flashcards)

**Event ID → Meaning → Red Flag Trigger → Action**
- 4624 → Successful logon → Type 10 + unusual IP/country/time → Investigate source
- 4625 → Failed logon → >5–10 in minutes, especially admin → Brute-force alert
- 4648 → Explicit creds used → Followed by suspicious 4688 → Lateral movement check
- 4672 → Special privileges assigned → Non-admin account gets admin rights → Escalation alert
- 4688 → Process created → Suspicious parent-child (cmd→ps) or LOLBin → Execution analysis
- 4634 → Logoff → Very short session after 4624 → Possible recon/testing
- 4720/4732 → Account/group change → Unexpected admin addition → Immediate review
- RDP (Type 10 + 21/22/23) → Remote session → From non-corporate IP → Compromise indicator

Use this cheatsheet for quick recall during investigations or interviews. Focus on correlation (Event ID + Logon Type + IP + Process) for strongest detections.
