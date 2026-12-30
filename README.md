# Windows-Failed-Login-Detection-and-Investigation-Using-Wazuh-SIEM
 I configured Wazuh SIEM to monitor Windows authentication events
In my cybersecurity home lab, I configured Wazuh SIEM to monitor Windows authentication events. I simulated a failed login involving the Administrator account and successfully detected Windows Event ID 4625.

Wazuh generated Rule ID 60122 with a severity level of 5. I investigated the alert and identified Logon Type 7, indicating a workstation unlock attempt.

This exercise demonstrated my ability to generate security events, monitor endpoint activity, analyze authentication logs, and investigate alerts using Wazuh SIEM.
