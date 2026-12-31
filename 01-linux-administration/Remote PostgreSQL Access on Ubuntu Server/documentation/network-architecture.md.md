# Network Architecture and Discovery

## 1. Project Overview

The purpose of this project is to configure and secure remote
PostgreSQL access from a Windows client to an Ubuntu virtual machine.

## 2. Infrastructure

### Database Server

- Hostname: igotthatbingo
- Operating System: Ubuntu 26.04.1 LTS
- Virtualization: Oracle VirtualBox
- Architecture: x86-64
- Network Interface: enp0s3
- IPv4 Address: 192.168.0.171
- Subnet: 192.168.0.0/24
- Default Gateway: 192.168.0.1

### Client

- Operating System: Windows 11
- Network Adapter: Realtek Gaming 2.5GbE
- IPv4 Network: 192.168.0.0/24
- Default Gateway: 192.168.0.1
- Role: Remote database client

The Windows computer also has a VirtualBox Host-Only
network adapter. This adapter is not used for this project.

## 3. Network Connectivity Test

A connectivity test was performed from Windows PowerShell:

    ping 192.168.0.171

Results:

- Packets sent: 4
- Packets received: 4
- Packet loss: 0%
- Average response time: 0 ms (rounded)

The test confirmed basic IP connectivity between the
Windows client and the Ubuntu server.

## 4. Planned Database Communication

- Database: PostgreSQL
- Protocol: TCP
- Default port: 5432
- Client: Windows 11
- Server: Ubuntu virtual machine

## 5. Important Distinction

Successful ping responses confirm basic network connectivity.
They do not prove that PostgreSQL is listening or that remote
database connections are permitted.

PostgreSQL configuration, authentication and firewall rules
will be configured and tested in later project phases.
