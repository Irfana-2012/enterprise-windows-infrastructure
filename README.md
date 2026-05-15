Enterprise Windows Infrastructure & Network Administration
Enterprise Windows Infrastructure & Network Administration Lab
Overview

This project demonstrates a complete enterprise-style on-premises infrastructure environment built using:

pfSense Firewall
Windows Server 2022
Active Directory Domain Services (AD DS)
DNS
DHCP
Group Policy Management
File & Folder Sharing
Windows 10 Client Management
User & Group Administration
Network Segmentation
LAN/WAN Configuration
Oracle VirtualBox

The lab simulates a real enterprise IT environment commonly used by:

System Administrators
IT Infrastructure Engineers
Network Administrators
Windows Administrators
Cloud Support Engineers
NOC Engineers
Technical Support Teams
Enterprise Architecture Diagram

This project demonstrates a complete enterprise-style on-premises infrastructure environment built using:

•	pfSense Firewall

•	Windows Server 2022

•	Active Directory Domain Services (AD DS)

•	DNS

•	DHCP

•	Group Policy Management

•	File \& Folder Sharing

•	Windows 10 Client Management

•	User \& Group Administration

•	Network Segmentation

•	LAN/WAN Configuration

•	Oracle VirtualBox

•	Technical Support Teams

\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_

Enterprise IT Infrastructure Architecture Diagram


<img width="1536" height="1024" alt="IT infrastructure-Architecture" src="https://github.com/user-attachments/assets/47bfd8a3-f9e7-4f00-92fd-227c1361403f" />


Technologies Used


pfSense -	Firewall, routing, WAN/LAN management

Windows Server 2022	- Domain controller \& infrastructure services

Active Directory -	Centralized identity \& access management

DNS Server -	Name resolution

DHCP Server -	Automatic IP assignment

Group Policy -	Centralized policy management

Windows 10 - Client	Client workstation

File Server - Shared folders \& permissions

Oracle VirtualBox -	Virtualization Platform

\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_

Infrastructure Components

Virtual Machines Used

<img width="1366" height="768" alt="virtualization" src="https://github.com/user-attachments/assets/f125a070-8fed-410c-a32c-0e3733f97ddf" />


pfSense Firewall

•	WAN Interface Configuration

•	LAN Interface Configuration

•	NAT configuration

•	Internal Routing

•	Network segmentation

•	Firewall Rule Management

Windows Server 2022

Installed Roles:

•	Active Directory Domain Services

•	DNS Server

•	DHCP Server

•	File Services

•	Group Policy Management

Windows 10 Client

•	Enterprise client management

•	Joined to Active Directory domain

•	User authentication 

•	Group policy validation

•	Shared folder access 



\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_

Network Architecture

WAN Network

Provides internet connectivity through pfSense firewall.

LAN Network

Internal enterprise network containing:

•	Domain Controller

•	Enterprise clients

•	Shared resources

•	DNS/DHCP services

•	Firewall rules

<img width="720" height="400" alt="pfsense-LAN-WAN-config" src="https://github.com/user-attachments/assets/4431bc22-7e60-42fa-9f95-8bd872646605" />

<img width="1024" height="768" alt="firewall-rules-LAN" src="https://github.com/user-attachments/assets/a40a6072-f04e-4b9c-a1a1-01e78b2c9389" />

Client-workstation-network

<img width="1024" height="768" alt="client-workstation-network" src="https://github.com/user-attachments/assets/1b3bf4b8-344b-4b6b-9a6c-5bd7db69c977" />




\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_

Active Directory Configuration

Domain Services

Configured:

•	Domain Controller

•	Organizational Units (OU)

•	User Accounts

•	Security Groups

•	Administrative Groups

User Management

Created:

•	Domain users

•	Department groups

•	Administrative accounts

•	Security policies

<img width="1024" height="768" alt="Server-manager" src="https://github.com/user-attachments/assets/714618b5-00b1-4226-b0ee-dc0589d54149" />


<img width="1024" height="768" alt="AD-DS" src="https://github.com/user-attachments/assets/72a4d418-45bc-47e5-990b-116cf14bf948" />
Client workstation
<img width="1024" height="768" alt="Domain-joined" src="https://github.com/user-attachments/assets/b1fdce1c-e68e-43bf-b9a7-b54656080c58" />


\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_

DNS Configuration

Configured:

•	Forward Lookup Zones

•	Domain name resolution

•	Internal DNS records

•	Client name resolution

