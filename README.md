_This project has been created as part of the 42 curriculum by fconde-p._

# NetPractice

# Description

section that clearly presents the project including its goal and a brief overview;

# Instructions

section containing any relevant information about compilation, installation, and/or execution.

this must explain how to run the training interface (e.g., using run.sh), how to export conĄgurations, and submission requirements.

# Resources

section listing classic references related to the topic (documentation, articles, tutorials, etc.), as well as a description of how AI was used -- specifying for which tasks and which parts of the project.

[O que é protocolo de controle de transmissão TCP/IP? - Fortinet](https://www.fortinet.com/br/resources/cyberglossary/tcp-ip)  
[O que é IP e o que é TCP? - Cloudflare](https://www.cloudflare.com/pt-br/learning/ddos/glossary/tcp-ip/)  
[Intro to subnetting - Geeks for geeks](https://www.geeksforgeeks.org/computer-networks/introduction-to-subnetting/)  
[What is a default gateway? - CBT nuggets](https://www.cbtnuggets.com/blog/technology/networking/what-is-default-gateway)  
[What is a switch vs a router - CISCO](https://www.cisco.com/site/us/en/learn/topics/small-business/network-switch-vs-router.html)  
[OSI model - Imperva](https://www.imperva.com/learn/application-security/osi-model/)

## TCP/IP addressing

Puting in simple terms, these are two protocols that work together in order for the internet work well.  
- **IP** (_internet protocol_) is the responsible to set and deal with internet addresses. Each device connected to the net has an IP address.  
- **TCP** (_transfer control protocol_) is the responsible for taking the information packs (datagrams) and coordinate them through the transfer in order to avoid loss. It manages the send of data in a way that it arives with integrity. The datagrams may go through different paths if any is on high traffic. Since they are organized with headers, they can arrive cluttered an the system deals the reorder.

## Subnet masks

Subnetting enables a single IP network to be divided into smaller, logical networks, allowing for efficient IP address usage, improved performance, and better security control.  We can set a subnet to restrict access to IP ranges and apply policies for each one.

## Default gateways

The default gateway is the node that forwards the packet from the source to other networks when there is no routing information about the destination i.e. host (or router) does not know where the destination is present. It connects your devices or local network to outter internet.

## Routers and switches

- **Switch** - connects together devices like computers, printers and local servers allowing them to share resources building a small network.  
- **Router** - connects switches and manages the data traffic chosing the best path through wich send data and their priority.

## OSI layers

The OSI model consists on a seven layers system that compreend the internet communication ifrastructure. Those layers are:

7 - Application - Human interface, where applications can access the network;  
6 - Presentation - checks if data is in a usable format and encrypts it;  
5 - Session - Maintains connections, controls oirts and sessions;  
4 - Transport - transmits data using transmission protocols;  
3 - Network - determines which physical path the data will take;  
2 - Data Link - defines the format of data on the network;  
1 - Physical - Transmits raw bit stream over the physical medium;  


# Submission detais

must state that 10 exported configuration files (one per level) must be placed at the repository root.
