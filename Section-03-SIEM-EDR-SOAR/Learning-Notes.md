Learning Notes – Section 03

1. Endpoint Detection and Response (EDR)

What is EDR?

Endpoint Detection and Response (EDR) is a cybersecurity technology designed to continuously monitor endpoint devices such as workstations, laptops, and servers to detect suspicious activities and support incident investigation and response.

EDR collects endpoint telemetry, including process execution, network connections, file activity, and user behavior.

Key EDR Capabilities

- Endpoint Monitoring: Continuously monitors activities on endpoint devices.
- Threat Detection: Identifies suspicious behavior and potential security threats.
- Investigation: Provides detailed endpoint telemetry to help analysts understand suspicious activities.
- Threat Hunting: Helps security analysts search for indicators of compromise and malicious behavior.
- Incident Response: Supports response actions such as isolating compromised endpoints.

Important Endpoint Telemetry

EDR solutions can collect information such as:

- Process names and command-line arguments.
- Parent and child process relationships.
- File creation and modification activities.
- Network connections.
- User account activity.
- Registry changes on Windows systems.

Practical SOC Scenario

Scenario: Suspicious PowerShell Execution

A SOC analyst receives an alert indicating that PowerShell was executed with suspicious command-line arguments on an employee's workstation.

The analyst should investigate:

1. The process name and command-line arguments.
2. The parent process that launched PowerShell.
3. The username associated with the activity.
4. The process execution timestamp.
5. Any suspicious network connections.
6. Related endpoint activities.

Based on the collected evidence, the analyst can determine whether the activity is legitimate or potentially malicious.

If the endpoint is confirmed to be compromised, the analyst may recommend containment actions, such as isolating the device, according to organizational procedures and authorization.

Key Takeaways

- EDR provides visibility into endpoint activities.
- Process relationships are important during investigations.
- Endpoint telemetry helps analysts understand suspicious behavior.
- EDR supports threat detection, investigation, and incident response.
