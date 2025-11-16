# Vulnerable OS Collection - Security Guide

## Critical Security Warning

⚠️ **DANGER: INTENTIONALLY VULNERABLE SYSTEMS**

The Vulnerable OS Collection contains REAL, UNFIXED security vulnerabilities designed for educational purposes. Improper deployment can lead to:
- System compromise
- Data breaches
- Network infiltration
- Legal consequences

## Deployment Security Requirements

### MANDATORY Security Controls

#### 1. Network Isolation (CRITICAL)

**Required Configuration:**
```
✓ Host-Only Network Mode (Recommended)
✓ Isolated VLAN (Enterprise)
✗ NAT Mode (High Risk)
✗ Bridged Mode (PROHIBITED)
✗ Direct Internet Access (PROHIBITED)
```

**VirtualBox Host-Only Setup:**
```bash
# Create isolated network
VBoxManage hostonlyif create

# Configure network (no external routing)
VBoxManage hostonlyif ipconfig vboxnet0 \
  --ip 192.168.56.1 \
  --netmask 255.255.255.0

# Verify no internet gateway
ip route show | grep vboxnet0  # Should show no default route
```

#### 2. Firewall Protection (CRITICAL)

**Host Machine Firewall:**
```bash
# Linux (UFW)
sudo ufw deny in on vboxnet0 from any to any
sudo ufw allow in on vboxnet0 from 192.168.56.0/24

# Verify rules
sudo ufw status verbose

# Block outbound from VM network
sudo iptables -A FORWARD -i vboxnet0 -o eth0 -j DROP
sudo iptables -A FORWARD -i eth0 -o vboxnet0 -j DROP
```

**Windows Firewall:**
```powershell
# Block VirtualBox network from internet
New-NetFirewallRule -DisplayName "Block VulnOS Internet" `
  -Direction Outbound -InterfaceAlias "VirtualBox Host-Only*" `
  -Action Block
```

#### 3. Physical Security

**Lab Environment Requirements:**
- Locked room or controlled access area
- Supervised use only
- No unauthorized personnel
- Video surveillance (recommended)
- Access logs maintained

### Risk Assessment Matrix

| Threat | Risk Level | Mitigation |
|--------|------------|------------|
| Internet Exposure | CRITICAL | Host-Only Network |
| Lateral Movement | HIGH | Network Isolation |
| Data Exfiltration | HIGH | Firewall Rules |
| Unauthorized Access | MEDIUM | Physical Security |
| VM Escape | LOW | Updated Hypervisor |

## Ethical and Legal Considerations

### Authorized Use Cases

**PERMITTED:**
- Educational institutions (classroom training)
- Security certification preparation (OSCP, CEH, GWAPT)
- Professional penetration testing training
- Security research (documented, controlled)
- CTF competition preparation
- Corporate security awareness training

**PROHIBITED:**
- Production network deployment
- Public internet exposure
- Unauthorized network testing
- Malicious tool development
- Credential harvesting practice (for malicious use)
- Attack practice on unauthorized systems

### Legal Requirements

**Before Deployment:**
1. Obtain written authorization from network owner
2. Document security controls implemented
3. Establish incident response procedures
4. Verify compliance with local laws
5. Obtain liability insurance (corporate environments)

**During Use:**
1. Maintain audit logs of all access
2. Monitor for unauthorized use
3. Report security incidents
4. Document all testing activities

**After Use:**
1. Securely destroy VMs (if required)
2. Archive logs per retention policy
3. Document lessons learned
4. Update security controls

## Vulnerability Risk Profiles

### Command Injection (CI OS)

**Risk Level:** CRITICAL
**Attack Vector:** User input to OS commands
**Impact:** Full system compromise

**Specific Risks:**
- Remote code execution
- Privilege escalation
- File system access
- Network pivoting

**Mitigation:**
- Never expose to internet
- Monitor system calls
- Use snapshots frequently

### Arbitrary File Upload (AFU OS)

