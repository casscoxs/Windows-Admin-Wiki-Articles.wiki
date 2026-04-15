# CIT 371: Linux System Administration

## Lab 01: Software Installation

---

## Introduction

In this lab, you will learn how to install software on Linux. You will first use a package manager, then you will install software manually.

---

## Part 0: Mandatory VM Snapshots

### Instructions

Before you begin this lab, if no **Day 1 snapshot** is present, you are required to take a snapshot of the following VM(s):

* Ubuntu Server

> ⚠️ You may skip this step if a Day 1 snapshot is already present.

Failure to create this snapshot and provide proof will result in a **15-point reduction** on your lab score. This policy helps prevent unnecessary VM replacement requests. Snapshots allow you to revert to a known good state if something breaks.

### Screenshot Requirements

* Take a screenshot of the snapshot(s) you created
* OR include the existing Day 1 snapshot
<img width="777" height="305" alt="image" src="https://github.com/user-attachments/assets/cb6313a4-a3f8-4912-91a4-155db92a05ae" />

---

## Part 1: Preparing Your Lab Environment

### Instructions

1. Sign into the **COI Proxmox cluster**

2. Turn on your **PfSense VM**

3. Wait a couple of minutes

4. Turn on your **Ubuntu Server**

5. Log in:

   * Username: `student`
   * Password: `Student371!`

6. Open the terminal and test internet connectivity:

```bash
ping 8.8.8.8
```

* Let it run for 4–5 transmissions
* Press `Ctrl + C` to stop

### Expected Result

* If successful → your VM has internet
* If not → make sure your **PfSense router is running**

---

## Part 2: Package Manager Method

### Instructions

Install the **tree** program using Ubuntu’s package manager.

> 💡 Hint: This can be done with a single command.

```bash
sudo apt install tree
```

After installation, run:

```bash
tree /home/student
```

### Notes

* If you see an error during installation, wait a few minutes
* Ubuntu may be running background updates

### Screenshot Requirements

* Capture the output of the `tree` command
* Try to fit it into one screenshot (adjust zoom if needed)
<img width="927" height="562" alt="image" src="https://github.com/user-attachments/assets/3fbf0942-90a9-4fe4-8d84-884219a97566" />

---

## Part 3: Manual Method

### Instructions

Manually install **Git from source** using the **Option 2 method** from Cherry Servers.

* Dependencies → installed using package manager
* Git → compiled manually

After installation, configure Git:

```bash
git config --global user.name "Your Name"
git config --global user.email "your_email@nku.edu"
```

---

## Troubleshooting

**Issue: Failed to fetch...**

```bash
sudo apt update
```

**Issue: `cd git-*` does not work**

```bash
ls
```

* Verify the directory exists
* Use **Tab completion**:

```bash
cd git<TAB>
```

---

## Screenshot Requirements

Run:

```bash
git config --list
```
<img width="927" height="580" alt="image" src="https://github.com/user-attachments/assets/f5f594a2-b390-4c78-865c-698fc8608598" />

Take a screenshot showing:

* Your name
* Your NKU email

---

## Submission Instructions

Submit a Word document that includes:

* Your name
* Your NKU email
* All required screenshots

> ❗ No wiki article is required for this lab submission.
