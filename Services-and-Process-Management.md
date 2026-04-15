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
<img width="886" height="47" alt="image" src="https://github.com/user-attachments/assets/5cbb2433-1183-483d-82c0-0c6f980bef11" />

### Check service status

```bash
systemctl status cups
```
<img width="885" height="381" alt="image" src="https://github.com/user-attachments/assets/31fa71f4-84da-48a3-9407-b7f044f2a7e5" />

### Start the cups service

```bash
sudo systemctl start cups
```
<img width="727" height="25" alt="image" src="https://github.com/user-attachments/assets/5456df02-2399-497b-b77c-eddff6c4b54f" />

### Check if the service is active

```bash
systemctl is-active cups
```
<img width="886" height="38" alt="image" src="https://github.com/user-attachments/assets/28ccb833-6eff-41b5-8d6f-bf9899a4b87e" />

### Restart the service

```bash
sudo systemctl restart cups
```
<img width="832" height="26" alt="image" src="https://github.com/user-attachments/assets/34d09e7e-abab-425f-9d25-a0af776745b3" />

### Enable service on boot

```bash
sudo systemctl enable cups
```
<img width="887" height="87" alt="image" src="https://github.com/user-attachments/assets/dace1c44-a6ef-45f1-813b-62d332f2fa4e" />

### Disable service on boot

```bash
sudo systemctl disable cups
```
<img width="886" height="173" alt="image" src="https://github.com/user-attachments/assets/fe3f370b-3820-4d69-a71c-1e6091af6325" />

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
<img width="890" height="528" alt="image" src="https://github.com/user-attachments/assets/0db77ac8-da75-4da1-8ddf-7030e3da82f9" />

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
<img width="888" height="200" alt="image" src="https://github.com/user-attachments/assets/c64be662-0777-4bd3-8e17-6dd6774873d3" />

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
<img width="887" height="80" alt="image" src="https://github.com/user-attachments/assets/b2e874a3-6384-4622-a67e-ec1210511742" />

---

## Summary

In this lab, I:

* Managed services using `systemctl`
* Created and configured a custom Git daemon
* Enabled services to run on boot
* Identified and terminated processes using `ps` and `kill`