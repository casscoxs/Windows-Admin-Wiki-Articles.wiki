# CIT 371: Linux System Administration

## Lab 04: Bash Scripting Part 1

---

## Overview

In this lab, I created Bash scripts to automate system administration tasks. The first script allows administrators to create new users by prompting for required information. The second script lists files and directories in the current working directory, organizing them into separate groups.

---

## Author

**Name:** Cassandra Cox
**Email:** [[coxc34@mymail.nku.edu](mailto:coxc34@mymail.nku.edu)](mailto:coxc34@mymail.nku.edu)

---

## VM Snapshot

> Include your VM snapshot screenshot(s) here.

<img width="885" height="505" alt="image" src="https://github.com/user-attachments/assets/c30e8a90-0b24-4dca-b68a-aa154ee58b28" />

---

## Part 1: User Creation Script

### Objective

Create a Bash script that prompts for user information and creates a new user using the `adduser` command.

---

### Step 1: Create the Script

```bash
cd /home/student
nano create_user.sh
```

Paste the following into the file:

```bash
#!/bin/bash

# Prompt for user information
echo "Retrieving info to create a new user."

read -p "Please enter a login name: " login_name
read -p "Please enter the full name (GECOS): " full_name
read -p "Please enter the login shell (e.g., /bin/bash): " login_shell
read -p "Please enter the home directory path (e.g., /home/$login_name): " home_dir

echo "Creating user..."

# Create the user
sudo adduser --home "$home_dir" --shell "$login_shell" --gecos "$full_name" "$login_name"

echo "User account '$login_name' has been created successfully."
```
<img width="677" height="495" alt="image" src="https://github.com/user-attachments/assets/2b370b71-4e5c-4e78-bcd6-203571666bea" />
This script starts by printing a status message and then prompts the user for login information and stores them in
variables. The script then runs adduser with those variables to create an account, and then prints a confirmation
message.

---

### Step 2: Make Script Executable

```bash
chmod +x /home/student/create_user.sh
ls -l /home/student/create_user.sh
```

---

### Step 3: Run the Script as Root

```bash
sudo -i
cd /home/student
./create_user.sh
```

### Example Input

* Login name: `mcben1`
* Full name: `Ben McBen`
* Login shell: `/bin/bash`
* Home directory: `/home/mcben1`
* Password: `Student371!`
<img width="681" height="330" alt="image" src="https://github.com/user-attachments/assets/ccb1b239-a66b-4b4f-95d0-57f79d1272b1" />
<img width="312" height="87" alt="image" src="https://github.com/user-attachments/assets/3b7a1efa-3068-4202-8627-a830c7b02865" />/
---

## Part 2: Directory Contents Listing Script

### Objective

Create a script that lists all files and directories in the current working directory, grouped separately.

---

### Step 1: Create the Script

```bash
cd /home/student
nano lists_contents.sh
```

Paste the following:

```bash
#!/bin/bash

contents=$(ls)

echo "Files:"
for item in $contents; do
    if [ -f "$item" ]; then
        echo "    $item"
    fi
done

echo "Directories:"
for item in $contents; do
    if [ -d "$item" ]; then
        echo "    $item"
    fi
done
```
<img width="676" height="432" alt="image" src="https://github.com/user-attachments/assets/4e7d317a-00d4-45de-9f4c-42eb47547404" />

---

### Step 2: Make Script Executable

```bash
chmod +x lists_contents.sh
```

---

### Step 3: Create Test Environment

```bash
mkdir /home/student/test
cd /home/student/test
touch file1 file2
mkdir dir1 dir2
```

---

### Step 4: Run the Script

```bash
/home/student/lists_contents.sh
```
<img width="496" height="125" alt="image" src="https://github.com/user-attachments/assets/0495db3b-15b9-4894-aae0-a26e6485f256" />

---

### Expected Output Format

```
Files:
    file1
    file2
Directories:
    dir1
    dir2
```

---

## Summary

In this lab, I:

* Created a Bash script to automate user creation
* Used variables and user input in scripts
* Built a script to organize and display directory contents
* Practiced making scripts executable and running them in Linux