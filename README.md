<p align="center">
  <img src="./assets/banner.png" alt="Banner" width="100%">
</p>

# KAREEM_AIR

KAREEM_AIR.py is a Python-based Wi-Fi penetration testing tool designed for authorized security assessments. The tool provides comprehensive wireless network analysis and attack capabilities.

---

## Disclaimer

This tool is intended for authorized security testing only.  
Do not use it on networks that you do not own or have explicit permission to test.  
The author is not responsible for any misuse or illegal activity performed using this tool.

---


## Installation

```bash
git https://github.com/kareem-abdelmuttalib/KAREEM-AIR.git
cd KAREEM-AIR
cd src
sudo apt install nmcli iw nmap aircrack-ng
sudo python3 KAREEM_AIR.py
```

## Key Features

### 1. Network Reconnaissance
- Current connection diagnostics
- Passive and active network scanning (monitor mode)
- Signal strength monitoring with live meter
- Port scanning and vulnerability assessment

### 2. Offensive Operations
- Toggle monitor mode using airmon-ng
- Device enumeration using airodump-ng
- Deauthentication attacks using aireplay-ng
- Connected client analysis

### 3. Reporting
- Export scan results to TXT and CSV formats
- Security assessment of encryption protocols
- Channel optimization recommendations

---

## Technical Implementation

### Dependencies
- Standard penetration testing tools:
  - aircrack-ng suite
  - nmap
  - NetworkManager
- Python subprocess module for CLI tool integration

### Code Structure
- Object-oriented design with WifiDiag class handling core functionality
- Modular menu system including main, reconnaissance, advanced, and export menus
- Temporary file management for scan results

### Security Considerations
- Explicit warning about authorized use only
- Restoration of normal network mode after testing
- Proper process management for attack termination

---

## Usage Recommendations

### Legal Compliance
- Use only on networks you own or have permission to test
- Disclose capabilities to stakeholders before deployment

### Best Practices
- Review scan results carefully before executing attacks
- Monitor system resources during active operations
- Verify normal network operation after testing

### Limitations
- Requires root privileges for advanced features
- Dependent on availability of external tools
- Limited WPA3 support in the current version
