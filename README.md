# Cisco IOSv Network Automation with Paramiko

This project demonstrates how to use Python and the **Paramiko** library to establish secure SSH connections to Cisco IOSv enterprise network devices. It serves as a foundational script for executing remote commands, verifying device reachability, and gathering system telemetry automatically.

## 🚀 Features

* **Automated SSH Connectivity:** Eliminates manual terminal emulation configuration for routine network health checks.
* **Dynamic Connection Verification:** Uses Paramiko's transport layer status checking (`get_transport().is_active()`) to ensure reliable socket states.
* **Lab Validated:** Fully tested and proven against a virtual Cisco IOSv image running inside an isolated advanced network emulation environment.

---

## 🛠️ Environment & Prerequisites

### Development Environment

* **Language:** Python 3.x
* **Libraries:** `paramiko`
* **IDE:** Visual Studio Code (VS Code)

### Target Device (Cisco IOSv)

* **IP Address:** `192.168.1.24`
* **Port:** `22` (Standard SSH)
* **SSH Version:** 2.0 Enabled
* **Key Exchange (KEX):** Diffie-Hellman Group 14 & Group 1 (SHA-1)
* **Encryption Algorithms:** AES-128, AES-192, AES-256 CTR

---

## 📸 Lab Verification & Evidence

To prove functionality, the script's behavior was fully verified against the running configuration of a live lab node (`R1`).
<img width="1240" height="904" alt="Script to test connection" src="https://github.com/user-attachments/assets/7b58a9e2-648d-4dd4-b006-78ce4ec835da" />

### 1. Device Network Status & SSH Availability

Before executing the script, basic network reachability and local SSH server health were verified on the Cisco router.

* **Ping Test:** Confirming complete ICMP reachability from the local management host machine to the router interface.
<img width="1666" height="639" alt="Ping the device" src="https://github.com/user-attachments/assets/e2e54c3c-0c93-48b4-b6c9-bfd95779fda7" />

* **SSH Status:** `show ip ssh` confirms Version 2.0 is listening, and `show ip int brief` verifies `GigabitEthernet0/0` is handling the target IP natively.
<img width="1419" height="476" alt="SSH to Device" src="https://github.com/user-attachments/assets/1158f95b-0d50-4508-a39a-ab7ea90c911f" />


### 2. Manual Configuration Verification (PuTTY Control)

A manual SSH session via PuTTY was initiated using a keyboard-interactive local `admin` profile to establish a reliable baseline for credentials, banner rendering, and active VTY line assignment (`vty 0`).
<img width="1867" height="575" alt="Login local account" src="https://github.com/user-attachments/assets/12de6779-99ee-4cda-a204-4621e6cb179e" />


### 3. Automated Script Execution

The Python script bypasses the manual GUI overhead, successfully logging in, validating the active transport layer context, and closing the stream cleanly.

---

## 💻 Code Breakdown

```python
import paramiko

# 1. Instantiate the SSH Client Object
ssh_client = paramiko.SSHClient()

# 2. Configure Host Key Policy for Lab Environments 
# (Automatically adds unknown remote host keys)
ssh_client.set_missing_host_key_policy(paramiko.AutoAddPolicy())

print('Connecting to 192.168.1.24')

# 3. Establish the Secure Shell Tunnel
ssh_client.connect(
    hostname='192.168.1.24', 
    port=22, 
    username='admin', 
    password='P@ssw0rd',  # Note: Use environment variables/Vaults for production environments
    look_for_keys=False, 
    allow_agent=False
)

# 4. Verify Active Transport Connection Layer
print(ssh_client.get_transport().is_active())

# 5. Safe Tear-Down of the Connection
print('Closing connection')
ssh_client.close()

```

---

## 📈 Next Milestones

* [ ] **Secure Credential Management:** Replace plaintext strings with Python `os.environ` variables or a `.env` configuration lookup parser.
* [ ] **Command Execution Engine:** Implement `.exec_command()` processing loops to fetch device statistics like `show ip route` or `show interface status`.
* [ ] **Error Handling:** Add robust `try-except` blocks to smoothly capture `paramiko.AuthenticationException` and `socket.error` events during network disruptions.

---
