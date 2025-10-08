# Tutorial 7: Advanced Routing

## 📋 Overview
This tutorial explores advanced routing concepts including EIGRP, BGP, route summarization, policy-based routing, and multi-protocol route redistribution. Students gain expertise in complex routing scenarios.

## 📁 Files
- `cs23i1053 (1).pdf` - Detailed lab instructions and documentation
- `p1.pkt` - Problem 1: EIGRP configuration and optimization
- `p2.pkt` - Problem 2: BGP fundamentals and peering
- `p3.pkt` - Problem 3: Route redistribution and policy routing

## 🎯 Learning Objectives
- Master EIGRP configuration and optimization
- Understand BGP fundamentals and AS concepts
- Implement route redistribution between protocols
- Configure route summarization
- Apply policy-based routing
- Optimize routing protocol performance
- Troubleshoot complex routing scenarios
- Analyze routing protocol behavior

## 🔧 Key Concepts
- **EIGRP**: Enhanced Interior Gateway Routing Protocol
- **BGP**: Border Gateway Protocol
- **Route Redistribution**: Exchanging routes between protocols
- **Route Summarization**: Aggregating routes
- **Administrative Distance**: Route preference
- **Metric Manipulation**: Controlling route selection
- **Policy-Based Routing**: Traffic engineering
- **Route Filtering**: Controlling route advertisement

## 💡 Topics Covered

### Problem 1: EIGRP Configuration and Optimization

#### EIGRP Fundamentals
- EIGRP as a hybrid protocol
- DUAL algorithm
- Autonomous System (AS) numbers
- Neighbor adjacency
- Reliable Transport Protocol (RTP)
- Metric calculation (Bandwidth, Delay, Reliability, Load, MTU)

**Basic Configuration**:
```
router eigrp <AS-number>
network <network-address> <wildcard-mask>
no auto-summary
eigrp router-id <router-id>
```

#### EIGRP Features
- **Unequal Cost Load Balancing**:
  ```
  router eigrp <AS-number>
  variance <multiplier>
  maximum-paths <number>
  ```

- **EIGRP Authentication**:
  ```
  key chain <key-chain-name>
  key <key-id>
  key-string <password>
  
  interface <interface-id>
  ip authentication mode eigrp <AS> md5
  ip authentication key-chain eigrp <AS> <key-chain-name>
  ```

- **Passive Interfaces**:
  ```
  router eigrp <AS-number>
  passive-interface <interface-id>
  passive-interface default
  no passive-interface <interface-id>
  ```

- **Route Summarization**:
  ```
  interface <interface-id>
  ip summary-address eigrp <AS> <network> <subnet-mask>
  ```

#### EIGRP Optimization
- Adjusting K-values for metric calculation
- Bandwidth and delay tuning
- Hello and hold timer modification
- Stub routing for branch offices
- Limiting query range

### Problem 2: BGP Fundamentals and Peering

#### BGP Basics
- Path vector protocol
- Autonomous System numbers (ASN)
- eBGP vs. iBGP
- BGP attributes (AS_PATH, NEXT_HOP, LOCAL_PREF, MED)
- BGP states (Idle, Connect, Active, OpenSent, OpenConfirm, Established)

**eBGP Configuration**:
```
router bgp <local-AS>
neighbor <neighbor-ip> remote-as <remote-AS>
network <network-address> mask <subnet-mask>
```

**iBGP Configuration**:
```
router bgp <AS-number>
neighbor <neighbor-ip> remote-as <same-AS>
neighbor <neighbor-ip> update-source <interface>
neighbor <neighbor-ip> next-hop-self
```

#### BGP Path Selection
BGP selects best path based on:
1. Highest Weight (Cisco proprietary)
2. Highest LOCAL_PREF
3. Locally originated routes
4. Shortest AS_PATH
5. Lowest ORIGIN code
6. Lowest MED
7. eBGP over iBGP
8. Lowest IGP metric to BGP next hop
9. Oldest route
10. Lowest Router ID
11. Lowest neighbor IP

#### BGP Features
- Route filtering with prefix-lists
- AS_PATH prepending
- Community attributes
- Route maps for policy control
- BGP route aggregation

### Problem 3: Route Redistribution and Policy Routing

#### Route Redistribution
Exchanging routes between different routing protocols

**Redistribution Configuration**:
```
router eigrp <AS>
redistribute ospf <process-id> metric <bandwidth> <delay> <reliability> <load> <MTU>

router ospf <process-id>
redistribute eigrp <AS> metric <metric-value> metric-type {1|2} subnets
```

**Redistribution between RIP and OSPF**:
```
router rip
redistribute ospf <process-id> metric <hop-count>

router ospf <process-id>
redistribute rip subnets
```

#### Redistribution Considerations
- Seed metrics
- Administrative distance
- Route filtering to prevent loops
- Route tagging
- Default routing
- Mutual redistribution issues

#### Policy-Based Routing (PBR)
Traffic engineering based on policies

