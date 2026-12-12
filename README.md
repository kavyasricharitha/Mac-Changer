
# 🔐 MAC Changer for Enhanced Network Security

## 📌 Project Overview

This cybersecurity practical project demonstrates the use of **GNU MAC Changer** in Kali Linux to inspect, randomize, customize, and restore the MAC address of a network interface.

The practical was performed on the `eth0` interface inside a VMware virtual machine.

The project also explores the privacy implications, security risks, and limitations of MAC address spoofing, along with defensive security recommendations.

## 🎯 Project Objectives

- Install and verify GNU MAC Changer in Kali Linux.
- Identify the network interface used for testing.
- Inspect current and permanent MAC addresses.
- Generate a random MAC address.
- Configure a custom MAC address.
- Restore the original MAC address.
- Understand the security risks and privacy benefits of MAC randomization.
- Identify defensive measures for secure network access control.

## 🛠️ Tools & Technologies

| Tool | Purpose |
|---|---|
| Kali Linux | Operating system |
| VMware | Virtualization environment |
| GNU MAC Changer | MAC address modification |
| Linux Terminal | Execute commands |
| eth0 | Network interface used |

## 💻 Practical Implementation

### 1. Update Package Information

```bash
sudo apt update
```

### 2. Install MAC Changer

```bash
sudo apt install macchanger -y
```

### 3. Verify Installation

```bash
macchanger --version
```

### 4. Identify Network Interface

```bash
ip link show
```

The interface used in this practical was `eth0`.

### 5. Check Original MAC Address

```bash
sudo macchanger -s eth0
```

### 6. Randomize MAC Address

```bash
sudo ip link set eth0 down
sudo macchanger -r eth0
sudo ip link set eth0 up
```

**Observed Random MAC Address:**

`e2:c8:50:56:84:9b`

### 7. Configure Custom MAC Address

```bash
sudo ip link set eth0 down
sudo macchanger -m 02:11:22:33:44:55 eth0
sudo ip link set eth0 up
```

Verify the custom MAC address:

```bash
sudo macchanger -s eth0
```

**Custom MAC Address:**

`02:11:22:33:44:55`

### 8. Restore Original MAC Address

```bash
sudo ip link set eth0 down
sudo macchanger -p eth0
sudo ip link set eth0 up
```

Verify restoration:

```bash
sudo macchanger -s eth0
```

The current MAC address should match the permanent MAC address.

## 📊 Project Results

| Activity | Result | Status |
|---|---|---|
| Interface Identification | eth0 | ✅ Completed |
| Original MAC Address | 00:0c:29:xx:xx:xx | ✅ Completed |
| Random MAC Generation | e2:c8:50:56:84:9b | ✅ Completed |
| Custom MAC Configuration | 02:11:22:33:44:55 | ✅ Completed |
| Original MAC Restoration | Matches permanent MAC | ✅ Completed |

## 🔍 Security Analysis

### 1. Privacy Impact
MAC randomization can reduce certain types of device tracking. However, it does not provide complete anonymity because other identifiers, such as IP addresses and account information, may still be used for tracking.

### 2. Device Impersonation Risk
MAC addresses can be modified through software. An attacker may attempt to imitate another device's MAC address, potentially undermining weak network access controls.

### 3. MAC Filtering Limitations
MAC filtering provides only basic access control. It should not be considered strong authentication because MAC addresses can be observed and spoofed.

### 4. Network Monitoring
Changing a MAC address can make a device appear as a different device in network logs. Administrators should correlate multiple identifiers when monitoring network activity.

## 🛡️ Defensive Security Recommendations

- Use WPA2 or WPA3 wireless encryption.
- Implement 802.1X authentication in enterprise networks.
- Monitor network access logs.
- Use Network Access Control (NAC).
- Implement endpoint management solutions.
- Never rely solely on MAC filtering for authentication.
- Perform testing only on authorized systems and networks.

## 📚 Learning Outcomes

- Understood MAC address structure and functionality.
- Learned Linux network interface identification.
- Installed and used GNU MAC Changer.
- Practiced MAC address randomization.
- Configured a custom MAC address.
- Restored and verified the permanent MAC address.
- Understood MAC spoofing risks and defensive security practices.

## 📸 Screenshot Evidence

Add your practical screenshots to a folder named `screenshots`.

Suggested screenshots:

| Screenshot | Description |
|---|---|
| 01-installation.png | GNU MAC Changer installation |
| 02-version.png | Version verification |
| 03-interface.png | Network interface identification |
| 04-original-mac.png | Original MAC address |
| 05-random-mac.png | Random MAC generation |
| 06-custom-mac.png | Custom MAC configuration |
| 07-restoration.png | Original MAC restoration |
| 08-final-verification.png | Final MAC verification |

### Example Screenshot

```markdown
![MAC Changer Installation](screenshots/01-installation.png)
```

## 📁 Project Structure

```text
MAC-Changer-Project/
│
├── README.md
│
├── screenshots/
│   ├── 01-installation.png
│   ├── 02-version.png
│   ├── 03-interface.png
│   ├── 04-original-mac.png
│   ├── 05-random-mac.png
│   ├── 06-custom-mac.png
│   ├── 07-restoration.png
│   └── 08-final-verification.png
│
└── report/
    └── MAC-Changer-Project.pdf
```

## ⚖️ Ethical Considerations

This project was performed in an authorized Kali Linux virtual lab environment.

MAC address modification should only be performed on systems and networks that you own or have explicit permission to test.

Unauthorized MAC spoofing to impersonate devices, bypass access controls, or disrupt networks is not permitted.

## 📖 References

- GNU MAC Changer Documentation
- Kali Linux Documentation
- Linux `ip-link(8)` Manual
- IEEE 802 Networking Standards
- Wi-Fi Alliance – WPA2 and WPA3 Security

## 🏁 Conclusion

This project provided hands-on experience with MAC address inspection, randomization, custom configuration, and restoration using GNU MAC Changer in Kali Linux.

It demonstrated that MAC randomization can support privacy but cannot provide complete anonymity or secure device authentication.

Strong encryption, authentication, access control, and network monitoring are essential for improving network security.

---

**Project:** MAC Changer for Enhanced Network Security  
**Category:** Cybersecurity Practical Project  
**Environment:** Kali Linux | VMware  
**Tool:** GNU MAC Changer  
**Network Interface:** eth0

⭐ If you find this project useful, consider giving the repository a star!
