---
tags:
  - Notes
  - CS3520
---
# Basic Security (Chapter 53)
The goal of security is to protect
- integrity of the information stored in the system
- physical resources of the computer system
The security system prevents unauthorized access, malicious destruction or alteration of data, and accidental introduction of inconsistency.

The requirements of security mechanisms are
- __Confidentiality__: information maintained by a computer system is accessible only by authorized parties (users and the process that run as/representing those users)
- __Integrity__: a computer system's resources can be modified only by authorized parties
- __Availability__: a computer system can be accessible at requested times by authorized parties
- __Authenticity__: a computer system can verify the identity of a user

## Security Violation Categories
- __Breach of confidentiality__: unauthorized reading of data
- __Breach of integrity__: unauthorized modification of data
- __Breach of availability__: unauthorized destruction of data
- __Theft of service__: unauthorized use of resources
- __Denial of service (DOS)__: prevention of legitimate use

__Intruders__ are those who attempt to breach security through __vulnerabilities__—weaknesses in the security of a system, like a buffer not protected from overflow.
A __threat__ is anything that leads to loss or corruption of data or physical damage to the hardware and/or infrastructure, like theft, fire, virus, or spyware.
An __attack__ is an attempt to breach security through accident or malice.

## Program Threats
- __Malware__ are software designed to exploit, disable, or damage computer system.
	- Malware thrives when there is a violation of the Principle of Least Privilege—every privileged user of the system should operate using the least amount of privilege necessary to complete the job.
- __Trojan Horse__ is a program that looks legitimate but can take control of your computer
	- __Spyware__ are programs frequently installed with legitimate software to display ads and capture user data
- __Ransomware__ locks up data via encryption, demanding payment to unlock it

## System and Network Threats
![[systemandnetworkthreats.png]]

__Denial of Service__
- Overload the targeted computer preventing it from doing any useful work
- __Distributed Denial of Service (DDOS)__: attacks come from multiple sites at once
- Consider the TCP-connection handshake
	- How many connections can the OS handle?
- Consider traffic to a web site
	- How can you tell the difference between being a target and being really popular?

__Port Scanning__
- Automated attempt to connect to a range of ports on one or a range of IP addresses
- Detection of running services in order to identify vulnerabilities
- Detection of OS and version running on system