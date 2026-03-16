# Enterprise Network Infrastructure Simulation

## About
Comprehensive design and implementation of a multi-site enterprise network featuring VLAN segmentation, STP redundancy, and dynamic routing using RIPv2 in Cisco Packet Tracer.

## Project Overview
This project focuses on the design, planning, and implementation of a medium-sized corporate network for a company with three geographical locations: Lisbon, Porto, and Ponta Delgada. Developed as part of the Computer Networks Fundamentals (Fundamentos de Redes de Computadores) course during the 2nd year of the BSc in Computer Engineering at Iscte.

The primary goal was to ensure a secure and efficient infrastructure by applying core networking concepts, including logical segmentation, redundancy, and dynamic routing.

## Technologies Used
* Simulation Tool: Cisco Packet Tracer
* Protocols: RIPv2, STP (Spanning Tree Protocol), IEEE 802.1Q (VLAN Tagging)
* Services: DHCP (Dynamic Host Configuration Protocol), HTTP
* Infrastructure: Wireless LAN (802.11), Router-on-a-Stick (Sub-interfaces)

## Key Features
* Departmental Segmentation: Implementation of multiple VLANs per location (Technical, Commercial, WiFi, and Servers) to improve security and broadcast control.
* Layer 2 Redundancy: Configured a mesh topology in the Lisbon headquarters using STP to prevent loops while providing failover links.
* Routing Architecture:
    * Static Routing: Initial implementation focused on the shortest path and prefix aggregation.
    * Dynamic Routing: Migration to RIPv2 to ensure network resilience and automatic convergence in case of link failures.
* Network Services:
    * Centralized DHCP: Configuration of DHCP Relay Agents on routers to distribute dynamic IP addresses across different subnets.
    * Web Services: Activation of a functional HTTP server accessible from all network departments.
* Wireless Infrastructure: Deployment of Access Points (APs) supporting up to 300 simultaneous devices in specific delegations.

## Network Topology
* Lisbon (HQ): Features technical and commercial departments, a server farm, and a high-capacity WiFi network.
* Porto: Regional office with departmental segmentation and local WiFi.
* Ponta Delgada: Remote office optimized for a smaller number of workstations.

## How to Run
1. Ensure you have Cisco Packet Tracer installed.
2. Clone this repository.
3. Open the .pkt files:
    * static_routing_solution.pkt: Network configured with manual routing tables.
    * dynamic_routing_solution.pkt: Network configured with RIPv2 for automatic route updates.
