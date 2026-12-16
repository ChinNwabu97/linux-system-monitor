# Environment Setup

## 1. Development Environment

This project is being developed in a virtualized Ubuntu environment using Oracle VirtualBox.

| Component | Configuration |
|---|---|
| Operating System | Ubuntu 26.04.1 LTS |
| Virtualization | Oracle VirtualBox |
| Architecture | x86-64 |
| Kernel | Linux 7.0.0-44-generic |
| Network Mode | NAT |
| Guest IP Address | 10.0.2.15 |
| SSH Server | OpenSSH Server |
| Version Control | Git 2.53.0 |

## 2. SSH Configuration

OpenSSH Server was installed to enable remote administration of the Ubuntu virtual machine.

Installation:

```bash
sudo apt install openssh-server
```

The SSH socket was verified using:

```bash
systemctl status ssh.socket --no-pager
```

The service was configured to listen on TCP port 22.

A successful local SSH connection was tested using:

```bash
ssh localhost
```

### VirtualBox Port Forwarding

A NAT port-forwarding rule was configured to allow the Windows host to connect to the Ubuntu guest.

| Setting | Value |
|---|---|
| Protocol | TCP |
| Host IP | 127.0.0.1 |
| Host Port | 2222 |
| Guest IP | 10.0.2.15 |
| Guest Port | 22 |

Remote connectivity was successfully tested from Windows using:

```bash
ssh -p 2222 username@127.0.0.1
```

Replace `username` with the Ubuntu account username.

## 3. Project Initialization

The project directory was created with the following structure:

```text
linux-system-monitor/
├── scripts/
├── logs/
├── reports/
├── config/
├── systemd/
└── docs/
```

Git was initialized locally, the default branch was renamed to `main`, and the initial project documentation and `.gitignore` were committed.

## 4. Troubleshooting: System Clock Synchronization

During initial setup, `sudo apt update` failed because the virtual machine's system clock was significantly behind the time reported by its configured NTP source.

Diagnostics included:

```bash
timedatectl
date
chronyc tracking
chronyc sources -v
```

Chrony was already installed and running. Its tracking output showed that the system clock was approximately 207,062 seconds behind the NTP reference.

The clock was corrected using:

```bash
sudo chronyc makestep
```

After synchronization, `sudo apt update` completed successfully.

**Lesson learned:** Accurate system time is important for package management, log analysis, event correlation, and security monitoring.