**Risk Level:** CRITICAL
**Attack Vector:** File upload mechanisms
**Impact:** Remote code execution

**Specific Risks:**
- Webshell upload
- Backdoor installation
- Server takeover
- Persistent access

**Mitigation:**
- Disable external network access
- Monitor uploaded files
- Reset VM after each session

### Cross-Site Scripting (XSS OS)

**Risk Level:** HIGH
**Attack Vector:** Reflected/stored JavaScript
**Impact:** Client-side compromise

**Specific Risks:**
- Session hijacking
- Cookie theft
- Phishing attacks
- Keylogging

**Mitigation:**
- Use isolated browser instances
- Clear browser data after each session
- Monitor for unusual network activity

### SQL Injection (SQLi OS)

**Risk Level:** CRITICAL
**Attack Vector:** Database query manipulation
**Impact:** Data breach

**Specific Risks:**
- Database enumeration
- Data exfiltration
- Authentication bypass
- Administrative access

**Mitigation:**
- No sensitive data in VMs
- Monitor database queries
- Regular VM resets

## Credential Security

### Default Credentials

**Username:** SecurityTube
**Password:** 123321

**Security Warnings:**
- These credentials are PUBLIC KNOWLEDGE
- NEVER use in production systems
- Change immediately if VM requires external access
- Use strong passwords if extending deployment

### Credential Management Best Practices

```bash
# Change default password immediately
passwd SecurityTube

# Create separate training accounts
sudo adduser student1
sudo adduser student2

# Set strong passwords
sudo passwd student1  # Use 16+ character password

# Disable root SSH login
sudo nano /etc/ssh/sshd_config
# Set: PermitRootLogin no

# Restart SSH
sudo systemctl restart ssh
```

## Network Security Hardening

### Recommended Network Configuration

```
┌─────────────────────────────────────┐
│  Host Machine                       │
│  ┌───────────────────────────────┐  │
│  │ Firewall: DENY ALL            │  │
│  │ ┌───────────────────────────┐ │  │
│  │ │ Host-Only: 192.168.56.0/24│ │  │
│  │ │ ┌───────────────────────┐ │ │  │
│  │ │ │ Vulnerable VMs        │ │ │  │
│  │ │ │ (Isolated)            │ │ │  │
│  │ │ └───────────────────────┘ │ │  │
│  │ └───────────────────────────┘ │  │
│  └───────────────────────────────┘  │
│                                     │
│  ✗ No Internet                      │
│  ✗ No External Networks             │
│  ✗ No VPN Connections               │
└─────────────────────────────────────┘
```

### Network Monitoring

**Monitor for suspicious activity:**
```bash
# Host machine: Monitor VM network traffic
sudo tcpdump -i vboxnet0 -w vulnos-traffic.pcap

# Analyze for anomalies
tshark -r vulnos-traffic.pcap -Y "ip.dst != 192.168.56.0/24"

# Alert on external connections
sudo iptables -A FORWARD -i vboxnet0 -j LOG --log-prefix "VULNOS-BLOCK: "
```

## Incident Response Procedures

### If VM is Compromised

**Immediate Actions:**
1. **Isolate:** Power off VM immediately
2. **Preserve:** Take snapshot of compromised state (for analysis)
3. **Document:** Record all actions taken
4. **Analyze:** Determine scope of compromise
5. **Restore:** Restore VM from clean snapshot
6. **Report:** Document incident per policy

**Investigation Steps:**
```bash
# 1. Create forensic snapshot
VBoxManage snapshot "Compromised VM" take "forensic-$(date +%Y%m%d)"

# 2. Export VM for analysis
VBoxManage export "Compromised VM" -o compromised-vm-analysis.ova

# 3. Restore to clean state
VBoxManage snapshot "Compromised VM" restore "clean-install"

# 4. Review logs
VBoxManage showvminfo "Compromised VM" --log 0
```

### If Host Machine is Compromised

**CRITICAL: VM Escape Scenario**

This is extremely rare but possible:

