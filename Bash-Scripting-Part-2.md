# CIT 371: Linux System Administration

## Lab 04: Bash Scripting Part 2

---

## Overview

In this lab, I created a Bash script that provides a text-based menu for managing system services. The script allows users to start, stop, restart, enable, and check the status of services using `systemctl`. It also includes options to clear the screen and exit the script. The menu loops continuously, making it efficient for managing multiple services in one session.

---

## Author

**Name:** Cassandra Cox
**Email:** [[coxc34@mymail.nku.edu](mailto:coxc34@mymail.nku.edu)](mailto:coxc34@mymail.nku.edu)

---

## VM Snapshot

> Include your VM snapshot screenshot(s) here.

<img width="883" height="227" alt="image" src="https://github.com/user-attachments/assets/9d3237ce-7f10-4392-80cd-7dbe6cba6755" />

---

## Part 1: Systemctl Menu Script

### Objective

Create a Bash script that provides a menu for managing system services using `systemctl`.

---

### Menu Layout

```
-----SERVICE-SCRIPT-MENU-----
1. Start a service.
2. Stop a service.
3. Restart a service.
4. Enable a service.
5. Check a service’s status.
6. Clear screen.
7. Exit script.
```

---

### Step 1: Create the Script

```bash
cd /home/student
nano service_menu.sh
```

Paste the following into the file:

```bash
#!/bin/bash

while true; do
    echo "-----SERVICE-SCRIPT-MENU-----"
    echo "1. Start a service."
    echo "2. Stop a service."
    echo "3. Restart a service."
    echo "4. Enable a service."
    echo "5. Check a service’s status."
    echo "6. Clear screen."
    echo "7. Exit script."
    
    read -p "Please choose an option by entering its number (i.e., 1, 2): " choice

    case $choice in
        1)
            read -p "Enter the service name to start: " service
            systemctl start "$service"
            if [ $? -eq 0 ]; then
                echo "Service '$service' started successfully."
            else
                echo "Failed to start service '$service'."
            fi
            ;;
        2)
            read -p "Enter the service name to stop: " service
            systemctl stop "$service"
            if [ $? -eq 0 ]; then
                echo "Service '$service' stopped successfully."
            else
                echo "Failed to stop service '$service'."
            fi
            ;;
        3)
            read -p "Enter the service name to restart: " service
            systemctl restart "$service"
            if [ $? -eq 0 ]; then
                echo "Service '$service' restarted successfully."
            else
                echo "Failed to restart service '$service'."
            fi
            ;;
        4)
            read -p "Enter the service name to enable: " service
            systemctl enable "$service"
            if [ $? -eq 0 ]; then
                echo "Service '$service' enabled successfully."
            else
                echo "Failed to enable service '$service'."
            fi
            ;;
        5)
            read -p "Enter the service name to check status: " service
            systemctl status "$service"
            ;;
        6)
            clear
            ;;
        7)
            echo "Exiting script..."
            exit 0
            ;;
        *)
            echo "Invalid option. Please enter a number from 1 to 7."
            ;;
    esac
done
```

---

### Step 2: Make Script Executable

```bash
chmod +x service_menu.sh
```

---

### Step 3: Run the Script

```bash
sudo -i
cd /home/student
./service_menu.sh
```
<img width="547" height="182" alt="image" src="https://github.com/user-attachments/assets/cd6a9c0d-0e88-4fdf-b844-a92701fdc089" />

---

### Testing

Use the `cups` service (or another service) to test each option:

* Start service
* Stop service
* Restart service
* Enable service
* Check status

Ensure each option works correctly and displays success/failure messages.
<img width="546" height="42" alt="image" src="https://github.com/user-attachments/assets/bfa725c2-c026-47d6-9ca7-c9f1f8d06595" />

Option 1 ran successfully. 
<img width="540" height="87" alt="image" src="https://github.com/user-attachments/assets/9c4b4ceb-b3b9-4700-9bd9-da78eca11d14" />

Option 2 ran successfully.
<img width="533" height="58" alt="image" src="https://github.com/user-attachments/assets/53c6ca9b-28ae-4107-8645-2af0aa4814dc" />

Option 3 ran successfully.
<img width="540" height="87" alt="image" src="https://github.com/user-attachments/assets/1bff7e81-69be-4d30-891f-1b0522f665ea" />

Option 4 ran successfully.
<img width="545" height="281" alt="image" src="https://github.com/user-attachments/assets/bffecc3b-7c44-426a-98c8-4628654ff8f4" />

Option 5 ran successfully.

---

## Summary

In this lab, I:

* Created an interactive Bash menu script
* Used `systemctl` to manage services
* Implemented a loop with `while true`
* Used `case` statements for menu options
* Checked command success using exit codes (`$?`)