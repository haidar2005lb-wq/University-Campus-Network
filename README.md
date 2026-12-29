# University Campus Network — Cisco Packet Tracer

## Project Overview

This project presents the design and simulation of a university campus network using Cisco Packet Tracer. It models the network infrastructure of Al Maaref University, connecting multiple administrative and academic departments to a remote server network through a simulated Internet Service Provider (ISP).

The project was developed as part of my university studies to gain practical experience in computer networking, network infrastructure design, and network services.

## Project Objectives

- Design a structured university campus network.
- Connect multiple administrative and academic departments.
- Separate devices into distinct logical networks.
- Establish WAN connectivity through a simulated ISP.
- Integrate essential network services.
- Apply theoretical networking concepts in a simulated environment.

## Network Topology

![Network Topology](topology.png)

The network architecture consists of three main sections:

### University Campus Network

The campus network connects several departments and administrative offices, including:

- Dean's Office
- Secretary Offices
- Information Technology (IT)
- Human Resources (HR)
- Faculty of Engineering (FOE)
- CSC Department
- Administration

The campus also includes a dedicated DHCP server and a network printer.

### Internet Service Provider (ISP)

An intermediate Cisco router represents Ogero, providing simulated WAN connectivity between the university campus and the remote network.

### Remote Server Network

The remote network represents an external infrastructure located in Finland and contains:

- DNS Server
- Web Server 1
- Web Server 2
- Email Server
- Client workstation

## Network Services

| Service | Purpose |
|---|---|
| DHCP | Automatic IP address assignment |
| DNS | Domain name resolution |
| HTTP | Web hosting and access |
| Email | Electronic mail communication |
| Network Printing | Shared printing resources |
| Routing | Communication between different networks |
| Network Segmentation | Separation of departmental devices |

## Network Equipment

| Device | Model | Quantity |
|---|---|---:|
| Routers | Cisco 1841 | 3 |
| Switches | Cisco 2960-24TT | 4 |
| Servers | Server-PT | 5 |
| Computers | PC-PT | 9 |
| Printer | Printer-PT | 1 |

## Network Architecture

The campus infrastructure is divided into two logical networks. Multiple access switches connect departmental devices to the university's network infrastructure.

The university router connects to the simulated Ogero ISP router, which provides a WAN connection to the remote network in Finland.

This architecture represents communication between a local institutional network and geographically distributed network services.

## Technical Skills Demonstrated

- Network topology design
- Cisco networking devices
- LAN and WAN architecture
- Network segmentation
- IP addressing
- Router and switch configuration
- Network service integration
- Client-server architecture
- Network simulation

## Software Used

- Cisco Packet Tracer

## How to Run the Project

1. Download and install Cisco Packet Tracer.
2. Download the `.pkt` project file from this repository.
3. Open the file using Cisco Packet Tracer.
4. Explore the network topology and device configurations.
5. Use the simulation mode and network diagnostic tools to examine communication between devices.

## Future Improvements

- Implement additional network security mechanisms.
- Introduce redundant network paths.
- Expand the network to support additional departments.
- Implement network monitoring and performance analysis.

## Author

**Haidar Al Atat**

Al Maaref University

Academic Computer Networking Project
