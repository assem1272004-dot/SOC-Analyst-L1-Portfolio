Cyber Kill Chain

Introduction

The Cyber Kill Chain is a cybersecurity framework developed by Lockheed Martin to describe the different stages of a cyber attack.

It helps security analysts understand how attackers plan, execute, and complete their attacks.

The framework consists of seven stages, starting with reconnaissance and ending with actions on objectives.

The Seven Stages of Cyber Kill Chain

1. Reconnaissance

The attacker gathers information about the target before launching an attack.

Examples:

- Identifying employees.
- Collecting email addresses.
- Discovering IP addresses and domains.
- Scanning for open ports and services.

2. Weaponization

The attacker prepares a malicious payload or exploit to target the victim.

Examples:

- Creating malicious documents.
- Preparing malware.
- Combining an exploit with a malicious payload.

3. Delivery

The attacker delivers the malicious payload to the target.

Common delivery methods:

- Phishing emails.
- Malicious attachments.
- Compromised websites.
- Removable media.

4. Exploitation

The attacker exploits a vulnerability or weakness to execute malicious code.

Examples:

- Exploiting vulnerable software.
- Abusing application vulnerabilities.
- Executing malicious code through a compromised document.

5. Installation

The attacker installs malware or establishes persistence on the compromised system.

Examples:

- Installing a backdoor.
- Creating persistence mechanisms.
- Establishing unauthorized access.

6. Command and Control (C2)

The compromised system establishes communication with attacker-controlled infrastructure.

This allows attackers to:

- Send commands.
- Receive information.
- Control compromised systems remotely.

7. Actions on Objectives

The attacker performs activities to achieve the final objective.

Examples:

- Data exfiltration.
- Data destruction.
- Data encryption.
- Disruption of business operations.

Practical SOC Scenario

A company employee receives a phishing email containing a malicious PDF attachment.

The employee opens the file, and the attacker exploits a vulnerability in the PDF reader to execute malicious code.

A backdoor is installed, allowing the compromised device to communicate with an external Command and Control server.

The attacker then attempts to collect sensitive company information.

A SOC analyst can use the Cyber Kill Chain to understand the attack progression, identify the stage reached, and determine where defensive controls can interrupt the attack.

Why Is Cyber Kill Chain Important for SOC Analysts?

- Helps understand attack progression.
- Supports incident investigation.
- Helps identify opportunities to interrupt attacks.
- Improves security monitoring and detection.
- Provides a structured way to analyze adversary activities.

Key Takeaway

The Cyber Kill Chain provides a structured model for understanding how cyber attacks progress.

For SOC analysts, understanding these stages helps identify malicious activities, investigate incidents, and detect attacks before attackers achieve their objectives.

---

Learning Source: TryHackMe – Cyber Kill Chain
