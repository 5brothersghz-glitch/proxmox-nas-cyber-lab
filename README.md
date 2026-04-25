# Self-Hosted NAS and Cybersecurity Homelab (Proxmox)

## Demo

[![Lab Demo](https://img.youtube.com/vi/uF4IrCMtcxk/maxresdefault.jpg)](https://youtu.be/uF4IrCMtcxk)

Full walkthrough of the homelab, including NAS functionality, Wazuh SIEM monitoring, and hosted services.

---

## Overview

This project was developed during the Cybersecurity II INIT BUILD at Florida International University (FIU).

It is a self-hosted homelab built on Proxmox VE that functions as a Network Attached Storage (NAS) system while hosting multiple services including security monitoring, VPN access, cloud storage, web hosting, media streaming, and game server management.

All data and services are maintained locally, providing full control over infrastructure without reliance on external cloud providers.

---

## Objectives

- Build a centralized NAS for local data storage  
- Host multiple services in a virtualized environment  
- Maintain full control of data on-premise  
- Deploy a SIEM for security monitoring  
- Implement secure remote access via VPN  
- Simulate a real-world enterprise environment  

---

## Core Architecture

### Host System
- Proxmox VE (bare-metal hypervisor)

### Storage (NAS Functionality)
- Local storage managed through Proxmox  
- Centralized storage for virtual machines and services  
- Primary on-premise data repository  

### Virtual Machines / Services
- Linux VM (Wazuh SIEM)  
- Linux VM (Nextcloud)  
- Linux VM (Web server hosting)  
- Linux VM (Pterodactyl panel)  
- Linux VM (Media services)  
- Windows Server (Active Directory - optional)  
- Windows Client (monitored endpoint)  

---

## Services Deployed

### SIEM and Security Monitoring
- Wazuh  
- Log collection and analysis  
- Alert detection and severity classification  
- File integrity monitoring  
- Vulnerability detection  
- MITRE ATT&CK mapping  

### VPN Access
- WireGuard  
- Secure remote access into the homelab  
- Encrypted communication  

### Cloud Storage
- Nextcloud  
- Self-hosted file storage and synchronization  
- Full data ownership on-premise  

### Web Hosting
- Local web servers for hosting applications  
- Ability to deploy and manage services internally  

### Game Server Management
- Pterodactyl  
- Centralized game server control and management  

### Media Services
- Jellyfin  
- Navidrome  
- Self-hosted media streaming (video and music)  

### Endpoint Monitoring
- Windows client joined to lab environment  
- Wazuh agent installed  
- Real-time activity monitoring  

---

## Technologies Used

- Proxmox VE  
- Wazuh  
- WireGuard  
- Nextcloud  
- Pterodactyl  
- Jellyfin  
- Navidrome  
- Linux  
- Windows Server  
- Windows 10/11  
- Virtual networking  

---

## Setup Summary

### Proxmox Deployment
- Installed Proxmox on host hardware  
- Configured storage and networking  
- Created virtual machines for each service  

### Service Deployment
- Deployed Wazuh SIEM on Linux VM  
- Configured WireGuard for VPN access  
- Set up Nextcloud for file storage  
- Hosted web servers for applications  
- Installed Pterodactyl for game servers  
- Configured Jellyfin and Navidrome for media  

### Integration
- Connected endpoints to Wazuh  
- Verified log ingestion and alerts  
- Enabled secure remote access via VPN  
- Centralized data storage across services  

---

## Use Case

This environment simulates a self-hosted infrastructure where:

- All data is stored locally  
- Services are hosted on-premise  
- Users can securely access the network remotely  
- Security events are monitored through a SIEM  
- Media, files, and applications are fully controlled by the user  

---

## Skills Demonstrated

- Virtualization with Proxmox  
- NAS and storage management  
- SIEM deployment and monitoring  
- VPN configuration (WireGuard)  
- Self-hosted cloud infrastructure  
- Web server deployment  
- Service orchestration  
- Endpoint monitoring  
- Cybersecurity lab design  

---

## Future Improvements

- Implement RAID or redundant storage  
- Add backup and disaster recovery strategy  
- Expand SIEM detection rules  
- Simulate attack scenarios (brute force, malware)  
- Add firewall and IDS/IPS integration  
- Improve network segmentation  
- Automate deployments  

---

## Conclusion

This project demonstrates the ability to design and manage a fully self-hosted infrastructure combining storage, security, networking, and application hosting.

It reflects real-world skills in both cybersecurity and systems engineering within a controlled homelab environment.

---

## Author

Austin-Reid Rodriguez  
Cybersecurity Student  
Florida International University  
