# Tutorial 6: Network Security

## 📋 Overview
This tutorial focuses on network security implementation using Access Control Lists (ACLs), Network Address Translation (NAT), Port Address Translation (PAT), and port security. Students learn to protect networks and control traffic flow.

## 📁 Files
- `cs23i1053_gyan.pdf` - Detailed lab instructions and documentation
- `p1.pkt` - Problem 1: Standard ACLs
- `p2.pkt` - Problem 2: Extended ACLs
- `p3.pkt` - Problem 3: NAT and PAT configuration
- `p4.pkt` - Problem 4: Port security and additional security features

## 🎯 Learning Objectives
- Understand network security fundamentals
- Configure Standard Access Control Lists
- Implement Extended Access Control Lists
- Set up Network Address Translation (NAT)
- Configure Port Address Translation (PAT)
- Implement switch port security
- Apply security best practices
- Troubleshoot ACL and NAT issues

## 🔧 Key Concepts
- **ACLs**: Access Control Lists for packet filtering
- **Standard ACL**: Filters based on source IP address
- **Extended ACL**: Filters based on multiple criteria
- **NAT**: Network Address Translation
- **PAT**: Port Address Translation
- **Port Security**: Restricts device access to switch ports
- **Security Policies**: Rule-based traffic control

## 💡 Topics Covered

### Problem 1: Standard Access Control Lists

#### Standard ACL Basics
- ACL number range: 1-99
- Filters based on source IP address only
- Wildcard mask usage
- Permit and deny statements
- Implicit deny all
- ACL placement (close to destination)

**Configuration Example**:
```
access-list 1 permit 192.168.1.0 0.0.0.255
access-list 1 deny any

interface <interface-id>
ip access-group 1 in/out
```

**Use Cases**:
- Restricting access to specific networks
- Allowing only certain source addresses
- Blocking unwanted traffic sources
- Controlling administrative access (VTY lines)

### Problem 2: Extended Access Control Lists

#### Extended ACL Features
- ACL number range: 100-199
- Filters based on multiple criteria:
  - Source IP address
  - Destination IP address
  - Protocol (TCP, UDP, ICMP, etc.)
  - Port numbers
  - TCP flags

**Configuration Example**:
```
access-list 100 permit tcp 192.168.1.0 0.0.0.255 any eq 80
access-list 100 permit tcp 192.168.1.0 0.0.0.255 any eq 443
access-list 100 permit icmp any any echo-reply
access-list 100 deny ip any any

interface <interface-id>
ip access-group 100 in/out
```

**Advanced Filtering**:
- HTTP/HTTPS traffic control
- FTP access restrictions
- Email service filtering
- ICMP control (ping blocking)
- Telnet/SSH access management
- Specific port blocking

### Problem 3: NAT and PAT Configuration

#### Network Address Translation (NAT)
- **Static NAT**: One-to-one mapping
- **Dynamic NAT**: Pool-based mapping
- **PAT (NAT Overload)**: Many-to-one with port numbers

**Static NAT Configuration**:
```
ip nat inside source static <local-ip> <global-ip>

interface <inside-interface>
ip nat inside

interface <outside-interface>
ip nat outside
```

**Dynamic NAT with PAT**:
```
ip nat pool <pool-name> <start-ip> <end-ip> netmask <netmask>
access-list 1 permit <network> <wildcard>
ip nat inside source list 1 pool <pool-name> overload

interface <inside-interface>
ip nat inside

interface <outside-interface>
ip nat outside
```

**NAT Benefits**:
- IP address conservation
- Private addressing (RFC 1918)
- Security through address hiding
- Network design flexibility

### Problem 4: Port Security and Advanced Features

#### Port Security
- Restricts MAC addresses on switch ports
- Prevents unauthorized device access
- MAC address limiting
- Violation modes (protect, restrict, shutdown)
- Sticky MAC learning

**Configuration**:
```
interface <interface-id>
switchport mode access
switchport port-security
switchport port-security maximum <number>
switchport port-security mac-address <mac-address>
switchport port-security mac-address sticky
switchport port-security violation {protect|restrict|shutdown}
```

