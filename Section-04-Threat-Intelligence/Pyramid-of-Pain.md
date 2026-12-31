Pyramid of Pain

Introduction

The Pyramid of Pain is a cybersecurity concept that explains how difficult it is for attackers to change different indicators associated with their malicious activities.

It helps security analysts understand why detecting attacker behavior is often more effective than relying only on traditional Indicators of Compromise (IOCs).

The higher an indicator is in the pyramid, the more difficult and painful it becomes for an attacker to change it.

The Seven Levels of the Pyramid

1. Hash Values

Hash values are unique identifiers generated from files.

Examples:

- MD5
- SHA1
- SHA256

SOC analysts use file hashes to identify known malicious files.

However, attackers can easily modify a file to generate a different hash.

2. IP Addresses

IP addresses identify devices communicating over a network.

Security analysts can monitor and block suspicious IP addresses associated with malicious infrastructure.

Attackers can change IP addresses by using different servers or infrastructure.

3. Domain Names

Domain names are used by attackers to communicate with compromised systems or host malicious content.

Examples include suspicious domains used for:

- Command and Control (C2).
- Phishing campaigns.
- Malware distribution.

Changing domains requires more effort than simply modifying a file hash or changing an IP address in many cases.

4. Network Artifacts

Network artifacts are observable patterns or characteristics found in network traffic.

Examples:

- Specific User-Agent strings.
- Unusual HTTP headers.
- URI patterns.
- Specific communication patterns.

These artifacts can help analysts identify malicious network activity.

5. Host Artifacts

Host artifacts are traces left on an infected system.

Examples:

- Registry modifications.
- Suspicious files.
- Unusual processes.
- Persistence mechanisms.

These artifacts help SOC analysts investigate suspicious activities on endpoints.

6. Tools

Tools are software or utilities used by attackers to perform malicious activities.

Examples:

- Mimikatz.
- PsExec.
- Cobalt Strike.

Detecting attacker tools can help security teams identify malicious operations.

7. Tactics, Techniques, and Procedures (TTPs)

TTPs represent the behaviors and methods attackers use to achieve their objectives.

- Tactics: The attacker's goals.
- Techniques: How the attacker achieves those goals.
- Procedures: The specific implementation of those techniques.

TTPs are considered the most difficult level for attackers to change because changing them may require changing their overall attack methodology.

Why Is the Pyramid Important for SOC Analysts?

Understanding the Pyramid of Pain helps SOC analysts:

- Move beyond basic IOC detection.
- Identify attacker behavior.
- Improve threat hunting activities.
- Develop more effective detection rules.
- Understand the impact of different indicators on attackers.

Practical SOC Scenario

A SOC analyst detects malware communicating with a suspicious external IP address.

After investigation, the analyst discovers that the attacker frequently changes the malware file hash but continues using similar PowerShell commands and communication techniques.

Instead of relying only on file hashes, the analyst focuses on identifying behavioral patterns and techniques.

This approach makes detection more resilient to changes in basic indicators.

Key Takeaway

The Pyramid of Pain demonstrates that understanding attacker behavior is often more valuable than relying only on easily changed indicators.

For SOC analysts, focusing on TTPs can improve threat detection and make defensive operations more effective.

---

Learning Source: TryHackMe – Pyramid of Pain
