# LetsDefend-EventID-320-SharePoint-ToolShell-AuthBypass-RCE
Let's Defend Incident Report for SOC342 - SharePoint ToolShell Auth Bypass and RCE

## 1. 📋 Alert Overview
On July 22, 2025 at 01:07 PM, a Critical severity alert was triggered on the LetsDefend SIEM platform. The rule SOC342 - CVE-2025-53770 SharePoint ToolShell Auth Bypass and RCE fired against host SharePoint01, flagging an inbound POST request from external IP 107.191.58.76 targeting internal server 172.16.20.17.

<img width="1514" height="425" alt="image" src="https://github.com/user-attachments/assets/5e7dc98e-4a3d-4fe5-be54-3e0ba2ef976c" />

## 2. 🔍 Understanding the Vulnerability
CVE-2025-53770 (CVSS 9.8) is a critical RCE vulnerability caused by unsafe deserialization of untrusted data in on-premises SharePoint Servers. It forms the execution stage of the "ToolShell" exploit chain. A companion vulnerability, CVE-2025-53771, allows attackers to bypass authentication by crafting a request that mimics a legitimate SharePoint workflow using a forged Referer header. Wiz Together, these two CVEs enable a fully unauthenticated remote code execution attack against exposed SharePoint servers.

## 3. 🪵 Log Analysis
Reviewing the alert details, the following indicators were noted:

- 📡 HTTP Method: POST — unusual for the ToolPane endpoint, which is not intended for direct external access
- 🔗 Requested URL: /_layouts/15/ToolPane.aspx?DisplayMode=Edit&a=/ToolPane.aspx — the DisplayMode=Edit parameter attempts to enable page editing mode, while a=/ToolPane.aspx attempts to load a malicious file path
- 🎭 Referer: /_layouts/SignOut.aspx — a spoofed internal-looking referer crafted to bypass authentication checks
- 📦 Content-Length: 7699 bytes — an unusually large payload for this endpoint, consistent with an embedded deserialization exploit or webshell
- ⚠️ Device Action: Allowed — the firewall/WAF did not block the request, meaning the payload reached the server

The alert trigger reason confirmed: "Suspicious unauthenticated POST request targeting ToolPane.aspx with large payload size and spoofed referer indicative of CVE-2025-53770 exploitation."

## 4. 🌍 Source IP Reputation Check
The source IP 107.191.58.76 was checked against threat intelligence platforms (VirusTotal / AbuseIPDB). The VirusTotal scan confirmed the source IP address as malicious, proving the alert is a true positive requiring further investigation. The IP belongs to a Data Center/Web Hosting block located in the United States and was flagged by multiple sources.

<img width="1232" height="598" alt="image" src="https://github.com/user-attachments/assets/2ac15807-d2d7-4bef-9299-a045594c2f04" />

## 5. 💻 Endpoint Investigation
Navigating to Endpoint Security for SharePoint01, the host process and terminal history showed post-exploitation activity. At 2025-07-22 13:07:11, PowerShell.exe ran an encoded command on the compromised host Medium, confirming the RCE payload was successfully executed after the initial HTTP POST.
The attacker initially dropped and compiled a custom C# executable (payload.exe) using the C# compiler (csc.exe), then created a malicious ASPX webshell (spinstall0.aspx) within a web-accessible SharePoint directory. A PowerShell command was subsequently run to retrieve sensitive cryptographic machine keys from the server's configuration via .NET reflection — suggesting a multi-phase attack designed to maintain persistent access and forge authentication tokens

## 6. 📝 Playbook Answers & Determinations

| ❓ Question                   | 💬 Answer                      | 📌 Rationale                                                             |
| ---------------------------- | ------------------------------ | ------------------------------------------------------------------------ |
| 🚨 Is Traffic Malicious?     | **Malicious**                  | Confirmed bad source IP, spoofed referer, oversized unauthenticated POST |
| ✅ Was the Attack Successful? | **Yes**                        | PowerShell encoded command executed on the host post-request             |
| 🔄 Direction of Traffic      | **Internet → Company Network** | Public IP to internal RFC 1918 address                                   |
| 🧪 Planned Test?             | **Not Planned**                | No change ticket or authorized test on record                            |
| 💥 Attack Type               | **Other**                      | RCE via insecure deserialization (not standard SQLi/XSS/etc.)            |
| 📢 Tier 2 Escalation Needed? | **Yes**                        | Successful RCE on a production SharePoint server requires escalation     |

## 7. 🏁 Verdict: True Positive ✅
This alert is a True Positive. The threat actor successfully exploited the ToolShell chain against SharePoint01 — bypassing authentication via a spoofed Referer header, delivering a large deserialization payload to ToolPane.aspx, and achieving remote code execution resulting in webshell deployment and MachineKey harvesting.

## 8. 🔧 Containment & Remediation

- 🔌 Immediately isolate SharePoint01 from the network to prevent lateral movement or further exfiltration
- 🔎 Hunt for webshells — specifically look for spinstall0.aspx or similar files dropped in web-accessible SharePoint directories
- 🔑 Rotate ASP.NET MachineKeys — the attacker harvested these, which can be used to forge authenticated tokens
- 🩹 Apply the July 2025 patches addressing CVE-2025-53770 and CVE-2025-53771
- 🚫 Block the attacker IP (107.191.58.76) at the perimeter firewall
- 📊 Audit all SharePoint logs for the period surrounding the incident for any additional lateral movement or data access
- 🛡️ Enable AMSI and deploy Microsoft Defender for Endpoint on all SharePoint servers per Microsoft's official mitigation guidance

---
This report was generated as a part of a Digital Forensics and Incident Response (DFIR) exercise.
