# Cyber Security Internship – Task 4
## Setup and Use a Firewall on Windows

### 1. Objective
To configure and test basic firewall rules to allow or block network traffic using Windows Defender Firewall and PowerShell.

### 2. Tools Used
- Windows 10/11
- Windows Defender Firewall
- Windows PowerShell
- Python 3.13.2

### 3. Tasks Performed
1. Checked the Windows Firewall status.
2. Listed the existing firewall rules.
3. Created an inbound rule to block TCP traffic on port 23 (Telnet).
4. Verified the firewall rule.
5. Tested the firewall rule using a temporary Python TCP listener and another device.
6. Removed the temporary firewall rule to restore the original configuration.

### 4. Commands Used

**Check Firewall Status**
```powershell
Get-NetFirewallProfile | Format-Table Name, Enabled
```

**List Existing Firewall Rules**
```powershell
Get-NetFirewallRule | Format-Table DisplayName, Enabled, Direction, Action -AutoSize
```

**Block Incoming Traffic on Port 23**
```powershell
New-NetFirewallRule -DisplayName "Task4_Block_Telnet_Port23" -Direction Inbound -Protocol TCP -LocalPort 23 -Action Block -Profile Any
```

**Verify Firewall Rule**
```powershell
Get-NetFirewallRule -DisplayName "Task4_Block_Telnet_Port23"
```

**Check Port Filter**
```powershell
Get-NetFirewallRule -DisplayName "Task4_Block_Telnet_Port23" | Get-NetFirewallPortFilter
```

**Remove Firewall Rule**
```powershell
Remove-NetFirewallRule -DisplayName "Task4_Block_Telnet_Port23"
```

### 5. Screenshots

The `Screenshots` folder contains the practical implementation screenshots:

1. `01_Firewall_Status.png`
2. `02_Existing_Firewall_Rules.png`
3. `03_Block_Port23_Rule.png`
4. `04_Verify_Block_Rule.png`
5. `05A_Laptop_IP_Address.png`
6. `05B_Firewall_Block_Test.png`
7. `06_Rule_Removed.png`

### 6. Result
Configured a Windows Firewall rule to block incoming TCP traffic on port 23, verified the rule, tested connectivity, and removed the temporary rule after testing.

### 7. Conclusion
This task helped me understand Windows Firewall configuration, firewall rules, inbound traffic filtering, TCP ports, and basic network security.

### 8. Key Concepts
- Firewall Configuration
- Inbound and Outbound Rules
- Network Traffic Filtering
- TCP Ports
- Windows Defender Firewall
- Python Socket Programming

---

**Internship:** Cyber Security Internship  
**Task Number:** 04  
**Task Name:** Setup and Use a Firewall on Windows
