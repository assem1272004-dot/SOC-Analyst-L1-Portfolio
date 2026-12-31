MITRE ATT&CK Framework

Introduction

MITRE ATT&CK is a globally recognized knowledge base of adversary tactics, techniques, and procedures (TTPs) based on real-world observations.

It helps cybersecurity professionals understand how attackers operate and how their activities can be detected and analyzed.

SOC analysts use MITRE ATT&CK to investigate suspicious activities, map detected behaviors, and improve security detection capabilities.

Core Components

1. Tactics

Tactics represent the attacker's objectives or goals.

Examples:

- Initial Access
- Execution
- Persistence
- Privilege Escalation
- Defense Evasion
- Credential Access
- Discovery
- Lateral Movement
- Collection
- Exfiltration
- Impact

2. Techniques

Techniques describe how attackers achieve their objectives.

For example:

Under the Execution tactic:

- PowerShell (T1059.001)
- Windows Command Shell (T1059.003)

Under the Credential Access tactic:

- OS Credential Dumping (T1003)

3. Sub-techniques

Sub-techniques provide more specific details about how a technique is implemented.

For example:

- T1059: Command and Scripting Interpreter
- T1059.001: PowerShell
- T1059.003: Windows Command Shell

4. Procedures

Procedures describe the specific ways an attacker implements a technique in a real attack.

They provide practical context about adversary behavior.

MITRE ATT&CK Matrices

MITRE ATT&CK provides different matrices for different environments.

Examples:

- Enterprise ATT&CK: Covers Windows, Linux, macOS, cloud, and enterprise environments.
- Mobile ATT&CK: Focuses on mobile platforms.
- ICS ATT&CK: Focuses on Industrial Control Systems.

Practical SOC Scenario

A SOC analyst investigates suspicious PowerShell activity on a Windows endpoint.

The investigation reveals that PowerShell was used to execute an encoded command.

The analyst can map the observed behavior to:

- Tactic: Execution
- Technique: Command and Scripting Interpreter
- Sub-technique: PowerShell (T1059.001)

This mapping helps the SOC team understand the attacker's behavior and create appropriate detection rules.

How SOC Analysts Use MITRE ATT&CK

- Map suspicious activities to known adversary techniques.
- Understand attacker behavior.
- Improve threat hunting.
- Identify detection gaps.
- Build and improve SIEM detection rules.
- Support incident investigation and reporting.

Key Takeaway

MITRE ATT&CK provides a structured way to understand and classify real-world adversary behavior.

For SOC analysts, it is an important resource for investigating attacks, mapping techniques, and improving threat detection.

---

Learning Source: TryHackMe – MITRE ATT&CK
