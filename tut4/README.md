# Tutorial 4: Advanced Switching and VLANs

## 📋 Overview
This tutorial covers advanced Layer 2 switching concepts, focusing on VLAN configuration, trunking, VTP, and Spanning Tree Protocol. Students learn to segment networks logically and manage switch infrastructures.

## 📁 Files
- `cs23i1053 (1).pdf` - Detailed lab instructions and documentation
- `p1_p2_p3.pkt` - Combined problems: VLAN, Trunking, VTP, and STP
- `p1_p2_p3.pkz` - Archive version of the lab files

## 🎯 Learning Objectives
- Understand VLAN concepts and benefits
- Configure VLANs on Cisco switches
- Implement trunk links between switches
- Configure VLAN Trunking Protocol (VTP)
- Understand and configure Spanning Tree Protocol (STP)
- Troubleshoot VLAN-related issues
- Implement best practices for VLAN design

## 🔧 Key Concepts
- **VLANs**: Virtual Local Area Networks
- **Trunking**: Carrying multiple VLANs over a single link
- **802.1Q**: VLAN tagging standard
- **VTP**: VLAN Trunking Protocol
- **STP**: Spanning Tree Protocol (802.1D)
- **PVST+**: Per-VLAN Spanning Tree Plus
- **Native VLAN**: Untagged VLAN on trunk links

## 💡 Topics Covered

### Problem 1: VLAN Configuration
- Creating VLANs
- Assigning switch ports to VLANs
- VLAN naming and numbering
- Access port configuration
- Verifying VLAN configuration
- Understanding VLAN membership

**Key Commands**:
```
vlan <vlan-id>
name <vlan-name>
interface <interface-id>
switchport mode access
switchport access vlan <vlan-id>
```

### Problem 2: Trunk Configuration and VTP
- Configuring trunk ports
- 802.1Q encapsulation
- Native VLAN configuration
- VTP modes (Server, Client, Transparent)
- VTP domain configuration
- VTP password security
- VTP pruning

**Key Commands**:
```
interface <interface-id>
switchport mode trunk
switchport trunk encapsulation dot1q
switchport trunk native vlan <vlan-id>
switchport trunk allowed vlan <vlan-list>
vtp mode {server|client|transparent}
vtp domain <domain-name>
```

### Problem 3: Spanning Tree Protocol (STP)
- Understanding STP operation
- Root bridge election
- Port states (Blocking, Listening, Learning, Forwarding)
- Port roles (Root, Designated, Alternate, Backup)
- Configuring root bridge priority
- PortFast configuration
- BPDU Guard
- STP convergence

**Key Commands**:
```
spanning-tree mode {pvst|rapid-pvst}
spanning-tree vlan <vlan-id> priority <priority>
spanning-tree vlan <vlan-id> root {primary|secondary}
interface <interface-id>
spanning-tree portfast
spanning-tree bpduguard enable
```

## 📝 Instructions
1. Open the `.pkt` or `.pkz` files in Cisco Packet Tracer
2. Refer to `cs23i1053 (1).pdf` for detailed requirements
3. Configure VLANs as specified in the documentation
4. Set up trunk links between switches
5. Configure VTP appropriately
6. Verify STP topology
7. Test inter-switch communication
8. Document VLAN assignments and trunk configurations

## ✅ Expected Outcomes
- Functional VLAN segmentation across multiple switches
- Working trunk links carrying multiple VLANs
- Proper VTP synchronization
- Loop-free Layer 2 topology with STP
- Optimized STP convergence
- Reduced broadcast domains
- Enhanced network security through VLAN separation

## 🔍 Troubleshooting Tips
- Use `show vlan brief` to verify VLAN configuration
- Check trunk status with `show interfaces trunk`
- Verify VTP status using `show vtp status`
- Monitor STP with `show spanning-tree`
- Check VLAN membership: `show interfaces switchport`
- Verify trunk encapsulation and allowed VLANs
- Check for VTP domain mismatches
- Monitor STP port states and roles
- Verify native VLAN matches on both ends of trunk

## 🌟 Best Practices

### VLAN Design
- Plan VLAN numbering scheme in advance
- Use meaningful VLAN names
- Separate VLANs by function or department
- Limit broadcast domains to manageable sizes
- Reserve VLAN 1 for management (or avoid using it)

### Trunking
- Use VTP transparent mode or disable VTP if not needed
- Configure native VLAN consistently
- Restrict allowed VLANs on trunks
- Use 802.1Q for all trunk links
- Document trunk configurations

### Spanning Tree
- Manually configure root bridge priorities
- Use Root Guard on designated ports
- Enable PortFast on access ports
- Implement BPDU Guard on access ports
- Consider Rapid PVST+ for faster convergence
- Monitor STP topology changes

## 📊 VLAN Benefits

| Benefit | Description |
|---------|-------------|
| Security | Logical network segmentation |
| Performance | Reduced broadcast domains |
| Flexibility | Easy device regrouping without physical changes |
| Cost | Reduced need for routers |
| Management | Simplified network administration |

## 🔐 Security Considerations
- Avoid using VLAN 1 for user traffic
- Implement access control on VLAN access
- Disable unused ports and assign to unused VLAN
- Configure VTP password
- Use VTP transparent mode in most scenarios
- Enable BPDU Guard on access ports

---
**Course**: Computer Networks Lab  
**Tutorial**: 4  
**Student**: CS23I1053 (Gyan Chandra)
