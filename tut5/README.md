# Tutorial 5: Network Services and Protocols

## 📋 Overview
This tutorial explores essential network services that enable modern network functionality. Students configure DHCP, DNS, web servers, FTP, and email services using Cisco Packet Tracer.

## 📁 Files
- `cs23i1053_gyan_cisco_final.pdf` - Comprehensive lab instructions and documentation
- `q1_q2.pkt` - Questions 1-2: DHCP and DNS configuration
- `q3.pkz` - Question 3: Web and FTP server setup
- `q4.pkz` - Question 4: Email services (SMTP/POP3)

## 🎯 Learning Objectives
- Understand and configure DHCP for automatic IP addressing
- Set up DNS for name resolution
- Configure web servers and HTTP service
- Implement FTP server for file transfer
- Set up email services (SMTP and POP3)
- Integrate multiple network services
- Troubleshoot service-related issues

## 🔧 Key Concepts
- **DHCP**: Dynamic Host Configuration Protocol
- **DNS**: Domain Name System
- **HTTP/HTTPS**: Web services
- **FTP**: File Transfer Protocol
- **SMTP**: Simple Mail Transfer Protocol
- **POP3**: Post Office Protocol version 3
- **Client-Server Architecture**: Service deployment model

## 💡 Topics Covered

### Questions 1-2: DHCP and DNS Configuration

#### DHCP Server Setup
- Understanding DHCP operation (DORA process)
- Configuring DHCP server
- Setting IP address pools
- Configuring lease time
- Setting default gateway and DNS server
- DHCP relay agent configuration
- Excluded addresses
- DHCP scope management

**DHCP Configuration Elements**:
```
- Pool Name
- Network Address and Subnet Mask
- Default Gateway
- DNS Server
- Lease Duration
- Excluded Addresses
```

#### DNS Server Configuration
- DNS hierarchy and structure
- Configuring DNS server
- Creating A records (hostname to IP)
- Creating PTR records (reverse lookup)
- DNS forwarding
- DNS caching
- Testing DNS resolution

**DNS Records**:
- A Records: Map hostnames to IPv4 addresses
- AAAA Records: Map hostnames to IPv6 addresses
- CNAME Records: Alias names
- MX Records: Mail exchange servers
- NS Records: Name server records

### Question 3: Web and FTP Server Setup

#### Web Server Configuration
- HTTP service setup
- Hosting web pages
- Configuring index pages
- Testing web connectivity
- Understanding HTTP request/response
- HTTPS considerations

#### FTP Server Configuration
- FTP service deployment
- User authentication
- File permissions
- Active vs. Passive FTP
- Anonymous FTP access
- Testing file transfers

### Question 4: Email Services

#### SMTP Configuration
- Mail server setup
- SMTP operation
- Sending email messages
- Mail relay configuration
- SMTP authentication

#### POP3 Configuration
- POP3 server setup
- Receiving emails
- Email client configuration
- Mailbox management
- POP3 vs. IMAP differences

## 📝 Instructions
1. Open each `.pkt` or `.pkz` file in Cisco Packet Tracer
2. Refer to `cs23i1053_gyan_cisco_final.pdf` for detailed specifications
3. Configure services on designated servers
4. Configure clients to use these services
5. Test each service functionality
6. Verify service operation using appropriate tools
7. Document server configurations

## ✅ Expected Outcomes
- Functioning DHCP server providing automatic IP configuration
- Working DNS service resolving domain names
- Operational web server accessible via browser
- FTP server allowing file uploads and downloads
- Complete email system with send/receive capability
- Integrated network with multiple services
- Understanding of client-server interaction

## 🔍 Troubleshooting Tips

### DHCP Troubleshooting
- Verify DHCP service is enabled
- Check IP pool configuration
- Ensure clients are set to obtain IP automatically
- Verify default gateway and DNS in DHCP scope
- Check for IP address conflicts
- Monitor DHCP bindings
- Test with `ipconfig /release` and `ipconfig /renew`

### DNS Troubleshooting
- Verify DNS service is running
- Check DNS record entries
- Test with `nslookup` command
- Ensure clients have correct DNS server address
- Verify DNS server IP addressing
- Check DNS forwarding configuration

### Web Server Troubleshooting
- Verify HTTP service is enabled
- Check web server IP address
- Test with browser from client PC
- Verify default page exists
- Check firewall/ACL rules
- Test with `ping` before HTTP request

### FTP Troubleshooting
- Verify FTP service is active
- Check user credentials
- Test FTP connectivity
- Verify file permissions
- Check active vs. passive mode settings

### Email Troubleshooting
- Verify SMTP and POP3 services are running
- Check user accounts on mail server
- Test with email client
- Verify mail server domain
- Check email client configuration (incoming/outgoing servers)

## 🌟 Best Practices

### DHCP
- Always exclude static IP addresses from DHCP pool
- Set appropriate lease times
- Configure DHCP reservations for servers
- Monitor DHCP address utilization
- Implement DHCP failover for redundancy

### DNS
- Use descriptive hostnames
- Maintain updated DNS records
- Implement redundant DNS servers
- Use DNS forwarders for external resolution
- Regularly backup DNS zone files

### General Services
- Use strong authentication
- Implement service monitoring
- Keep services updated
- Document all configurations
- Plan for service redundancy
- Implement appropriate security measures

## 📊 Service Port Numbers

| Service | Port | Protocol | Purpose |
|---------|------|----------|---------|
| HTTP | 80 | TCP | Web traffic |
| HTTPS | 443 | TCP | Secure web traffic |
| FTP Data | 20 | TCP | File transfer data |
| FTP Control | 21 | TCP | File transfer control |
| SMTP | 25 | TCP | Email sending |
| POP3 | 110 | TCP | Email receiving |
| DNS | 53 | UDP/TCP | Name resolution |
| DHCP Server | 67 | UDP | DHCP server |
| DHCP Client | 68 | UDP | DHCP client |

## 🔐 Security Considerations
- Implement strong passwords for all services
- Use HTTPS instead of HTTP where possible
- Secure FTP with SFTP or FTPS
- Enable email authentication
- Implement access control for services
- Monitor service logs
- Keep services updated with security patches

---
**Course**: Computer Networks Lab  
**Tutorial**: 5  
**Student**: CS23I1053 (Gyan Chandra)
