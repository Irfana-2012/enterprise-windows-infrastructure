Enterprise Windows Infrastructure \& Network Administration Lab

Overview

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



"C:\\Users\\irfan\\Desktop\\windows ss\\IT infrastructure-Architecture.png"

Technologies Used

Technology	Purpose

pfSense	Firewall, routing, WAN/LAN management

Windows Server 2022	Domain controller \& infrastructure services

Active Directory	Centralized identity \& access management

DNS Server	Name resolution

DHCP Server	Automatic IP assignment

Group Policy	Centralized policy management

Windows 10 Client	Client workstation

File Server	Shared folders \& permissions

Oracle VirtualBox	Virtualization Platform

\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_

Infrastructure Components

Virtual Machines Used

"C:\\Users\\irfan\\Desktop\\windows ss\\virtualization.png"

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

"C:\\Users\\irfan\\Desktop\\windows ss\\pfsense-LAN-WAN-config.png"

"C:\\Users\\irfan\\Desktop\\windows ss\\firewall-rules-LAN.png"

Client-workstation

"C:\\Users\\irfan\\Desktop\\windows ss\\client-workstation-network.png"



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

"C:\\Users\\irfan\\Desktop\\windows ss\\Server-manager.png"

"C:\\Users\\irfan\\Desktop\\windows ss\\AD-DS.png"

"C:\\Users\\irfan\\Desktop\\windows ss\\Domain-joined.png"

\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_

DNS Configuration

Configured:

•	Forward Lookup Zones

•	Domain name resolution

•	Internal DNS records

•	Client name resolution

"C:\\Users\\irfan\\Desktop\\windows ss\\DNS-manager.png"

\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_

DHCP Configuration

Configured:

•	DHCP Scope

•	IP Address Pool

•	Default Gateway

•	DNS Assignment

•	Lease Configuration

"C:\\Users\\irfan\\Desktop\\windows ss\\DHCP-content.png"

\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_

Group Policy Management

Implemented policies for:

•	Password complexity

•	Desktop restrictions

•	User access control

•	System security settings

•	Administrative policies

•	Network policies

"C:\\Users\\irfan\\Desktop\\windows ss\\Group-policy-HR.png"



Group-policy applied on client HR workstation

"C:\\Users\\irfan\\Desktop\\windows ss\\control-panel-group-policy.png"

"C:\\Users\\irfan\\Desktop\\windows ss\\group-policy-permission-denied.png"

\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_

File Server \& Shared Folders

Configured:

•	Shared folders

•	NTFS permissions

•	Group-based access control

•	Department-level access permissions

"C:\\Users\\irfan\\Desktop\\windows ss\\shared-folder.png"

"C:\\Users\\irfan\\Desktop\\windows ss\\NTFS-permission.png"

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



