# Lab-4-Local-Network-Integrity-ARP-Traffic-Analysis
# Introduction 
This laboratory focuses on the Address Resolution Protocol (ARP) and its role in local network communication. The objective is to analyse how devices map IP addresses to MAC addresses and identify the security implications of this trust-based protocol. We will generate, capture, and inspect ARP traffic to understand how internal network discovery operates and how it can be monitored for anomalies.

## Phase 1: 
Initial network configuration and neighbour discovery. Before analysing ARP traffic, we identify the local interface and current ARP cache to establish a baseline for the network environment.

![image](https://github.com/user-attachments/assets/ca2d4fe4-fb36-4e8c-9c22-fae2abbb8754)


## Phase 2:
Configuring the network analyser (Wireshark) to isolate Layer 2 ARP traffic. By applying the 'arp' display filter, we remove unrelated network noise and focus specifically on address resolution requests and responses.

![image](https://github.com/user-attachments/assets/96541025-d37a-4ff4-a8c2-2249ba5fbfca)

## Phase 3: 
Active Network Probing & ARP Generation
Executing active ARP probes. Using the 'arping' utility, we target the default gateway to force Layer 2 address resolution. This confirms the gateway's reachability and populates the local ARP table with verified MAC addresses.

![image](https://github.com/user-attachments/assets/6971171f-b73e-4b6d-bc55-c211cc40b331)

## Phase 4: 
Captured Traffic Inspection (Wireshark Detail)
Analysing a captured ARP Request in Wireshark. The packet detail view reveals the 'Who has' broadcast mechanism. Notice the Target MAC address is zeroed out (00:00:00:00:00:00), as the sender is currently soliciting this information from the network.

![image](https://github.com/user-attachments/assets/7bdb8dcc-d874-408a-b1e2-0b5f415a2c9f)

## Phase 5: 
The ARP Reply - Protocol Identification
Analysing the ARP Reply. Unlike the request, this packet is directed specifically to our machine. The 'Opcode: reply (2)' signifies that the target has responded with its physical hardware address (MAC), completing the mapping required for data transmission at Layer 2.

![image](https://github.com/user-attachments/assets/c98c5d88-249b-44d6-ac3c-7f4dd071073c)

## Phase 6: 
Verifying the Local ARP Cache
Post-capture verification of the local ARP cache. After the successful ARP handshake, the operating system stores the mapping in its neighbour table (ARP table). This eliminates the need for repeated broadcasts, optimizing network performance by maintaining a local record of hardware addresses.

![image](https://github.com/user-attachments/assets/bea39efc-49fd-4941-815e-1662a495912d)

## Phase 7: 
Clearing the ARP Cache & Monitoring the Reset
Simulating a network reset by flushing the local ARP cache. By clearing the neighbor table, we force the operating system to re-initiate the ARP handshake for any subsequent communication. This procedure is essential for verifying how systems handle missing Layer 2 information.

![image](https://github.com/user-attachments/assets/4cf0b8da-a507-4368-a491-1e650de65d47)

## Phase 8: 
Final validation of the automatic ARP re-discovery process. By attempting an outbound ICMP echo request (ping) with an empty cache, we force the operating system to immediately broadcast a new ARP solicitation. This demonstrates the critical dependency between Layer 3 routing and Layer 2 address resolution in a live network environment.

![image](https://github.com/user-attachments/assets/b46aa6c9-424a-4dce-b789-73fd75040679)

# Conclusion
This laboratory exercise successfully demonstrated the fundamental operation of the Address Resolution Protocol (ARP) within a Linux environment. By capturing and analysing live network traffic, the following key concepts were verified:

1. The Broadcast Mechanism: We observed how a machine initiates communication by broadcasting an "ARP Request" to discover the physical address (MAC) associated with a known IP address.

2. The Unicast Response: We identified the "ARP Reply" where the target device (the default gateway) responds directly with its hardware address, enabling Layer 2 communication.
3. The ARP Cache Life Cycle: Through the use of ip neigh and ip neigh flush, I demonstrated how the operating system manages its local neighbor table to optimize performance and how it dynamically re-populates this table when network information is missing.
4. Cross-Layer Dependency: The final phase confirmed that higher-layer protocols (such as ICMP/Ping at Layer 3) are entirely dependent on successful ARP resolution at Layer 2 to reach external networks.
## In summary: 
The lab provided a practical understanding of how hardware and software addresses are mapped, a process that remains a cornerstone of Ethernet and Wi-Fi networking today.

