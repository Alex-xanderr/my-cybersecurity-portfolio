# NIST Cybersecurity Framework Incident Analysis

## Overview

This project is about analysing a network security incident which an organization had a network outage for approximately two hours.

The incident was due to an attacker sending lots of ICMP packets to the network. Using the five functions of the NIST Cybersecurity Framework the analysis looks at how the organisation identified, protected, detected, responded and recovered from the incident.

This analysis follows the five-function model used in the original course activity. The updated NIST Cybersecurity Framework 2.0 includes Govern as an additional sixth function.

## Objectives

The objectives of this activity were to:

1. Understand the five functions of the NIST Cybersecurity Framework.
2. Look at how an organisation responds to a network security incident.
3. Identify security gaps that caused the incident.
4. Recommend measures to improve the organisation's security posture.

## Incident Summary

After an attacker sent ICMP packets to flood the organisations network the company suffered a network outage.

It was found during the investigation that the firewall was not correctly configured and there was no rate limiting in place which made it difficult for the company to deal with the traffic.

This resulted in the network being down and the IT team having to take action to get the service back up.

## Analysis Using the NIST Cybersecurity Framework

### 1. Identify

This is about understanding what the organisations’ systems, assets, risks and security environment is.

The incident highlighted the need for organisations to identify their network infrastructure and understand the risk associated with weak network security configuration.

### 2. Protect

This is about putting in place some controls to minimise the effect of a security incident.

It was clear from this incident that there needs to be better configuration of firewalls and rate limiting. It was therefore suggested that the organisation look at stronger firewall settings, system hardening and regular security reviews.

### 3. Detect

This is about being able to detect a Cybersecurity incident.

It was shown that there needs to be more monitoring of the network and some form of detection capability. IDS/IPS was one of the recommendations.

### 4. Respond

This function covers the actions taken after a cybersecurity incident is identified.

The IT team responded by blocking the incoming ICMP traffic and taking less critical services offline to reduce the impact on the network.

The team also needed to preserve relevant logs and investigate the incident.

### 5. Recover

This function focuses on restoring affected systems and services after an incident.

The organisation put the critical services first and then the others. They also looked at the Confidentiality, Integrity and Availability of the data.

## Recommendations

Based on the analysis, the following improvements were recommended:

1. Conduct regular security audits.
2. Configure firewall rules appropriately.
3. Implement rate limiting and network hardening.
4. Introduce IDS/IPS capabilities and continuous monitoring.
5. Provide cybersecurity awareness training.
6. Preserve incident logs to support future investigations.
7. Establish a clear process for restoring services after an incident.

## Skills Demonstrated

1. Understanding the NIST Cybersecurity Framework.
2. Incident analysis and documentation.
3. Network security fundamentals.
4. Identification of security gaps.
5. Development of security recommendations.
6. Understanding incident response and recovery.

## Reflection

This activity helped me understand how the NIST Cybersecurity Framework could be used in a real world security scenario. I realised that good Cybersecurity is not just about responding to an attack but also about identifying the risk, putting in place the controls, monitoring what is happening and then recovering after an incident.
