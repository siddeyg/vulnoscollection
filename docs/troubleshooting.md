# Vulnerable OS Collection - Troubleshooting Guide

## Common Issues and Solutions

This guide provides solutions to frequently encountered problems when working with the Vulnerable OS Collection.

---

## Table of Contents

1. [VM Import Issues](#vm-import-issues)
2. [Network Problems](#network-problems)
3. [VM Boot Issues](#vm-boot-issues)
4. [Application Access Problems](#application-access-problems)
5. [Performance Issues](#performance-issues)
6. [Database Connection Errors](#database-connection-errors)
7. [SSH Connection Problems](#ssh-connection-problems)
8. [Virtualization Platform Issues](#virtualization-platform-issues)

---

## VM Import Issues

### Issue: OVF Import Fails

**Symptoms:**
```
Error: Failed to import appliance
The appliance is not valid
```

**Causes:**
- Corrupted download
- Incompatible OVF version
- Insufficient disk space

**Solutions:**

**1. Verify Download Integrity**
```bash
# Check file size
ls -lh vulnos.ova

# If available, verify checksum
md5sum vulnos.ova
sha256sum vulnos.ova
```

**2. Re-download File**
```bash
# Clear browser cache
# Download again from MEGA link
# Use download manager for large files
```

**3. Check Disk Space**
```bash
# Linux/Mac
df -h

# Windows PowerShell
Get-PSDrive C | Select-Object Used,Free
```

**4. Try Alternative Import Method**
```bash
# VirtualBox command line
VBoxManage import vulnos.ova --vsys 0 --vmname "VulnOS"

# VMware command line (Linux)
ovftool vulnos.ova /path/to/vmware/directory/
```

### Issue: Import Hangs

**Symptoms:**
- Import progress stuck at certain percentage
- Application not responding

**Solutions:**

**1. Restart Virtualization Software**
```bash
# VirtualBox (Linux)
killall VirtualBox
killall VBoxSVC
VirtualBox

# VMware (Linux)
sudo systemctl restart vmware
```

**2. Import via Command Line**
```bash
# Less resource intensive
VBoxManage import vulnos.ova --vsys 0
```

**3. Increase System Resources**
- Close other applications
- Increase available RAM
- Free up disk space

---

## Network Problems

### Issue: Cannot Access VM from Host

**Symptoms:**
```bash
ping 192.168.56.101
# Request timeout
```

**Diagnosis:**
```bash
# Check VM network settings
VBoxManage showvminfo "VulnOS" | grep NIC

# Expected output: NIC 1: ... Host-only Interface 'vboxnet0'
```

**Solutions:**

**1. Verify Network Adapter**
```bash
# VirtualBox: Ensure Host-Only Adapter is selected
VBoxManage modifyvm "VulnOS" --nic1 hostonly

# Set specific adapter
VBoxManage modifyvm "VulnOS" --hostonlyadapter1 vboxnet0
```

**2. Create Host-Only Network (if missing)**
```bash
# VirtualBox
VBoxManage hostonlyif create
VBoxManage list hostonlyifs

# Configure network
VBoxManage hostonlyif ipconfig vboxnet0 \
  --ip 192.168.56.1 \
  --netmask 255.255.255.0
```

**3. Check VM Network Status (from VM console)**
```bash
# Login to VM
# Username: SecurityTube
# Password: 123321

# Check network interface
ip addr show

# Expected: eth0 with IP 192.168.56.x
```

**4. Restart Networking (on VM)**
```bash
# Ubuntu 16.04 and earlier
sudo service networking restart

# Ubuntu 18.04+
sudo netplan apply

# Or restart interface
sudo ifdown eth0 && sudo ifup eth0
```

### Issue: VM Has No IP Address

**Symptoms:**
```bash
ip addr show
# eth0: no inet address
```

**Solutions:**

**1. Request IP via DHCP**
```bash
sudo dhclient eth0

# Verify
ip addr show eth0
```

**2. Set Static IP**
```bash
# Edit network configuration
sudo nano /etc/network/interfaces

# Add:
auto eth0
iface eth0 inet static
  address 192.168.56.101
  netmask 255.255.255.0
  gateway 192.168.56.1

# Restart networking
sudo ifdown eth0 && sudo ifup eth0
```

**3. Check DHCP Server**
```bash
# On host machine
VBoxManage list dhcpservers

# Add DHCP server if missing
VBoxManage dhcpserver add \
  --ifname vboxnet0 \
  --ip 192.168.56.1 \
  --netmask 255.255.255.0 \
  --lowerip 192.168.56.100 \
  --upperip 192.168.56.200 \
  --enable
```

### Issue: Host-Only Network Not Listed

**Symptoms:**
- vboxnet0 not available in network adapter dropdown

**Solutions:**

**1. Create Host-Only Network**
```bash
VBoxManage hostonlyif create

# Verify creation
VBoxManage list hostonlyifs
```

**2. Reinstall VirtualBox Networking** (Windows)
- Control Panel → Network Connections
- Uninstall VirtualBox Host-Only Network
- Restart VirtualBox
- Create new Host-Only network

**3. Reset Network Stack** (Mac)
```bash
# Requires admin password
sudo /Library/Application\ Support/VirtualBox/LaunchDaemons/VirtualBoxStartup.sh restart
```

---

## VM Boot Issues

### Issue: VM Won't Start

**Symptoms:**
```
Error: Failed to start virtual machine
VT-x is disabled
```

**Causes:**
- Virtualization disabled in BIOS
- Hyper-V conflict (Windows)
- Insufficient resources

**Solutions:**

**1. Enable Virtualization in BIOS**
1. Restart computer
2. Enter BIOS/UEFI (usually F2, F10, or DEL)
3. Find CPU settings
4. Enable VT-x (Intel) or AMD-V (AMD)
5. Save and exit

**2. Disable Hyper-V** (Windows)
```powershell
# Run as Administrator
Disable-WindowsOptionalFeature -Online -FeatureName Microsoft-Hyper-V-All

# Restart computer
```

**3. Check Resource Allocation**
```bash
# Reduce VM memory if needed
VBoxManage modifyvm "VulnOS" --memory 1024

# Reduce CPU count
VBoxManage modifyvm "VulnOS" --cpus 1
```

### Issue: VM Boots to Black Screen

**Symptoms:**
- VM window shows black screen
- No boot messages
- VM appears running

**Solutions:**

**1. Increase Video Memory**
```bash
VBoxManage modifyvm "VulnOS" --vram 128
```

**2. Change Graphics Controller**
```bash
# Try different graphics controller
VBoxManage modifyvm "VulnOS" --graphicscontroller vmsvga
# Or
VBoxManage modifyvm "VulnOS" --graphicscontroller vboxvga
```

**3. Disable 3D Acceleration**
```bash
VBoxManage modifyvm "VulnOS" --accelerate3d off
```

**4. Reset VM**
```bash
VBoxManage controlvm "VulnOS" reset
```

### Issue: Kernel Panic on Boot

**Symptoms:**
```
Kernel panic - not syncing: VFS: Unable to mount root fs
```

**Solutions:**

**1. Restore Clean Snapshot**
```bash
VBoxManage snapshot "VulnOS" restore "clean-install"
```

**2. Check Virtual Disk**
```bash
# Verify disk integrity
VBoxManage showvminfo "VulnOS" | grep "SATA"
```

**3. Re-import VM**
- Delete corrupted VM
- Re-import from original OVA

---

## Application Access Problems

### Issue: "403 Forbidden" Error

**Symptoms:**
```
Forbidden
You don't have permission to access this resource.
```

**Solutions:**

**1. Check Apache Configuration**
```bash
# On VM
sudo nano /etc/apache2/sites-available/000-default.conf

# Ensure proper permissions in config
<Directory /var/www/html>
    Options Indexes FollowSymLinks
    AllowOverride All
    Require all granted
</Directory>

# Restart Apache
sudo service apache2 restart
```

**2. Fix File Permissions**
```bash
# Set proper ownership
sudo chown -R www-data:www-data /var/www/html/

# Set proper permissions
sudo chmod -R 755 /var/www/html/
```

**3. Disable SELinux** (if applicable)
```bash
sudo setenforce 0
```

### Issue: "404 Not Found" Error

**Symptoms:**
- Specific application returns 404
- Directory listing works

**Solutions:**

**1. Verify Application Path**
```bash
# List web applications
ls -la /var/www/html/

# Check if application exists
ls -la /var/www/html/vulnerable-app/
```

**2. Check Apache Virtual Hosts**
```bash
sudo apache2ctl -S

# Verify document root
grep DocumentRoot /etc/apache2/sites-enabled/*
```

**3. Restart Apache**
```bash
sudo service apache2 restart
```

### Issue: PHP Pages Show Source Code

**Symptoms:**
- PHP code displayed in browser
- Pages download instead of execute

**Solutions:**

**1. Install PHP Module**
```bash
# Check PHP installation
php -v

# Install if missing
sudo apt-get update
sudo apt-get install php libapache2-mod-php

# Enable PHP module
sudo a2enmod php7.0  # or php7.2, php7.4 depending on version

# Restart Apache
sudo service apache2 restart
```

**2. Check PHP Configuration**
```bash
# Verify PHP is processing
sudo nano /etc/apache2/mods-enabled/php7.0.conf

# Should contain:
<FilesMatch \.php$>
    SetHandler application/x-httpd-php
</FilesMatch>
```

---

## Performance Issues

### Issue: VM Extremely Slow

**Symptoms:**
- High CPU usage
- Slow response times
- Applications timeout

**Solutions:**

**1. Increase VM Resources**
```bash
# Increase RAM
VBoxManage modifyvm "VulnOS" --memory 2048

# Increase CPU cores
VBoxManage modifyvm "VulnOS" --cpus 2
```

**2. Enable PAE/NX**
```bash
VBoxManage modifyvm "VulnOS" --pae on
```

**3. Use SSD for VM Storage**
- Move VM to SSD
- Improves disk I/O significantly

**4. Disable Unnecessary Services**
```bash
# On VM, check running services
sudo systemctl list-units --type=service --state=running

# Disable unnecessary services
sudo systemctl disable bluetooth
sudo systemctl disable cups
```

**5. Optimize Guest Additions**
```bash
# Install VirtualBox Guest Additions
# In VM window: Devices → Insert Guest Additions CD

# Mount and install
sudo mount /dev/cdrom /mnt
cd /mnt
sudo ./VBoxLinuxAdditions.run
```

### Issue: Host Machine Slows Down

**Symptoms:**
- Entire computer becomes sluggish
- Other applications affected

**Solutions:**

**1. Reduce VM Resource Allocation**
```bash
# Lower RAM allocation
VBoxManage modifyvm "VulnOS" --memory 1024

# Reduce CPU cores
VBoxManage modifyvm "VulnOS" --cpus 1
```

**2. Use Headless Mode**
```bash
# Start without GUI (saves resources)
VBoxManage startvm "VulnOS" --type headless

# Access via SSH or web browser only
```

**3. Close Other VMs**
```bash
# List running VMs
VBoxManage list runningvms

# Power off unused VMs
VBoxManage controlvm "UnusedVM" poweroff
```

---

## Database Connection Errors

### Issue: "Can't connect to MySQL server"

**Symptoms:**
```
Error: Can't connect to MySQL server on 'localhost'
```

**Solutions:**

**1. Start MySQL Service**
```bash
# Check MySQL status
sudo service mysql status

# Start MySQL
sudo service mysql start

# Enable on boot
sudo systemctl enable mysql
```

**2. Check MySQL Socket**
```bash
# Verify socket exists
ls -la /var/run/mysqld/mysqld.sock

# Create directory if missing
sudo mkdir -p /var/run/mysqld
sudo chown mysql:mysql /var/run/mysqld
```

**3. Reset MySQL Password**
```bash
# Stop MySQL
sudo service mysql stop

# Start in safe mode
sudo mysqld_safe --skip-grant-tables &

# Connect and reset
mysql -u root
USE mysql;
UPDATE user SET authentication_string=PASSWORD('newpassword') WHERE User='root';
FLUSH PRIVILEGES;
exit;

# Restart normally
sudo service mysql restart
```

---

## SSH Connection Problems

### Issue: "Connection Refused"

**Symptoms:**
```bash
ssh SecurityTube@192.168.56.101
# ssh: connect to host 192.168.56.101 port 22: Connection refused
```

**Solutions:**

**1. Install/Start SSH Server**
```bash
# On VM (via console)
sudo apt-get update
sudo apt-get install openssh-server

# Start SSH service
sudo service ssh start

# Enable on boot
sudo systemctl enable ssh
```

**2. Check SSH Status**
```bash
sudo service ssh status

# Should show "active (running)"
```

**3. Verify SSH Listening**
```bash
sudo netstat -tlnp | grep :22

# Expected: tcp 0 0 0.0.0.0:22 0.0.0.0:* LISTEN
```

### Issue: "Permission Denied (publickey)"

**Solutions:**

**1. Use Password Authentication**
```bash
# Connect with password
ssh -o PreferredAuthentications=password SecurityTube@192.168.56.101
```

**2. Enable Password Authentication**
```bash
# On VM
sudo nano /etc/ssh/sshd_config

# Change:
PasswordAuthentication yes

# Restart SSH
sudo service ssh restart
```

---

## Virtualization Platform Issues

### VirtualBox-Specific

**Issue: Extension Pack Required**
```bash
# Download from virtualbox.org
# Install extension pack
VBoxManage extpack install Oracle_VM_VirtualBox_Extension_Pack-x.x.x.vbox-extpack
```

**Issue: Kernel Modules Not Loaded**
```bash
# Linux: Reinstall kernel modules
sudo /sbin/vboxconfig

# Verify modules
lsmod | grep vbox
```

### VMware-Specific

**Issue: VMware Tools Required**
```bash
# On VM
sudo apt-get install open-vm-tools
sudo systemctl restart open-vm-tools
```

---

## Emergency Recovery

### Complete Reset Procedure

If all else fails:

```bash
# 1. Stop VM
VBoxManage controlvm "VulnOS" poweroff

# 2. Restore clean snapshot (if available)
VBoxManage snapshot "VulnOS" restore "clean-install"

# 3. If no snapshot, delete and re-import
VBoxManage unregistervm "VulnOS" --delete
VBoxManage import vulnos.ova

# 4. Reconfigure network
VBoxManage modifyvm "VulnOS" --nic1 hostonly

# 5. Start VM
VBoxManage startvm "VulnOS"
```

---

## Getting Help

If problems persist:

1. **Check Logs:**
   ```bash
   # VirtualBox logs
   VBoxManage showvminfo "VulnOS" --log 0

   # VM system logs
   sudo tail -100 /var/log/syslog
   sudo tail -100 /var/log/apache2/error.log
   ```

2. **Community Resources:**
   - VirtualBox forums
   - VMware communities
   - Pentester Academy support
   - Security training forums

3. **Document Issues:**
   - Exact error messages
   - Steps to reproduce
   - System specifications
   - Screenshots if relevant

---

**Version:** 1.0
**Last Updated:** November 16, 2025

For more help, see [Documentation Index](index.md)
