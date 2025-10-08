# Tutorial 3: Routing Protocols

## 📋 Overview
This tutorial focuses on routing protocols and inter-network communication. Students learn to configure static routing, dynamic routing protocols, and implement inter-VLAN routing.

## 📁 Files
- `cs23i1053_gyan.pdf` - Detailed lab instructions and documentation
- `p1.pkz` - Problem 1: Static routing configuration
- `p2.pkz` - Problem 2: Dynamic routing (RIP)
- `p3_p4_p5_p6.pkz` - Problems 3-6: OSPF, EIGRP, and route redistribution

## 🎯 Learning Objectives
- Understand routing fundamentals and routing tables
- Configure static routes on routers
- Implement dynamic routing protocols (RIP, OSPF)
- Learn inter-VLAN routing techniques
- Understand route redistribution concepts
- Analyze routing protocol metrics and behaviors

## 🔧 Key Concepts
- **Static Routing**: Manual route configuration
- **Dynamic Routing**: Automatic route discovery
- **RIP**: Distance vector protocol
- **OSPF**: Link-state routing protocol
- **EIGRP**: Hybrid routing protocol (Cisco proprietary)
- **Route Redistribution**: Connecting different routing domains
- **Inter-VLAN Routing**: Router-on-a-stick and L3 switching

## 💡 Topics Covered

### Problem 1: Static Routing Configuration
- Manual route configuration
- Default routing
- Routing table analysis
- Determining next-hop addresses
- Static route advantages and limitations

### Problem 2: Dynamic Routing with RIP
- RIP version 1 and version 2
- Automatic route advertisement
- Hop count metric
- Route convergence
- RIP configuration commands

### Problems 3-6: Advanced Routing
- **OSPF Configuration**: 
  - Area design
  - Router ID configuration
  - LSA propagation
  - Designated Router (DR) election
  
- **EIGRP Implementation**:
  - Autonomous system configuration
  - Metric calculation
  - DUAL algorithm
  - Feasible successor routes

- **Route Redistribution**:
  - Connecting RIP and OSPF domains
  - Metric conversion
  - Route filtering
  - Preventing routing loops

- **Inter-VLAN Routing**:
  - Router-on-a-stick configuration
  - Subinterface setup
  - VLAN tagging (802.1Q)
  - L3 switch configuration

## 📝 Instructions
1. Open each `.pkz` file in Cisco Packet Tracer
2. Refer to `cs23i1053_gyan.pdf` for detailed requirements
3. Configure routing protocols as specified
4. Verify routing table entries
5. Test end-to-end connectivity
6. Analyze route selection process

## ✅ Expected Outcomes
- Successfully configured static routes
- Working dynamic routing protocols
- Understanding of routing metrics
- Functional inter-VLAN routing
- Route redistribution between protocols
- Ability to troubleshoot routing issues

## 🔍 Troubleshooting Tips
- Use `show ip route` to verify routing table
- Check routing protocol configuration with `show ip protocols`
- Verify network statements in routing protocol configuration
- Test connectivity with ping and traceroute
- Monitor routing updates with debug commands
- Check OSPF neighbor relationships
- Verify VLAN trunk configuration for inter-VLAN routing

## 🌟 Best Practices
- Use static routing for small, stable networks
- Choose appropriate routing protocol for network size
- Implement route summarization to reduce routing table size
- Use passive interfaces where appropriate
- Document network addressing scheme
- Plan OSPF areas carefully
- Configure authentication for routing protocols

## 📊 Routing Protocol Comparison

| Protocol | Type | Metric | Convergence | Scalability |
|----------|------|--------|-------------|-------------|
| Static | Manual | Admin distance | Immediate | Small |
| RIP | Distance Vector | Hop Count | Slow | Small to Medium |
| OSPF | Link State | Cost (Bandwidth) | Fast | Large |
| EIGRP | Hybrid | Composite | Very Fast | Large |

---
**Course**: Computer Networks Lab  
**Tutorial**: 3  
**Student**: CS23I1053 (Gyan Chandra)
