# SSH Remote Access: Android to Linux Mint

A beginner practical lab exploring SSH, remote Linux administration, networking and secure authentication.

## 1. Background and Motivation

This project started while I was working through day 21 of the advent of Cyber on TryHackMe.

I was about to begin the room when i found out that I had reached my usage limit for the AttackBox provided by TryHackMe, so I needed another way to continue working on the room. I explored connecting to the environment through my laptop using SSH.

This was my first real experience using SSH and It introduced me to the idea of accessing and managing another machine remotely.

I got interested in finding out how this worked, the communication between machines on a network and the authentication side of things.

I then took this interest further by setting up an SSH connection from my Android phone to my Linux Mint laptop.

## 2. Project Objectives

The objectives for this lab were to:

- Understand the basics of SSH and remote access.
- Explore client-server communication.
- Understand IP addresses, TCP and network ports.
- Install and configure an SSH server on Linux Mint.
- Establish a remote connection using an Android SSH client.
- Explore password-based authentication.
- Run Linux commands remotely.
- Investigate basic networking and firewall configurations.

## 3. Lab Environment

| Component | Description |
|---|---|
| Server | Lenovo IdeaPad 5 |
| Operating System | Linux Mint XFCE |
| Client | Android smartphone |
| Android application | ConnectBot |
| SSH implementation | OpenSSH Server |
| Network | Android mobile hotspot |
| Protocol | SSH |
| Default SSH port | TCP 22 |
| Authentication | Password-based |

## 4. Concepts Explored

### Secure Shell (SSH)

SSH is a network protocol that provides secure remote access to another computer.

It allows users to execute commands and manage a remote machine through an encrypted connection.

### Client and Server Architecture

In this experiment, my Android phone was the SSH client, while my Linux Mint laptop was the SSH server.

The client made the connection, while the server accepted the connection request and did the authentication.

### IP Addresses

An IP address is used to identify a device or interface on a network.

I looked at IPv4 and IPv6 addresses and used my laptop’s local IPv4 address to make the connection.

### Network Ports

A port is a logical endpoint which allows a network service to accept connections.

SSH uses TCP port 22 by default.

The IP address identifies the host while the port identifies the service .

### Authentication

I looked into password based authentication where the user provides their Linux account details to log on.

I also looked at SSH public and private key authentication as an alternative authentication method. But this form of authentication was not done in this experiment.

## 5. Implementation and Configuration

### Step 1: Checking OpenSSH Server

I first checked whether the OpenSSH server package was installed on my Linux Mint system.

```bash
dpkg -l openssh-server
```

The output showed that the package was already installed.

### Step 2: Starting the SSH Service

I started the SSH service using:

```bash
sudo systemctl start ssh
```

I then verified its status:

```bash
sudo systemctl status ssh
```

The service was successfully activated and showed an active running status.

### Step 3: Identifying Network Information

I used the following commands to inspect my system's network information:

```bash
hostname -I
```

```bash
ip -4 addr
```

```bash
ip route
```

These commands helped me understand the IP addresses assigned to my laptop and its network configuration.

### Step 4: Checking the SSH Listening Port

I used:

```bash
sudo ss -ltnp | grep ':22'
```

This allowed me to look at the listening TCP sockets to verify that the SSH service was listening on port 22.

### Step 5: Firewall Inspection

I inspected the firewall configuration using:

```bash
sudo ufw status
```

I also used:

```bash
sudo ufw status verbose
```

This introduced me to firewall policiess especially the difference between incoming and outgoing traffic.

I had some problems when I wanted to connect initially and investigated possible causes, including my firewall configuration and network connectivity.

### Step 6: Establishing the Remote Connection

I installed ConnectBot on my Android phone and configured an SSH connection using:

- My Linux Mint username.
- My laptop's local IPv4 address.
- SSH as the connection protocol.
- TCP port 22.

The connection was established over my phone's mobile hotspot.

### Step 7: Remote Linux Commands

After establishing the connection, I experimented with Linux commands through the remote terminal.

Some of the commands included:

```bash
pwd
```

```bash
ls
```

```bash
whoami
```

```bash
hostname
```

```bash
uname -a
```

These commands helped me to explore the remote system, find out who the current user was, what the working directory was and get some info on the system.

There is not a screenshot for each command but this was all part of my practical exercise.

## 6. Authentication: What I Learned

This experiment introduced me to two SSH authentication approaches.

**Password Authentication**

This method uses the username and password of an authorised Linux account.

It was the authentication method used in this lab.

**SSH Key Authentication**

This method uses a cryptographic key pair that consists of a public key and a private key.

The public key is put onto the server and the private key remains securely on the client side.

I have looked at how this works but I did not actually implement it in this experiment.

## 7. Challenges and Troubleshooting

My first connection from ConnectBot failed. I checked that the SSH service was running and listening on port 22. The system logs then showed that my firewall (UFW) was blocking my phone. I kept the firewall on, added a narrow rule to allow the connection, and logged in successfully.


Instead of immediately changing configurations, I investigated different parts of the connection process.

This included:

- Confirming if OpenSSH Server is installed.
- Finding out whether the SSH process is running.
- Checking whether SSH is listening on Port 22.
- Looking at the firewall configuration.
- Checking network interfaces & routing.
- Learning about how the phone and laptop communicate over a local network.

This exercise gave me an insight into the fact that successful remote access relies on a combination of multiple factors.

## 8. Evidence

Screenshots documenting the experiment are available in the `evidence/` directory.

The evidence includes terminal outputs, SSH service information, network configuration, firewall inspection and the remote connection process.

## 9. Key Takeaways

This lab helped me learn more about the workings of computer networking than just using Linux commands.

The following were some of my most important takeaways:

- Understanding the relationship between SSH clients and servers.
- Learning how SSH services are managed in Linux.
- Understanding the purpose of IP addresses and network ports.
- Exploring how firewalls influence incoming network connections.
- Gaining practical experience with remote Linux administration.
- Understanding the difference between password and public key authentication.

Most importantly, this lab taught me how to solve problems in a systematic manner rather than blindly running commands and changing settings.

## 10. Future Improvements

There are still areas I plan to explore as I continue learning.

- Set up SSH with public key authentication.
- Compare password authentication and public key authentication in practice.
- Explore SSH security configurations.
- Study SSH logging.
- Test remote access between computers in different networks.

## Conclusion

This was the first time I explored SSH remote access by myself using two personal devices.

An effort to learn about a different way other than TryHackMe's AttackBox turned out to be an exercise in learning about networking, Linux administration, and secure communication over remote connections.

The value of experimentation, problem-solving, and understanding what goes on behind the scenes was made clear through this exercise.

This is part of my ongoing practical exercises for building cybersecurity foundations.
