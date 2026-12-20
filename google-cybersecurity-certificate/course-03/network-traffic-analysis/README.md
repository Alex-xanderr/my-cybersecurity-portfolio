# Network Traffic Analysis

## Overview

This project documents an investigation into why users were unable to connect to a web site.

The investigation consisted of looking at the network traffic log to find out what was causing the problem.

## Objectives

The objectives of this activity were to:

1. Analyse network traffic to identify communication errors.
2. Understand the role of DNS in accessing websites.
3. Interpret ICMP error messages.
4. Identify the likely cause of the connectivity issue.

## Investigation

Traffic analysis showed that a DNS request was made but did not get to the DNS service.

In the network log there was an ICMP error stating that UDP port 53 on the destination address was unreachable.

Port 53 is commonly used by DNS. Therefore either the DNS service was down or the traffic to it was being blocked.

## Findings

It was found that the problem with accessing the site was probably due to a DNS connectivity issue.

The user could not resolve the domain name to an IP address without a successful DNS look up.

## Skills Demonstrated

1. Network traffic analysis.
2. DNS fundamentals.
3. ICMP error interpretation.
4. Network troubleshooting.
5. Technical documentation.

## Reflection

It helped me to see how DNS and ICMP work together for network communications and that analysing the network traffic helps to identify what the problem is.