**Additional Security Features**:
- DHCP snooping
- Dynamic ARP Inspection (DAI)
- IP Source Guard
- Storm control
- Port shutdown automation

## 📝 Instructions
1. Open each `.pkt` file in Cisco Packet Tracer
2. Refer to `cs23i1053_gyan.pdf` for detailed requirements
3. Configure ACLs according to security policies
4. Implement NAT/PAT for Internet connectivity
5. Set up port security on access switches
6. Test configurations thoroughly
7. Verify security policies are enforced
8. Document all ACL and security configurations

## ✅ Expected Outcomes
- Functioning Standard ACLs blocking unwanted traffic
- Extended ACLs providing granular traffic control
- Working NAT/PAT translating private to public addresses
- Port security preventing unauthorized device access
- Secure network with controlled access
- Understanding of packet filtering concepts
- Ability to implement layered security

## 🔍 Troubleshooting Tips

### ACL Troubleshooting
- Use `show access-lists` to view ACL configurations
- Check ACL application: `show ip interface <interface>`
- Remember: ACLs process top-down
- Verify wildcard masks (inverse of subnet mask)
- Test with ping and telnet
- Use `show ip access-lists` for hit counts
- Check for implicit deny at end
- Verify correct interface direction (in/out)

### NAT Troubleshooting
- Use `show ip nat translations` to view active translations
- Check NAT statistics: `show ip nat statistics`
- Verify inside/outside interface designation
- Test connectivity from inside to outside
- Clear NAT translations: `clear ip nat translation *`
- Verify ACL allowing NAT traffic
- Check NAT pool configuration
- Monitor PAT port assignments

### Port Security Troubleshooting
- Use `show port-security interface <interface>`
- Check violation status
- View learned MAC addresses
- Re-enable shutdown ports: `shutdown` then `no shutdown`
- Verify maximum MAC count
- Check sticky MAC addresses
- Monitor port-security violations

## 🌟 Best Practices

### ACL Design
- Place Standard ACLs close to destination
- Place Extended ACLs close to source
- Use named ACLs for better documentation
- Add remarks to ACLs for clarity
- Permit specific traffic, deny rest
- Most specific rules first
- Test ACLs before applying to production
- Maintain ACL documentation

### NAT/PAT
- Plan IP address pools carefully
- Use PAT for most scenarios (address conservation)
- Static NAT for servers requiring inbound access
- Monitor NAT translation table
- Clear stale NAT entries periodically
- Document NAT mappings

### Port Security
- Enable on access ports only
- Use violation mode 'shutdown' for critical ports
- Implement sticky MAC learning
- Regularly audit port security configurations
- Combine with DHCP snooping
- Monitor for violations

### General Security
- Implement defense in depth
- Regular security audits
- Keep configurations backed up
- Use strong passwords
- Disable unused services
- Monitor security logs
- Update security policies regularly

## 📊 ACL Number Ranges

| ACL Type | Number Range | Named ACL |
|----------|-------------|-----------|
| Standard IP | 1-99 | Yes |
| Extended IP | 100-199 | Yes |
| Standard (Expanded) | 1300-1999 | Yes |
| Extended (Expanded) | 2000-2699 | Yes |

## 📊 Wildcard Mask Examples

| Subnet Mask | Wildcard Mask | Match |
|-------------|---------------|-------|
| 255.255.255.255 | 0.0.0.0 | Single host |
| 255.255.255.0 | 0.0.0.255 | /24 network |
| 255.255.0.0 | 0.0.255.255 | /16 network |
| 0.0.0.0 | 255.255.255.255 | Any address |

## 🔐 Security Layers

1. **Physical Security**: Secure wiring closets
2. **Port Security**: Control MAC access
3. **VLAN Security**: Segment networks
4. **ACLs**: Filter traffic
5. **NAT**: Hide internal addressing
6. **Firewall**: Deep packet inspection
7. **Authentication**: Verify user identity
8. **Encryption**: Protect data in transit

---
**Course**: Computer Networks Lab  
**Tutorial**: 6  
**Student**: CS23I1053 (Gyan Chandra)
