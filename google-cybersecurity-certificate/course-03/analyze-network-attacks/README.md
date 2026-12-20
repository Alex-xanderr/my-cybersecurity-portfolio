# Analyse Network Attacks

## Overview

This project details the investigation into a Denial of Service (DoS) incident where there was a SYN flood attack.

The website had users experiencing connection time-outs due to the server being swamped with connection requests.

## Objectives

The objectives of this activity were to:

1. Understand how SYN flood attacks work.
2. Examine network logs to identify suspicious traffic patterns.
3. Understand how TCP connection establishment can be abused.
4. Analyse the impact of the attack on legitimate network users.

## Investigation

This investigation involved looking at some network logs which showed that the server was getting a lot of SYN requests.

In order to understand what happened, I needed to look at the TCP three-way-handshake which is the method used to set up a TCP connection.

The handshake involves three steps:

1. The client sends a SYN request to initiate a connection.
2. The server responds with a SYN ACK.
3. The client sends an ACK to complete the connection.

In a SYN flood attack, an attacker sends lots of SYN’s but does not finish the connection. Therefore the server now has lots of half-open connections and is using up its resources needed for legitimate connections.

## Findings

The network logs indicated that the server was overwhelmed by SYN requests.

The large number of incomplete connection attempts affected the server's ability to handle legitimate traffic, which resulted in connection timeouts for real website users.

This behaviour was consistent with a SYN flood attack, a type of Denial of Service attack.

## Skills Demonstrated

1. Network attack analysis.
2. Understanding TCP communication.
3. Identifying suspicious network traffic.
4. Understanding Denial of Service attacks.
5. Technical investigation and documentation.

## Reflection

This exercise helped me to see how weaknesses in normal network communications could be exploited to cause disruption.

It also increased my understanding of TCP connection setup and the use of network logging to detect possible malicious activity.
