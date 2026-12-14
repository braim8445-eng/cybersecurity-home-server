# Debian Home Server Infrastructure

**Technical Documentation, Configuration and Testing Report**

| | |
| --- | --- |
| **Project category** | Linux System Administration, Network Security, Self-Hosted Infrastructure |
| **Operating system** | Debian 13 (Trixie) |
| **Server hardware** | MSI GF63 Thin 9SCX |
| **Documentation language** | English |
| **Project status** | Core infrastructure deployed and tested |

> **Publishing note:** The Tailscale address in this document is replaced with the placeholder `<TAILSCALE_IP>`. Local RFC 1918 addresses (192.168.100.x) are kept for clarity. Never publish credentials, keys or unredacted configuration files (see [Section 25](#25-suggested-project-repository-structure)).

## Table of Contents

1. [Introduction](#1-introduction)
2. [Project Objectives](#2-project-objectives)
3. [Hardware and Software Requirements](#3-hardware-and-software-requirements)
4. [Network Architecture](#4-network-architecture)
5. [Debian Installation and Initial Configuration](#5-debian-installation-and-initial-configuration)
6. [Network Configuration](#6-network-configuration)
7. [Remote Administration with SSH](#7-remote-administration-with-ssh)
8. [Secure Remote Connectivity with Tailscale](#8-secure-remote-connectivity-with-tailscale)
9. [Firewall Configuration with UFW](#9-firewall-configuration-with-ufw)
10. [Docker Infrastructure](#10-docker-infrastructure)
11. [DNS Filtering with AdGuard Home](#11-dns-filtering-with-adguard-home)
12. [Network File Sharing with Samba](#12-network-file-sharing-with-samba)
13. [Private Cloud Storage with Nextcloud](#13-private-cloud-storage-with-nextcloud)
14. [System Monitoring with Netdata](#14-system-monitoring-with-netdata)
15. [Service Monitoring with Uptime Kuma](#15-service-monitoring-with-uptime-kuma)
16. [Automated Encrypted Backups with Restic](#16-automated-encrypted-backups-with-restic)
17. [Backup Restoration and Disaster Recovery](#17-backup-restoration-and-disaster-recovery)
18. [Security Implementation](#18-security-implementation)
19. [Testing and Validation](#19-testing-and-validation)
20. [Problems Encountered and Solutions](#20-problems-encountered-and-solutions)
21. [Future Improvements](#21-future-improvements)
22. [Conclusion](#22-conclusion)
23. [Appendix: Useful Administration Commands](#23-appendix-useful-administration-commands)

---

## 1. Introduction

This project focuses on building a self-hosted home server using Debian 13 on repurposed laptop hardware.

The objective is to create a centralized infrastructure capable of providing private cloud storage, network file sharing, DNS filtering, remote administration, system monitoring, and automated backups.

Instead of relying entirely on external cloud services, the infrastructure allows the administrator to host and manage services locally while maintaining secure remote access.

Several services are deployed using Docker to simplify application management, isolation, and maintenance. Other components, such as SSH, UFW, and Netdata, are installed directly on the Debian operating system.

The project also incorporates encrypted backups stored on a separate Windows computer, providing an additional layer of data protection.

The final result is a personal server infrastructure that combines Linux administration, networking, cybersecurity, virtualization concepts, containerization, monitoring, and backup management.

## 2. Project Objectives

- Install and configure Debian 13 as a dedicated server operating system.
- Repurpose an existing laptop into a continuously running server.
- Configure persistent wireless networking.
- Enable secure remote administration through SSH.
- Implement private remote connectivity using Tailscale.
- Protect the infrastructure with UFW firewall rules.
- Deploy applications using Docker and Docker Compose.
- Implement DNS filtering using AdGuard Home.
- Provide centralized network file sharing using Samba.
- Deploy a private cloud using Nextcloud.
- Monitor hardware and system performance using Netdata.
- Monitor service availability using Uptime Kuma.
- Implement encrypted and automated backups using Restic.
- Verify backup integrity through an actual restoration test.

## 3. Hardware and Software Requirements

### 3.1 Hardware Specifications

The server uses an MSI GF63 Thin 9SCX laptop that was repurposed to operate as a home server.

| Component | Specification |
| --- | --- |
| Device | MSI GF63 Thin 9SCX |
| Processor | Intel Core 9th Generation |
| Graphics | NVIDIA GTX 1650 |
| RAM | 16 GB |
| Primary storage | 256 GB Kingston NVMe SSD |
| Wireless adapter | Intel Wireless-AC 9560 |
| Network connection | Wi-Fi |

The laptop provides sufficient resources to operate the selected services simultaneously.

The original Windows installation was replaced with Debian to provide a lightweight server environment.

### 3.2 Software and Technologies

| Software | Purpose |
| --- | --- |
| Debian 13 | Main server operating system |
| OpenSSH | Secure remote administration |
| Tailscale | Private remote connectivity |
| UFW | Firewall management |
| Docker | Container management |
| Docker Compose | Container deployment |
| AdGuard Home | DNS filtering and ad blocking |
| Samba | Network file sharing |
| Nextcloud | Private cloud storage |
| Netdata | Hardware and system monitoring |
| Uptime Kuma | Service availability monitoring |
| Restic | Encrypted backup management |
| smartmontools | SSD health monitoring |
| unattended-upgrades | Automatic security updates |

## 4. Network Architecture

### 4.1 Network Overview

The server operates within the home network and communicates with other devices through the local router.

The server uses Wi-Fi rather than a wired Ethernet connection.

| Device | IP address | Purpose |
| --- | --- | --- |
| Debian server | 192.168.100.5 | Main server |
| Windows PC | 192.168.100.107 | Administration and backup storage |
| Home router | 192.168.100.1 | Network gateway |
| Docker bridge gateway | 172.18.0.1 | Host access from monitoring container |
| Uptime Kuma container | 172.18.0.2 | Monitoring service |

The server also has a Tailscale address (`<TAILSCALE_IP>`). This address allows authorized devices to access the server remotely without exposing its services directly to the public internet.

### 4.2 Network Topology

![Network topology](network/topology.png)

*(Insert the topology diagram at `network/topology.png`.)*

### 4.3 Network Services

| Service | Port | Purpose |
| --- | --- | --- |
| SSH | 22 | Remote administration |
| DNS | 53 TCP/UDP | DNS resolution |
| Nextcloud | 80/443 or configured web port | Private cloud access |
| AdGuard Home administration | 3000 | Web administration |
| Uptime Kuma | 3001 | Monitoring dashboard |
| Netdata | 19999 | System monitoring |
| Samba | 445 | File sharing |
| Disk monitoring endpoint | 9100 | Monitoring data |

The services are not all exposed through the same network interface. Firewall rules and Docker port bindings restrict access according to their intended use.

## 5. Debian Installation and Initial Configuration

### 5.1 Operating System Installation

Debian 13 was installed on the MSI GF63 Thin 9SCX.

A minimal installation was selected to avoid unnecessary desktop applications and reduce resource consumption. The server was configured to operate without a graphical desktop environment, allowing the machine to dedicate its resources to server applications.

### 5.2 Initial System Update

After installation, the package repositories were updated and installed packages upgraded.

```bash
sudo apt update
sudo apt upgrade -y
```

Basic administration utilities were installed as required.

### 5.3 Automatic Security Updates

The `unattended-upgrades` package was installed to automate security updates.

```bash
sudo apt install unattended-upgrades
```

Automatic package-list updates and unattended upgrades were enabled through `/etc/apt/apt.conf.d/20auto-upgrades`:

```text
APT::Periodic::Update-Package-Lists "1";
APT::Periodic::Unattended-Upgrade "1";
```

Automatic system reboots were left disabled to avoid unexpected interruptions to running services.

## 6. Network Configuration

### 6.1 Wireless Connectivity

The server uses the Intel Wireless-AC 9560 adapter. The wireless interface is `wlo1`.

Wireless connectivity was configured using `wpa_supplicant`, with the configuration stored in `/etc/wpa_supplicant/wpa_supplicant-wlo1.conf`. The associated service was enabled to maintain wireless connectivity after restarting the server, and the configuration was tested through a reboot.

### 6.2 Static DHCP Reservation

A DHCP reservation was configured on the home router to ensure that the server consistently receives the same local IP address, `192.168.100.5`.

This avoids having to update service configurations whenever the server's local address changes.

### 6.3 Network Verification

```bash
ip addr
ip route
ping -c 4 192.168.100.1
```

Expected result: successful communication with the home router.

## 7. Remote Administration with SSH

### 7.1 Introduction

OpenSSH was configured to allow remote administration from the Windows PC without requiring physical access to the server.

### 7.2 SSH Installation

```bash
sudo apt install openssh-server
sudo systemctl enable --now ssh
sudo systemctl status ssh
```

### 7.3 SSH Key Authentication

SSH key-based authentication was configured between the Windows PC and the Debian server. The Windows computer uses its private key to authenticate with the public key stored on the server. This avoids relying on password-based SSH authentication.

> Private keys must remain confidential and must never be included in public documentation or GitHub repositories.

### 7.4 SSH Security

- Root SSH login disabled.
- Password-based SSH authentication disabled.
- Key-based authentication used.
- SSH access restricted by firewall rules.

### 7.5 Remote Connection

```bash
ssh USERNAME@192.168.100.5
```

Replace `USERNAME` with the actual Linux administration account. Expected result: an authenticated terminal session on the Debian server.

## 8. Secure Remote Connectivity with Tailscale

### 8.1 Introduction

Tailscale was deployed to provide secure remote connectivity between authorized devices. It creates a private network between enrolled devices without requiring traditional router port forwarding, so the server can be accessed even when the administrator is outside the home network.

### 8.2 Installation

Tailscale was installed using its official Linux installation procedure. After installation, the service was enabled and the server authenticated to the Tailscale network.

```bash
sudo systemctl status tailscaled
tailscale ip -4
```

### 8.3 Remote Access

| Service | Address |
| --- | --- |
| SSH | `<TAILSCALE_IP>:22` |
| AdGuard Home | `<TAILSCALE_IP>:3000` |
| Uptime Kuma | `<TAILSCALE_IP>:3001` |
| Netdata | `<TAILSCALE_IP>:19999` |
| Samba | `<TAILSCALE_IP>:445` |

The exact web address for Nextcloud depends on its configured web port.

The services are accessed only by authorized devices with access to the private Tailscale network, subject to their firewall and application settings.

### 8.4 Mobile Connectivity

Tailscale was also installed on an iPhone. The connection was tested using mobile data, confirming that the server could be accessed outside the local Wi-Fi network.

## 9. Firewall Configuration with UFW

### 9.1 Introduction

UFW (Uncomplicated Firewall) was installed to manage incoming and outgoing network traffic. The objective was to reduce unnecessary network exposure and restrict access to server services.

### 9.2 Installation and Activation

```bash
sudo apt install ufw
sudo ufw default deny incoming
sudo ufw default allow outgoing
sudo ufw default deny routed
```

The firewall was configured to allow the required services.

### 9.3 Firewall Rules

- SSH access from the local network and Tailscale.
- Samba access from the local network and authorized Tailscale connectivity.
- Netdata access through Tailscale.
- Restricted communication between the Uptime Kuma container and the host monitoring endpoint.
- DNS access for the local network.

The firewall was enabled after the necessary access rules were configured.

### 9.4 Verification

```bash
sudo ufw status verbose
```

Expected result: UFW is active and displays the configured rules.

> Do not expose unnecessary firewall details that reveal private network information if publishing the report publicly.

## 10. Docker Infrastructure

### 10.1 Introduction

Docker was installed to simplify the deployment and management of applications. Containerization allows services to operate in isolated environments with their own application dependencies. Docker Compose was used to define and manage multi-container applications.

### 10.2 Installation

Docker Engine and its associated components were installed from the official Docker Debian repository:

- Docker Engine
- Docker CLI
- containerd
- Docker Buildx
- Docker Compose plugin

Docker was enabled at system startup.

```bash
sudo systemctl status docker
sudo docker run hello-world
```

Expected result: Docker successfully downloads and runs the test image.

### 10.3 Container Management

```bash
# Running containers
sudo docker ps

# All containers, including stopped ones
sudo docker ps -a

# Container logs
sudo docker logs CONTAINER_NAME

# Docker Compose (run from the application's directory)
sudo docker compose up -d
sudo docker compose down
```

### 10.4 Deployed Containers

| Container | Application |
| --- | --- |
| adguardhome | DNS filtering |
| uptime-kuma | Service monitoring |
| nextcloud | Private cloud |
| nextcloud-db | Nextcloud database |
| nextcloud-redis | Nextcloud caching |

Additional Docker services may be added as the infrastructure develops.

## 11. DNS Filtering with AdGuard Home

### 11.1 Introduction

AdGuard Home was deployed to provide DNS-level filtering. DNS filtering allows the server to block requests to known advertising, tracking, and unwanted domains. Instead of installing separate browser extensions on every device, DNS filtering can protect devices that use the configured DNS resolver.

### 11.2 Deployment

AdGuard Home was deployed using Docker Compose. Its persistent configuration and working data are stored under `/opt/adguardhome/`.

| Port | Purpose |
| --- | --- |
| 53 TCP | DNS queries |
| 53 UDP | DNS queries |
| 3000 TCP | Administration interface |

The DNS service is bound to the server's local IP, while the administration interface is accessible through Tailscale.

### 11.3 Administration Interface

The administration interface is available at `http://<TAILSCALE_IP>:3000`. The initial setup was completed through the web interface, and administrative credentials were configured during installation.

### 11.4 DNS Configuration

The Windows PC was configured to use the Debian server (`192.168.100.5`) as its preferred DNS resolver. The alternate DNS resolver was configured separately.

The server's DNS functionality was tested by checking the AdGuard query log and confirming that requests from the Windows PC appeared.

### 11.5 DNS Filtering Verification

The query log provides information about DNS requests and blocked domains. Expected results:

- DNS queries appear in the query log.
- Requests from the configured devices are visible.
- Matching filtering rules block unwanted domains.

## 12. Network File Sharing with Samba

### 12.1 Introduction

Samba was installed to provide network file sharing between the Debian server and other devices. It allows the server to act as a centralized storage location accessible through the SMB protocol.

### 12.2 Installation

```bash
sudo apt install samba
```

The shared directory `/srv/samba/shared` was created. A dedicated system account named `fileshare` was created for accessing the shared directory. This account is separate from the main Linux administration account.

### 12.3 Permissions

The shared directory uses restricted group-based permissions. Ownership and permissions were configured to allow the dedicated sharing account to read and write files.

The share is configured in `/etc/samba/smb.conf`:

```ini
[Shared]
   path = /srv/samba/shared
   browseable = yes
   read only = no
   guest ok = no
   valid users = fileshare
   force group = fileshare
   create mask = 0660
   directory mask = 2770
```

Guest access is disabled, and authentication is required.

### 12.4 Configuration Verification

```bash
sudo testparm -s
sudo systemctl enable --now smbd
```

### 12.5 Windows Access

From Windows File Explorer: `\\192.168.100.5\Shared`

A persistent network drive was configured using the drive letter `Z:`. The connection can also be established through Command Prompt:

```bat
net use Z: \\192.168.100.5\Shared /user:fileshare *
```

Windows prompts for the Samba password.

### 12.6 iPhone Access

The iPhone Files application was configured to connect to the SMB share using `smb://<TAILSCALE_IP>`. The connection uses the registered-user option and the Samba account.

### 12.7 Testing

- Connecting from Windows.
- Creating, reading and writing files.
- Connecting from the iPhone.
- Accessing the share remotely through Tailscale.

All these core sharing functions were successfully tested.

## 13. Private Cloud Storage with Nextcloud

### 13.1 Introduction

Nextcloud was deployed to provide private cloud storage hosted on the Debian server. It allows users to access and manage their files through a web interface or mobile application, as a self-hosted alternative to external cloud storage services.

### 13.2 Deployment Architecture

Nextcloud is deployed using Docker.

| Component | Purpose |
| --- | --- |
| Nextcloud | Main web application |
| MariaDB | Database management |
| Redis | Caching and performance support |

Persistent data is maintained using Docker volumes and server directories. Important Nextcloud directories include:

- `/srv/nextcloud/html`
- `/var/backups/nextcloud`

The database dump is also stored temporarily in the backup directory during the automated backup process.

### 13.3 Web Interface

The Nextcloud web interface is used to upload and download files, organize folders, manage cloud storage, and access stored data from supported devices.

### 13.4 Mobile Access

The Nextcloud mobile application was installed on the iPhone and connected to the self-hosted server. Manual photo upload was tested successfully, and automatic photo and video upload was configured for newly taken photos.

An important limitation observed during testing is that the automatic-upload configuration does not automatically upload the entire existing camera roll. Existing photos and videos require a separate initial upload. iOS background activity may also delay automatic uploads.

### 13.5 Testing

- Server connection.
- User authentication.
- Manual photo upload.
- Access to uploaded files.

Automatic uploading of newly taken photos was configured, while the complete initial camera-roll upload remains a separate task.

## 14. System Monitoring with Netdata

### 14.1 Introduction

Netdata was installed to provide real-time system monitoring of the server's performance and resource utilization, without manually running commands.

### 14.2 Installation

Netdata was installed using its official installation script with the stable release channel. The service was enabled and started.

### 14.3 Monitoring Capabilities

- CPU utilization
- Memory utilization
- System load
- Disk activity
- Network traffic
- Hardware temperatures
- System performance over time

The `lm-sensors` package was also installed to provide temperature information from supported hardware sensors.

### 14.4 Access

Netdata is accessible through the Tailscale network at `http://<TAILSCALE_IP>:19999`. Firewall rules restrict access to the Tailscale interface.

### 14.5 Hardware Health

The system exposes temperature information from the CPU, NVMe SSD, and other supported sensors. The SSD was also checked using SMART information to help identify possible hardware problems before they become serious.

### 14.6 Testing

The dashboard was accessed from both Windows and the iPhone. Live CPU, RAM, network, disk, and temperature information was verified.

## 15. Service Monitoring with Uptime Kuma

### 15.1 Introduction

Uptime Kuma was deployed to monitor the availability of services running on the Debian server. Unlike Netdata, which focuses on system performance, Uptime Kuma focuses on whether services are reachable and responding.

### 15.2 Deployment

Uptime Kuma was deployed using Docker Compose. Its persistent data is stored in the Docker volume `uptime-kuma-data`, and the web interface is accessible at `http://<TAILSCALE_IP>:3001`.

### 15.3 Configured Monitors

| Monitor | Type | Purpose |
| --- | --- | --- |
| Debian SSH | TCP Port | SSH availability |
| Uptime Kuma | HTTP | Dashboard availability |
| Debian Server | Ping | Server connectivity |
| AdGuard DNS | DNS | DNS resolution |
| Samba File Sharing | TCP Port | SMB availability |
| Debian Disk Space | HTTP | Disk usage status |
| Nightly Backup Status | HTTP | Backup status |
| SSD Health | HTTP | SMART health |
| Debian CPU & RAM | HTTP | System resource statistics |

### 15.4 Custom Monitoring Endpoint

A custom Python monitoring service was developed.

- Script: `/usr/local/sbin/disk-monitor.py`
- systemd unit: `/etc/systemd/system/disk-monitor.service`
- Listens on the Docker bridge gateway: `172.18.0.1:9100`

| Endpoint | Information |
| --- | --- |
| `/health` | Root filesystem disk usage |
| `/backup` | Backup execution status |
| `/smart` | SSD SMART health information |
| `/system` | CPU, RAM and system load |

The endpoint allows Uptime Kuma to monitor host information that would otherwise not be directly available from inside the container.

### 15.5 Testing

The configured monitors were tested and confirmed to report their expected states. The backup monitor is designed to report success only when the backup status endpoint returns a successful status.

## 16. Automated Encrypted Backups with Restic

### 16.1 Introduction

A backup system was implemented to protect important server data against accidental deletion, corruption, and system failure.

Restic was selected because it supports encrypted, deduplicated, incremental backups. The backup repository is stored on a separate Windows computer rather than on the Debian server's primary SSD, providing separation between the main server and the backup storage.

### 16.2 Backup Storage Architecture

The Windows PC (`192.168.100.107`) hosts the backup storage. A dedicated Windows account was created for the backup process, and the Windows directory was shared over SMB and mounted on Debian.

- Mount point: `/mnt/windows-backups`
- Restic repository: `/mnt/windows-backups/restic`

The mount is configured persistently through `/etc/fstab` using CIFS and systemd automount options.

### 16.3 Restic Installation

```bash
sudo apt install restic
```

The repository was initialized using a dedicated encryption password, stored in the root-only file `/root/.restic-password` with restricted filesystem permissions. The repository is encrypted, so its contents cannot be read without the correct password.

> **Important:** The encryption password must be kept securely. Losing it can make the backup repository unrecoverable.

### 16.4 Backup Sources

| Source | Purpose |
| --- | --- |
| `/var/backups/nextcloud` | Nextcloud database dump |
| `/srv/samba/shared` | Samba shared files |
| `/srv/nextcloud/html` | Nextcloud application files |
| `/opt/adguardhome` | AdGuard configuration and data |
| `/opt/uptime-kuma` | Uptime Kuma deployment files |
| Uptime Kuma Docker volume | Monitoring application data |
| `/etc/samba` | Samba configuration |
| `/etc/ssh` | SSH configuration |
| `/etc/ufw` | Firewall configuration |
| `/etc/wpa_supplicant` | Wireless configuration |
| `/etc/fstab` | Persistent mount configuration |
| `/etc/hostname` | Server hostname |
| `/etc/hosts` | Local host configuration |
| Docker service override directory | Docker service configuration |
| `/usr/local/sbin/wait-server-ips.sh` | Server startup helper |

### 16.5 Backup Script

The automated script is `/usr/local/sbin/server-backup.sh`, executed with root privileges and protected with restricted permissions. Its main operations are:

1. Initialize backup status tracking.
2. Check whether today's backup has already succeeded.
3. Check whether the Windows backup storage is available.
4. Verify that the repository and password file are accessible.
5. Verify that all configured backup sources exist.
6. Stop selected application containers to obtain a consistent application backup.
7. Create a Nextcloud database dump.
8. Run Restic to create an encrypted snapshot.
9. Restart the stopped application containers.
10. Apply the snapshot retention policy.
11. Update the backup status for monitoring.

The database dump is temporary and removed during cleanup. The script also contains error-handling and service-restart logic to avoid leaving the selected applications stopped after an unsuccessful backup.

### 16.6 Backup Scheduling

The backup is scheduled using systemd timers:

- Service: `/etc/systemd/system/server-backup.service`
- Timer: `/etc/systemd/system/server-backup.timer`

The configured backup window is between **03:00 and 05:00**, with attempts every 15 minutes. This allows the backup process to retry if the Windows backup storage is temporarily unavailable.

The script checks a daily success marker before starting a new backup. After a successful backup, later scheduled attempts exit without creating duplicate snapshots. The schedule was selected to reduce disruption to household network usage.

### 16.7 Snapshot Retention

```bash
restic forget --tag nightly --keep-daily 7 --prune
```

This retains the seven most recent daily snapshots covered by the policy and removes data no longer needed by retained snapshots. Restic uses deduplication, so unchanged data does not need to be stored again in full for every snapshot.

### 16.8 Backup Verification

```bash
sudo restic -r /mnt/windows-backups/restic \
  --password-file /root/.restic-password snapshots
```

A successful backup was created on **14 December 2026**.

- Snapshot ID: `514b7527`
- Tag: `nightly`
- First backup processed approximately 841 MiB of source data and stored approximately 291 MiB in the repository.

## 17. Backup Restoration and Disaster Recovery

### 17.1 Introduction

Creating backups alone does not guarantee that data can be recovered. A restoration test was therefore performed to verify that the Restic repository could be opened and that data could be recovered successfully.

### 17.2 Restoration Test

The test used snapshot `514b7527`. A temporary directory was created:

```bash
sudo mkdir -p /tmp/restic-restore-test
```

The hostname file was restored without overwriting the original system file:

```bash
sudo restic -r /mnt/windows-backups/restic \
  --password-file /root/.restic-password \
  restore 514b7527 \
  --target /tmp/restic-restore-test \
  --include /etc/hostname
```

The restored file was compared with the original:

```bash
sudo diff -s /etc/hostname \
  /tmp/restic-restore-test/etc/hostname
```

### 17.3 Restoration Results

The restoration completed successfully. Restic reported:

- Repository opened successfully.
- Snapshot recovered successfully.
- One file restored (6 bytes).
- No restoration errors reported.

The comparison command returned:

```text
Files /etc/hostname and /tmp/restic-restore-test/etc/hostname are identical
```

This confirms that the repository was readable, the encryption password worked, and the selected file could be recovered correctly. The original hostname file was never overwritten, and the temporary test directory was removed after verification.

### 17.4 Importance of Restoration Testing

This test demonstrates that the backup system is capable of recovering data from a stored snapshot. However, it was a targeted file restoration test rather than a complete server disaster-recovery exercise.

A future test should include restoring a larger application dataset and validating the Nextcloud database and files together.

## 18. Security Implementation

### 18.1 SSH Hardening

- Root SSH login disabled.
- Password-based SSH authentication disabled.
- SSH key authentication configured.

### 18.2 Firewall Protection

- Incoming traffic denied by default.
- Outgoing traffic allowed by default.
- Routed traffic denied by default.
- Required services allowed through specific firewall rules.
- Administrative dashboards restricted to Tailscale where configured.

### 18.3 Private Remote Access

Tailscale is used for remote connectivity instead of exposing administration services directly to the public internet. No router port forwarding was required for the remote administration setup.

### 18.4 Application Authentication

- Samba requires an authenticated user.
- Nextcloud uses application authentication.
- AdGuard Home uses administrative authentication.
- Uptime Kuma uses dashboard authentication.

### 18.5 Backup Encryption

Restic encrypts backup data before storing it in the repository. The encryption password is stored in a root-only file.

### 18.6 Automatic Security Updates

Unattended upgrades are enabled to install available security updates automatically.

### 18.7 Service Isolation

Docker is used to deploy applications in separate containers. This simplifies service management and reduces dependency conflicts, although containerization does not replace operating-system or application security controls.

## 19. Testing and Validation

| Component | Test | Result |
| --- | --- | --- |
| Debian | OS installation and boot | Successful |
| Wi-Fi | Persistent connection after reboot | Successful |
| SSH | Remote login from Windows | Successful |
| Tailscale | Remote access from mobile data | Successful |
| UFW | Firewall enabled and rules configured | Verified |
| Docker | Test container execution | Successful |
| AdGuard Home | DNS query logging | Successful |
| Samba | Windows file read/write | Successful |
| Samba | iPhone SMB access | Successful |
| Nextcloud | Manual photo upload | Successful |
| Nextcloud | Automatic upload of new photos | Configured |
| Netdata | Live resource monitoring | Successful |
| Uptime Kuma | Service monitoring | Successful |
| SSD monitoring | SMART information endpoint | Successful |
| Disk monitoring | Disk usage endpoint | Successful |
| Restic | Encrypted snapshot creation | Successful |
| Restic | File restoration and comparison | Successful |

The tests demonstrate that the core server services are operational. The Nextcloud initial camera-roll upload and full disaster-recovery restoration remain additional validation tasks.

## 20. Problems Encountered and Solutions

### 20.1 Persistent Wi-Fi Configuration

- **Problem:** Wireless connectivity needed to remain active after restarting the server.
- **Solution:** Configured using `wpa_supplicant` and an enabled systemd service.
- **Result:** The server successfully reconnected after reboot.

### 20.2 Remote Service Access

- **Problem:** The server needed to be accessible remotely without exposing services through router port forwarding.
- **Solution:** Tailscale was installed and configured on the server and client devices.
- **Result:** Remote access was successfully tested using mobile data.

### 20.3 Docker Container Access to Host Monitoring

- **Problem:** Uptime Kuma needed to access monitoring information provided by a Python service running directly on the Debian host.
- **Solution:** A custom endpoint was bound to the Docker bridge gateway and firewall rules were added to allow the monitoring container to reach it.
- **Result:** The HTTP monitors successfully retrieved host information.

### 20.4 CIFS Automount Detection

- **Problem:** The backup script initially detected the Windows backup mount as unavailable.
- **Cause:** The mount-point inspection returned both the systemd automount and the actual CIFS filesystem.
- **Solution:** The script was adjusted to inspect the final filesystem type returned by `findmnt`.
- **Result:** The script correctly identified the mounted CIFS storage and completed a backup.

### 20.5 Restic Cache Environment

- **Problem:** Restic displayed a warning that it could not locate its cache directory when executing the backup script.
- **Cause:** The systemd execution environment did not provide the expected `HOME` and cache environment variables.
- **Solution:** The script now explicitly defines:

  ```bash
  export HOME=/root
  export XDG_CACHE_HOME=/root/.cache
  ```

- **Result:** The script was updated and syntax-checked.

### 20.6 Windows SMB Authentication After Restart

- **Problem:** After restarting the Windows PC, File Explorer displayed an incorrect username or password message when accessing the Samba share.
- **Cause:** The mapped `Z:` drive remained in a disconnected state.
- **Solution:** The stale mapping was removed and the connection recreated:

  ```bat
  net use Z: /delete
  net use Z: \\192.168.100.5\Shared /user:fileshare *
  ```

- **Result:** The Windows network drive connected successfully again.

### 20.7 Nextcloud Automatic Photo Upload

- **Problem:** Existing photos in the iPhone camera roll were not automatically uploaded.
- **Cause:** The automatic-upload configuration was set to monitor newly taken photos.
- **Solution:** Existing photos can be uploaded separately through the mobile application, while automatic uploading remains enabled for new photos.
- **Result:** Manual upload was tested successfully. Full initial camera-roll upload remains a separate task.

## 21. Future Improvements

### 21.1 Backup Improvements

- Perform a full Nextcloud restoration test.
- Test recovery of Samba shared files.
- Verify database restoration independently.
- Monitor backup age and repository health.
- Maintain an additional backup copy on separate storage.

### 21.2 Security Improvements

- Review SSH and UFW rules periodically.
- Implement more detailed authentication logging.
- Review Docker container privileges.
- Add automated security auditing.
- Consider intrusion detection and log monitoring.

### 21.3 Monitoring Improvements

- Configure Uptime Kuma notifications.
- Add more detailed application health checks.
- Monitor available storage on the Windows backup drive.
- Add temperature warning thresholds.
- Track long-term performance trends.

### 21.4 Nextcloud Improvements

- Complete the initial iPhone camera-roll upload.
- Verify automatic uploading of both photos and videos.
- Test access from additional devices.
- Review storage and retention requirements.

### 21.5 Infrastructure Improvements

- Add a dedicated network storage device.
- Consider UPS protection.
- Implement more advanced network segmentation.
- Document a complete disaster-recovery procedure.
- Consider a separate test environment for future deployments.

## 22. Conclusion

This project successfully demonstrates the deployment and administration of a self-hosted Debian home server. The infrastructure combines multiple technologies to provide centralized storage, private cloud functionality, DNS filtering, secure remote administration, system monitoring, and encrypted backups.

The project also demonstrates practical Linux system administration skills, including:

- Linux installation and configuration
- Network administration
- Firewall management
- SSH security
- VPN-based remote access
- Docker container management
- DNS administration
- SMB network file sharing
- Application deployment
- System monitoring
- Backup automation
- Data restoration and verification

A particularly important achievement is the successful Restic restoration test, which confirms that the backup repository is readable and that stored data can be recovered.

Overall, the project provides practical experience in designing, deploying, securing, and maintaining a small self-hosted infrastructure.

## 23. Appendix: Useful Administration Commands

**System information**

```bash
cat /etc/os-release
hostnamectl
uptime
free -h
df -h
```

**Network**

```bash
ip addr
ip route
ping -c 4 192.168.100.1
tailscale status
```

**SSH**

```bash
sudo systemctl status ssh
```

**Firewall**

```bash
sudo ufw status verbose
sudo ufw status numbered
```

**Docker**

```bash
sudo docker ps
sudo docker ps -a
sudo docker compose ls
```

**Samba**

```bash
sudo systemctl status smbd
sudo testparm -s
```

**Monitoring**

```bash
sudo systemctl status netdata
sudo systemctl status disk-monitor
```

**Backup**

```bash
sudo systemctl status server-backup.timer
systemctl list-timers server-backup.timer
sudo cat /var/lib/server-monitor/backup-status.json

# List Restic snapshots
sudo restic -r /mnt/windows-backups/restic \
  --password-file /root/.restic-password snapshots
```

**SSD health**

```bash
sudo smartctl -a /dev/nvme0n1
```