1. **Disconnect:** Immediately disconnect host from all networks
2. **Preserve:** Do not power off (preserves memory)
3. **Expert:** Contact security incident response team
4. **Isolate:** Move machine to isolated network segment
5. **Analyze:** Perform full forensic analysis
6. **Rebuild:** Consider full system rebuild

## Data Security

### No Sensitive Data

**NEVER store in VMs:**
- Real credentials
- Personal information
- Confidential data
- Production secrets
- API keys
- Private keys

### Test Data Guidelines

**ONLY use:**
- Fictional user data
- Randomly generated credentials
- Public domain information
- Synthetic test datasets
- Non-sensitive examples

## Secure VM Lifecycle

### Initial Deployment

```bash
# 1. Import with verification
VBoxManage import vulnos.ova

# 2. Configure network (Host-Only)
VBoxManage modifyvm "VulnOS" --nic1 hostonly

# 3. Create clean snapshot
VBoxManage snapshot "VulnOS" take "clean-install" \
  --description "Fresh installation, pre-testing"

# 4. Start VM
VBoxManage startvm "VulnOS" --type headless

# 5. Verify isolation
ping -c 4 8.8.8.8  # Should FAIL from VM
```

### Active Use

```bash
# Before each training session
VBoxManage snapshot "VulnOS" restore "clean-install"
VBoxManage startvm "VulnOS" --type headless

# After each session
VBoxManage controlvm "VulnOS" poweroff
```

### Secure Decommissioning

```bash
# 1. Stop VM
VBoxManage controlvm "VulnOS" poweroff

# 2. Delete all snapshots
VBoxManage snapshot "VulnOS" delete --all

# 3. Unregister and delete
VBoxManage unregistervm "VulnOS" --delete

# 4. Securely delete files (if required)
shred -vfz -n 3 /path/to/vulnos-disk.vdi
```

## Compliance Considerations

### Educational Institutions

**Required:**
- Written security policy
- Student acceptable use agreement
- Faculty supervision requirements
- Network isolation documentation
- Incident response plan

**Recommended:**
- Liability insurance
- Legal review
- IT security approval
- Regular security audits

### Corporate Training

**Required:**
- Management authorization
- Legal department review
- IT security approval
- Risk assessment
- Insurance verification

**Recommended:**
- Dedicated training network
- Professional penetration testing oversight
- Third-party security audit
- Compliance verification

## Monitoring and Auditing

### Access Logging

```bash
# Enable VM access logging
VBoxManage modifyvm "VulnOS" --recording on

# Log all SSH access (VM guest)
sudo nano /etc/ssh/sshd_config
# Add: LogLevel VERBOSE

# Centralized logging
sudo apt-get install rsyslog
# Configure remote logging to secure host
```

### Security Monitoring

**Monitor for:**
- Unauthorized VM startups
- Network configuration changes
- Snapshot deletions
- Export operations
- Unusual network traffic
- Failed authentication attempts

## Security Checklist

### Pre-Deployment

- [ ] Management authorization obtained
- [ ] Security policy reviewed
- [ ] Network isolation configured
- [ ] Firewall rules implemented
- [ ] Incident response plan documented
- [ ] Backup/snapshot strategy defined
- [ ] Access controls configured

### During Operation

- [ ] Network isolation verified
- [ ] Logs monitored regularly
- [ ] Access tracked and authorized
- [ ] Snapshots maintained
- [ ] Security incidents documented
- [ ] Regular security reviews

### Post-Use

- [ ] VMs properly shutdown
- [ ] Logs archived
- [ ] Lessons documented
- [ ] Security controls reviewed
- [ ] VMs securely stored or destroyed
- [ ] Final report completed

---

## Emergency Contacts

Maintain a list of emergency contacts:
- IT Security Team
- Network Administrator
- Legal Department
- Management
- Incident Response Team

---

**Version:** 1.0
**Last Updated:** November 16, 2025
**Classification:** Internal Use Only

**Remember:** These systems are INTENTIONALLY VULNERABLE. Treat with extreme caution.
