# VLAN and ROAS Lab

## Objective
Configure VLAN segmentation, 802.1Q trunking, and ROAS routing using Cisco networking equipment.

## Equipment
- Cisco Catalyst 2960 switch
- Cisco 2911 series router
- End Devices

## Network Topology
<img width="800" height="450" alt="VLAN Topology" src="https://github.com/user-attachments/assets/cb75c134-ad4b-40aa-8460-9961a17e9e68" />

## Configuration

### VLAN 10 - SALES
- Network: `192.168.10.0/24`
- Default Gateway: `192.168.10.1`
- Subnet Mask: `255.255.255.0`

### VLAN 20 - HR
- Network: `192.168.20.0/24`
- Default Gateway: `192.168.20.1`
- Subnet Mask: `255.255.255.0`

### PC Addressing

| Device | VLAN | IP Address | Subnet Mask | Default Gateway |
|---|---|---|---|---|
| PC1 | SALES (10) | 192.168.10.10 | 255.255.255.0 | 192.168.10.1 |
| PC2 | SALES (10) | 192.168.10.11 | 255.255.255.0 | 192.168.10.1 |
| PC3 | HR (20) | 192.168.20.10 | 255.255.255.0 | 192.168.20.1 |
| PC4 | HR (20) | 192.168.20.11 | 255.255.255.0 | 192.168.20.1 |

### Router Interface Addressing

| Interface | IP Address | Subnet Mask | VLAN |
|---|---|---|---|
| G0/0/0.10 | 192.168.10.1 | 255.255.255.0 | 10 |
| G0/0/0.20 | 192.168.20.1 | 255.255.255.0 | 20 |

**Note:** The physical router interface G0/0/0 does not require an IP address. The IP addresses are assigned to the respective subinterfaces.
## Verification
Include command output and screenshots demonstrating:
- `show vlan brief`
- `show interfaces trunk`
- `show ip interface brief`
- Successful connectivity tests

## Troubleshooting
Document intentional misconfigurations, diagnostic commands, root causes, and resolutions.

## Results
Successfully implemented network segmentation and inter-VLAN communication through router-on-a-stick configuration.

## Skills Demonstrated
- VLAN configuration
- Access ports
- 802.1Q trunking
- Router subinterfaces
- Inter-VLAN routing
- Network troubleshooting
