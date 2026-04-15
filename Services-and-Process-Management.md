# CIT 371: Linux System Administration

## Lab 02: Services and Process Management

---

## Overview

In this lab, I practiced managing processes and services on an Ubuntu server. I created and configured a `systemd` service for the Git daemon, enabled it to start on boot, and verified its status. I also identified a running SSH process and used the `kill` command to terminate it from another terminal.

---

## Author

**Name:** Cassandra Cox
**Email:** [[coxc34@mymail.nku.edu](mailto:coxc34@mymail.nku.edu)](mailto:coxc34@mymail.nku.edu)

---

## VM Snapshot

<img width="732" height="315" alt="ss1lab2" src="https://github.com/user-attachments/assets/56460f58-b6ac-414e-b93b-d0a1ffa7f555" />



---

## Key Concepts

### `ps` Command

The `ps` (process status) command is used to display information about currently running processes.

* Shows:

  * PID (Process ID)
  * User running the process
  * Memory usage
  * Command that started the process

* Example:

```bash
ps aux
```

This displays all active processes running on the system.

---

### `systemctl` Command

The `systemctl` command is used to control the `systemd` system and service manager.

Common uses:

* Start services
* Stop services
* Restart services
* Enable/disable services on boot

---

## Part 1: Service Management (systemctl)

### Stop the cups service

```bash
sudo systemctl stop cups
```

### Check service status

```bash
systemctl status cups
```

### Start the cups service

```bash
sudo systemctl start cups
```

### Check if the service is active

```bash
systemctl is-active cups
```

### Restart the service

```bash
sudo systemctl restart cups
```

### Enable service on boot

```bash
sudo systemctl enable cups
```

### Disable service on boot

```bash
sudo systemctl disable cups
```

---

## Part 2: Service Management (Daemon Creation)

### Step 1: Create required directory

```bash
sudo mkdir -p /srv/git
```

### Step 2: Locate Git

```bash
which git
```

Copy the output path.

---

### Step 3: Create systemd service file

```bash
sudo nano /etc/systemd/system/git-daemon.service
```

---

### Step 4: Configure the service file

* Use the example from Git documentation
* Make the following changes:

  * Update `ExecStart` with your Git path
  * Set:

    * `User=student`
    * `Group=student`

Save and exit:

* `Ctrl + X` → `Y` → `Enter`

---

### Step 5: Enable and start the daemon

```bash
sudo systemctl enable git-daemon
sudo systemctl start git-daemon
```

### Check status

```bash
systemctl status git-daemon
```

---

## Part 3: Process Management

### Step 1: Start SSH session

In Terminal 1:

```bash
ssh admin@192.168.1.11
```

---

### Step 2: Find the SSH process

In Terminal 2:

```bash
ps aux | grep ssh
```

---

### Step 3: Kill the process

```bash
kill <PID>
```

Replace `<PID>` with the process ID from the previous command.

This should terminate the SSH session in the first terminal.

---

## Summary

In this lab, I:

* Managed services using `systemctl`
* Created and configured a custom Git daemon
* Enabled services to run on boot
* Identified and terminated processes using `ps` and `kill`