<img width="1024" height="768" alt="DNS-manager" src="https://github.com/user-attachments/assets/aa298546-7060-44d7-aca8-d354e364eb71" />


\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_

DHCP Configuration

Configured:

•	DHCP Scope

•	IP Address Pool

•	Default Gateway

•	DNS Assignment

•	Lease Configuration
<img width="1024" height="768" alt="DHCP-content" src="https://github.com/user-attachments/assets/6669f95e-75cf-45e0-9a04-8b80bd4d8494" />


\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_

Group Policy Management

Implemented policies for:

•	Password complexity

•	Desktop restrictions

•	User access control

•	System security settings

•	Administrative policies

•	Network policies
<img width="1024" height="768" alt="Group-policy-HR" src="https://github.com/user-attachments/assets/fa0dd7b5-14c3-465e-a683-c074e778193e" />




Group-policy applied on client HR workstation
<img width="1024" height="768" alt="control-panel-group-policy" src="https://github.com/user-attachments/assets/9850c47f-e626-495d-8cb7-936d9d8fcb27" />


<img width="1024" height="768" alt="group-policy-permission-denied" src="https://github.com/user-attachments/assets/62d7649d-eb94-4051-aa12-eaf21e061f18" />


\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_

File Server \& Shared Folders

Configured:

•	Shared folders

•	NTFS permissions

•	Group-based access control

•	Department-level access permissions

<img width="1024" height="768" alt="shared-folder" src="https://github.com/user-attachments/assets/4464bab9-3d0a-4d16-827d-c8a97a6b22ad" />


<img width="1024" height="768" alt="NTFS-permission" src="https://github.com/user-attachments/assets/01f43611-8d97-4704-8304-6da68d0d5615" />


\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_

Features Implemented

Network Security

•	Firewall rules

•	WAN/LAN segmentation

•	Controlled access

•	Network isolation

Identity \& Access Management

•	Centralized authentication

•	User/group management

•	Policy enforcement

•	Access control

Infrastructure Services

•	DHCP automation

•	DNS resolution

•	Active Directory authentication

•	Centralized administration

Endpoint Management

•	Windows 10 domain join

•	Policy deployment

•	User login validation

•	Shared resource access

\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_

Enterprise Workflow



Internet Access

&#x20;      ↓

pfSense Firewall

&#x20;      ↓

LAN Network

&#x20;      ↓

Windows Server 2022

&#x20;      ↓

Active Directory Authentication

&#x20;      ↓

DNS \& DHCP Services

&#x20;      ↓

Windows 10 Client Access

&#x20;      ↓

Group Policies Applied

&#x20;      ↓

Shared Folder \& Resource Access

\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_

Skills Demonstrated

Windows Administration

•	Windows Server 2022 Administration

•	Active Directory Management

•	Group Policy Administration

•	User \& Group Management

•	File Server Management

Networking

•	pfSense Firewall Configuration

•	WAN/LAN Networking

•	DHCP Configuration

•	DNS Management

•	Routing \& Firewall Rules

System Administration

•	Virtualization using Oracle VirtualBox

•	Infrastructure troubleshooting

•	Endpoint management

•	Access control implementation

Enterprise IT Operations

•	Identity management

•	Policy enforcement

•	Infrastructure services deployment

•	Enterprise workstation management

\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_

Challenges Solved

•	pfSense WAN/LAN configuration

•	Active Directory deployment

•	DNS resolution troubleshooting

•	DHCP client assignment issues

•	Group policy application problems

•	Domain join troubleshooting

•	Shared folder permission conflicts

•	Windows client authentication issues

\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_

Screenshots To Add

pfSense

•	WAN/LAN Interface Configuration

•	Firewall Rules

•	Dashboard

Windows Server 2022

•	Active Directory Users \& Computers

•	DNS Manager

•	DHCP Manager

•	Group Policy Management

•	Shared Folder Permissions

Windows 10 Client

•	Domain Join

•	Group Policy Applied

•	Shared Folder Access

•	User Login

\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_



Future Improvements

•	VPN configuration using pfSense

•	Multi-domain architecture

•	Backup domain controller

•	SIEM integration

•	Windows Server monitoring

•	WSUS deployment

•	AWS Active Directory integration

•	VLAN segmentation

\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_

Project Status

Fully Functional Enterprise Infrastructure Lab

Implemented:

•	pfSense firewall setup

•	WAN/LAN networking

•	Active Directory deployment

•	DNS/DHCP services

•	Windows domain environment

•	Group Policy management

•	File sharing infrastructure

•	User \& group administration

•	Windows 10 enterprise client management

\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_