**PBR Configuration**:
```
access-list 100 permit ip <source> <wildcard> any

route-map <map-name> permit 10
match ip address 100
set ip next-hop <next-hop-address>
set ip default next-hop <next-hop-address>
set interface <interface-id>

interface <interface-id>
ip policy route-map <map-name>
```

**PBR Applications**:
- Load balancing across multiple links
- QoS implementation
- Directing traffic based on source
- Bypassing routing table decisions
- Testing and verification

#### Route Summarization
**OSPF Summarization**:
```
router ospf <process-id>
area <area-id> range <network> <subnet-mask>
summary-address <network> <subnet-mask>
```

**EIGRP Summarization**:
```
interface <interface-id>
ip summary-address eigrp <AS> <network> <subnet-mask>
```

**Benefits**:
- Reduced routing table size
- Faster convergence
- Reduced memory usage
- Less bandwidth for routing updates
- Improved stability

## 📝 Instructions
1. Open each `.pkt` file in Cisco Packet Tracer
2. Refer to `cs23i1053 (1).pdf` for detailed requirements
3. Configure advanced routing protocols as specified
4. Implement route redistribution where required
5. Apply route summarization
6. Configure policy-based routing
7. Verify routing table entries
8. Test end-to-end connectivity
9. Analyze protocol behavior
10. Document configurations and observations

## ✅ Expected Outcomes
- Fully functional EIGRP networks with optimization
- Working BGP peering relationships
- Successful route redistribution between protocols
- Implemented route summarization
- Functional policy-based routing
- Optimized routing protocol performance
- Understanding of advanced routing concepts
- Ability to troubleshoot complex routing issues

## 🔍 Troubleshooting Tips

### EIGRP Troubleshooting
- `show ip eigrp neighbors` - View neighbor relationships
- `show ip eigrp topology` - Check EIGRP topology table
- `show ip eigrp interfaces` - Verify EIGRP enabled interfaces
- `show ip protocols` - Check EIGRP configuration
- `debug eigrp packets` - Monitor EIGRP packet exchange
- Check K-values match between neighbors
- Verify AS numbers match
- Check authentication configuration

### BGP Troubleshooting
- `show ip bgp summary` - BGP neighbor summary
- `show ip bgp` - BGP routing table
- `show ip bgp neighbors` - Detailed neighbor information
- `debug ip bgp` - Monitor BGP events
- Verify AS numbers
- Check network statements
- Verify TCP connectivity (port 179)
- Check BGP state machine
- Validate route advertisement

### Redistribution Troubleshooting
- `show ip route` - Verify routes in routing table
- `show ip protocols` - Check redistribution configuration
- Look for routing loops
- Verify seed metrics
- Check route filtering
- Verify administrative distance
- Use route tags to track redistributed routes
- Test connectivity after redistribution

### PBR Troubleshooting
- `show route-map` - View route-map configuration
- `show ip policy` - Check PBR application on interfaces
- `debug ip policy` - Monitor PBR decisions
- Verify ACL matches
- Check next-hop reachability
- Test with ping using extended parameters

## 🌟 Best Practices

### EIGRP
- Use meaningful router IDs
- Implement authentication
- Use passive interfaces where appropriate
- Summarize routes at network boundaries
- Tune metrics carefully
- Document K-value changes
- Use stub routing for branch sites

### BGP
- Plan AS numbers carefully
- Use route filtering extensively
- Implement prefix aggregation
- Use communities for policy control
- Monitor BGP table size
- Implement route dampening
- Peer with loopback interfaces for iBGP
- Use route reflectors or confederations for scaling

### Redistribution
- Redistribute only necessary routes
- Use route filtering
- Set appropriate seed metrics
- Tag redistributed routes
- Prevent routing loops
- Document redistribution points
- Test thoroughly before deployment

### General
- Maintain consistent routing protocol per network area
- Use route summarization
- Document all routing policies
- Regular routing table analysis
- Monitor routing protocol stability
- Keep routing configurations simple
- Plan IP addressing for summarization

## 📊 Protocol Comparison

| Feature | EIGRP | OSPF | BGP |
|---------|-------|------|-----|
| Type | Hybrid | Link-State | Path Vector |
| Metric | Composite | Cost | Path Attributes |
| Convergence | Very Fast | Fast | Slow |
| Scalability | Large | Very Large | Internet Scale |
| Load Balancing | Equal & Unequal | Equal Only | Limited |
| Vendor | Cisco | Open Standard | Open Standard |
| CPU/Memory | Medium | High | Very High |

## 📊 Administrative Distance

| Route Source | AD Value |
|--------------|----------|
| Connected | 0 |
| Static | 1 |
| eBGP | 20 |
| EIGRP (Internal) | 90 |
| OSPF | 110 |
| RIP | 120 |
| EIGRP (External) | 170 |
| iBGP | 200 |

---
**Course**: Computer Networks Lab  
**Tutorial**: 7  
**Student**: CS23I1053 (Gyan Chandra)
