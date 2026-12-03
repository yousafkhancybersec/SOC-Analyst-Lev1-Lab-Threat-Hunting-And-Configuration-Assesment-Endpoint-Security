# SOC Analyst L1 Lab – Threat Hunting & Configuration Assessment | Endpoint Security

## Project Overview

This repository documents my hands-on practice with **Wazuh SIEM**, focusing on Windows endpoint monitoring, threat hunting, security event investigation, and Security Configuration Assessment (SCA).

The goal of this lab was to understand how a SOC Analyst L1 can use endpoint telemetry to review authentication activity, investigate potentially suspicious events, and assess whether a Windows endpoint follows recommended security configurations.

This is an independent learning project created to strengthen my practical Blue Team and SOC monitoring skills.

## Lab Environment & Tools

- **Wazuh SIEM** – Security event monitoring, threat hunting, and configuration assessment
- **Windows endpoint** – Source of Windows Security Event Logs and endpoint configuration data
- **Wazuh Security Configuration Assessment (SCA)** – Policy-based configuration checks
- **Ubuntu Linux** – Wazuh server environment

## 1. Threat Hunting – Windows Security Event Analysis

I used the Wazuh Threat Hunting interface to review Windows Security Event Logs and understand what different event records can reveal during a security investigation.

### Event IDs investigated

| Windows Event ID | Meaning | Why a SOC Analyst monitors it |
|---|---|---|
| **4624** | An account was successfully logged on | Review successful logons, account usage, logon type, and source information where available. |
| **4625** | An account failed to log on | Identify repeated or unusual authentication failures that may indicate password guessing or brute-force activity. |
| **4672** | Special privileges assigned to a new logon | Review logons granted sensitive privileges and validate whether the account and activity are expected. |

I also reviewed additional Windows event records during the lab to build familiarity with security telemetry and the investigation process.

### SOC L1 investigation considerations

When reviewing these events, a SOC Analyst should correlate the event with relevant context instead of treating an individual event as proof of an attack. Useful details can include:

- Account name and account domain
- Timestamp and frequency of events
- Logon type
- Source workstation or IP address, when recorded
- Whether the activity matches the user's normal behavior
- Related events involving the same account or endpoint

**Example investigation:** A high volume of Event ID 4625 records for one account may warrant investigation. The analyst can review the source, timing, account context, and any subsequent Event ID 4624 success to determine whether the activity is suspicious.

## 2. Security Configuration Assessment (SCA)

I explored Wazuh's **Security Configuration Assessment** capability to understand how an endpoint's security settings can be checked against defined security policies and configuration requirements.

During this exercise, I reviewed SCA-related findings and identifiers displayed in the Wazuh interface, including:

- **26000**
- **26001**
- **26003**
- **26004**
- Other related assessment findings shown during the lab

These are Wazuh SCA-related alert/rule identifiers observed during the exercise; they are **not Windows Security Event IDs**.

### What I learned

- How SCA policy checks are presented in Wazuh
- How to review passed and failed configuration checks
- How to identify settings that may weaken endpoint security
- Why security baselines and consistent configurations matter
- How assessment findings can guide remediation and follow-up verification

A failed check should be reviewed against the actual endpoint configuration and the applicable policy before making changes. Not every failed check automatically means the endpoint has been compromised.

## 3. Screenshots & Lab Evidence

The **[Screenshots](./Screenshots/)** folder contains the visual evidence captured during this practical exercise.

### Evidence gallery

| Screenshot | Lab evidence |
|---|---|
| [Screenshot 1](./Screenshots/Screenshot%201.png) | Wazuh lab evidence |
| [Screenshot 2](./Screenshots/Screenshot%202.png) | Wazuh lab evidence |
| [Screenshot 3](./Screenshots/Screenshot%203.png) | Wazuh lab evidence |
| [Screenshot 4](./Screenshots/Screenshot%204.png) | Wazuh lab evidence |
| [Screenshot 5](./Screenshots/Screenshot%205.png) | Wazuh lab evidence |
| [Screenshot 6](./Screenshots/Screenshot%206.png) | Wazuh lab evidence |
| [Screenshot 7](./Screenshots/Screenshot%207.png) | Wazuh lab evidence |
| [Screenshot 8](./Screenshots/Screenshot%208.png) | Wazuh lab evidence |
| [Screenshot 9](./Screenshots/Screenshot%209.png) | Wazuh lab evidence |

## Skills Practiced

- SOC Analyst L1 monitoring and alert review
- Threat hunting fundamentals
- Wazuh SIEM navigation and investigation
- Windows Security Event Log analysis
- Authentication monitoring (Events 4624 and 4625)
- Privileged logon monitoring (Event 4672)
- Security Configuration Assessment (SCA)
- Endpoint security posture review
- Basic investigation and event correlation

## Key Takeaways

This lab gave me practical exposure to two important areas of SOC operations: investigating endpoint activity through Windows Security Events and reviewing endpoint configurations through Wazuh SCA.

I am continuing to build my SOC Analyst L1 skills through hands-on exercises, learning how to examine evidence, validate suspicious activity, and understand security findings before recommending an appropriate response.

---

**Author:** Yousaf Shafi ullah Khan  
**Focus:** SOC Analyst L1 | Blue Team | Wazuh SIEM | Threat Hunting | Endpoint Security

**Project type:** Independent hands-on learning lab
