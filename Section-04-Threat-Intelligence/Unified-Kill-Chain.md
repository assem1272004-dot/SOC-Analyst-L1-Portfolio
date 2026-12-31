Unified Kill Chain

Introduction

The Unified Kill Chain is a cybersecurity framework that combines and expands concepts from different attack models to provide a more comprehensive understanding of cyber attacks.

It helps security analysts understand attacker activities before, during, and after gaining access to a target environment.

Unlike the traditional Cyber Kill Chain, the Unified Kill Chain provides a broader view of adversary behavior, including activities such as lateral movement, privilege escalation, and maintaining access.

The Three Main Phases

The Unified Kill Chain organizes attacker activities into three main phases:

1. In

This phase focuses on how attackers gain initial access to the target environment.

Common activities include:

- Reconnaissance.
- Resource Development.
- Initial Compromise.
- Social Engineering.
- Exploitation.

2. Through

After gaining access, attackers attempt to expand their control and move through the compromised environment.

Common activities include:

- Establishing persistence.
- Privilege escalation.
- Defense evasion.
- Internal reconnaissance.
- Lateral movement.
- Command and Control.

3. Out

This phase focuses on achieving the attacker's objectives and interacting with or extracting valuable information from the target environment.

Common activities include:

- Collection.
- Data staging.
- Exfiltration.
- Impact.
- Achieving the attacker's objectives.

Important Concepts

Initial Access

The attacker gains an entry point into the target environment.

Persistence

The attacker maintains access to a compromised system.

Privilege Escalation

The attacker attempts to gain higher permissions.

Defense Evasion

The attacker tries to avoid security detection.

Lateral Movement

The attacker moves from one compromised system to another within the network.

Collection

The attacker gathers valuable information from compromised systems.

Exfiltration

The attacker transfers stolen data outside the target environment.

Practical SOC Scenario

An attacker sends a phishing email to an employee and successfully compromises the employee's workstation.

After gaining access, the attacker establishes persistence, escalates privileges, and moves laterally to another system.

The attacker then collects sensitive company data and attempts to transfer it outside the organization.

A SOC analyst can use the Unified Kill Chain to understand the attacker's activities across the environment and identify opportunities to detect and interrupt the attack.

Why Is Unified Kill Chain Important for SOC Analysts?

- Provides a broader view of cyber attacks.
- Helps identify attacker activities beyond initial compromise.
- Supports incident investigation and threat hunting.
- Helps analysts understand lateral movement and privilege escalation.
- Improves the ability to detect attacks across different stages.

Key Takeaway

The Unified Kill Chain provides a broader understanding of adversary behavior by examining activities throughout an attack.

For SOC analysts, it helps connect individual security events into a larger attack story.

---

Learning Source: TryHackMe – Unified Kill Chain
