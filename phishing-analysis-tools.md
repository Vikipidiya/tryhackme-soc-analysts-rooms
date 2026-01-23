
### Overview & Purpose
- **Room**: Phishing Analysis Tools (SOC Level 1)
- **TryHackMe Link**: https://tryhackme.com/room/phishingemails3tryoe
- **Focus**: Builds on manual email source inspection (from previous phishing rooms). Teaches automated/safer tools for analyzing phishing emails, headers, bodies, URLs, and attachments in a SOC context.
- **Scenario**: Level 1 SOC analyst receives forwarded suspicious emails → extract IOCs (Indicators of Compromise) to block spam/phishing and prevent delivery.
- **Key Principles**:
  - Never click links or open attachments in real phishing emails.
  - Use sandboxes and analysis tools for safe detonation/examination.
  - Collect: headers (sender path, IPs), body (URLs, text), attachments (hashes, behavior).
  - Defang IOCs (e.g., 192[.]168[.]1[.]1, hxxps://) before sharing/searching.

### Core Workflow for Phishing Analysis
1. **Collect Email** — Get raw .eml or source (View Message Source in email client).
2. **Analyze Headers** — Identify originating IP, spoofing, delivery path.
3. **Analyze Body** — Extract/expand URLs, check for social engineering.
4. **Handle Attachments** — Hash → reputation check → sandbox detonation.
5. **Use Integrated Tools** — Automate with PhishTool or individual services.
6. **Document IOCs** — IPs, domains, hashes, URLs, behaviors → feed to blocklists/rules.

### Header Analysis Tools
- Paste raw headers into analyzers for parsed view (delivery hops, sender IP, DKIM/SPF status).
- **Google Admin Toolbox Messageheader**: https://toolbox.googleapps.com/apps/messageheader/analyzeheader
- **Message Header Analyzer (MHA)**: https://mha.azurewebsites.net/
- **Mailheader.org**: https://mailheader.org/show.cgi
- **Tips**: Look for anomalies in Received headers, originating IP → check reputation (e.g., IPinfo.io, Talos).

### Body & URL Analysis Tools
- **URL Extractor**: https://www.convertcsv.com/url-extractor.htm — Paste body text to pull links.
- **CyberChef**: https://gchq.github.io/CyberChef/ — Extract URLs, defang IPs/URLs (recipes: "Extract URLs", "Defang IP Addresses", "Defang URL").
- **URLScan.io**: https://urlscan.io/ — Sandbox URL visit → screenshots, DOM, requests, brand impersonation detection.
- **Other**: URL2PNG, Wannabrowser (for quick screenshots).

### Attachment & File Analysis Tools
- Compute hash: `sha256sum filename` (Linux) → get SHA-256.
- **VirusTotal**: https://www.virustotal.com/gui/ — Multi-engine scan + reputation (integrates with PhishTool).
- **Cisco Talos File Reputation**: https://talosintelligence.com/talos_file_reputation — Hash lookup.
- **Reversing Labs File Reputation**: https://register.reversinglabs.com/file_reputation

### Malware Sandbox Tools
- **Any.Run**: https://app.any.run/ — Interactive, real-time malware observation (network, processes, registry, screenshots). Classifies: Suspicious/Malicious.
- **Hybrid Analysis**: https://www.hybrid-analysis.com/ — Free community sandbox, behavioral detection of unknown threats.
- **Joe Sandbox**: https://www.joesecurity.org/ — Deep behavioral analysis, MITRE ATT&CK mapping, execution graphs, AI phishing detection.

### PhishTool (Main Automation Tool)
- Platform for phishing triage/response (free community edition).
- **Features**:
  - Auto-parses .eml → sender/recipient, timestamps, IPs, SMTP relays, X-headers.
  - Views text/HTML body.
  - Extracts URLs + attachments → hashes, metadata.
  - VirusTotal integration for verdicts.
  - Actions: strings/metadata/download files.
  - Tagging, verdicts, classification (e.g., whaling for executive targets).
- **Usage**:
  1. Upload .eml file.
  2. Review parsed metadata/URLs/attachments panes.
  3. Add VT API key for deeper scans.
  4. Inspect/download for sandbox if needed.
  5. Apply tags/verdict/classification to resolve case.

### Practical Cases (from Room Tasks)
- **Case 1**: Netflix impersonation → originating IP 209[.]85[.]167[.]226, domain etekno[.]xyz, shortened URL hxxps[://]t[.]co/yuxfZm8KPg.
- **Case 2**: Malicious PDF → SHA256: CC6F1A04B10BCB168AEEC8D870B97BD7C20FC161E8310B5BCE1AF8ED420E2C24, suspicious svchost.exe activity, malicious IPs 2[.]16[.]107[.]24 etc.
- **Case 3**: Malicious XLSX → SHA256: 5F94A66E0CE78D17AFC2DD27FC17B44B3FFC13AC5F42D3AD6A5DCFB36715F3EB, exploits CVE-2017-11882, domains biz9holdings[.]com etc., IPs 75[.]2[.]11[.]242 etc.

### Additional / Complementary Tools
- MXToolbox: https://mxtoolbox.com/
- PhishTank: https://phishtank.com/
- Spamhaus: https://www.spamhaus.org/
- eml_analyzer (GitHub): https://github.com/ninoseki/eml_analyzer

### Conclusion & Tips
- Develop your preferred workflow (e.g., headers → PhishTool → sandbox → IOCs).
- Always defang IOCs before searching/sharing.
- Tools reduce manual effort and risk compared to raw source inspection.
- Great practical room for SOC L1 phishing triage skills.

### Cheat Sheet (Quick Revision Table)

| Category              | Tool                  | Primary Use                              | Key Features / Notes                              | Website / Command                          |
|-----------------------|-----------------------|------------------------------------------|---------------------------------------------------|--------------------------------------------|
| Header Analysis      | Google Messageheader | Parse email headers                     | Delivery path, originating IP                     | https://toolbox.googleapps.com/apps/messageheader/analyzeheader |
| Header Analysis      | Message Header Analyzer | Visualize headers                     | Clean parsed view, anomalies                      | https://mha.azurewebsites.net/            |
| Header Analysis      | Mailheader.org       | Structured header insights              | Mail server → IP mapping                          | https://mailheader.org/show.cgi           |
| URL / Body           | CyberChef            | Extract/defang URLs & IPs               | Recipes for extraction & defanging                | https://gchq.github.io/CyberChef/         |
| URL Scanning         | URLScan.io           | Sandbox URL visit                       | Screenshots, DOM, brand impersonation             | https://urlscan.io/                       |
| File Reputation      | VirusTotal           | Hash / URL scan                         | Multi-engine + sandbox verdicts                   | https://www.virustotal.com/gui/           |
| File Reputation      | Cisco Talos          | File hash reputation                    | Quick lookup                                      | https://talosintelligence.com/talos_file_reputation |
| Sandbox              | Any.Run              | Interactive malware detonation          | Real-time behavior, network, processes            | https://app.any.run/                      |
| Sandbox              | Hybrid Analysis      | Community behavioral analysis           | Free, unknown threat detection                    | https://www.hybrid-analysis.com/          |
| Sandbox              | Joe Sandbox          | Deep behavioral insights                | MITRE ATT&CK, execution graphs                    | https://www.joesecurity.org/              |
| Automation           | PhishTool            | Phishing email triage & auto-analysis   | Parses .eml, URLs/attachments, VT integration, tags/verdicts | (Community edition signup)                |
| Hashing              | sha256sum            | Compute file hash                       | Linux command for SHA-256                         | `sha256sum filename`                      |

You can copy the entire response above and save it as **`Phishing-Analysis-Tools-Notes.md`** in your Git repo. Feel free to format further (e.g., add badges, TOC) or expand with your own findings!
