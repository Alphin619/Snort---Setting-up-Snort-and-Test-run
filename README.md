# 🐷 Snort - Installation & Basic Configuration

## 📌 <ins>Objective</ins>
The objective of this lab is to <ins>download, configure, and validate Snort</ins> as a network intrusion detection system (NIDS) by creating and testing a custom detection rule.

---

## 🧪 Lab Environment
- **Operating System:** Ubuntu 22.04 LTS  
- **IDS:** Snort  
- **Attack VM:** Kali Linux  

> ⚠️ If you encounter `Unable to locate package snort`, ensure you are using **Ubuntu 20.04 or 22.04 LTS**. 

Check OS version:  
`lsb_release -a`

# 🔧 <ins>System Preparation</ins>

### 1️⃣ Update System

`sudo apt-get update && sudo apt-get upgrade -y`  
Ensures the system is fully up to date before installing Snort.  
<img width="396" height="100" alt="Screenshot 2026-01-04 160112" src="https://github.com/user-attachments/assets/3b9789d9-2465-461a-aed9-bf3017b2290e" />

## 🐷 <ins>Install Snort</ins>

`sudo apt-get install snort -y`  
During installation, Snort will prompt for the local address range.  
<img width="579" height="225" alt="Screenshot 2026-01-04 161307" src="https://github.com/user-attachments/assets/32ff8f41-74e3-4bd7-8020-72ea95018798" />

To identify your IP address:  
`ip addr`  
<img width="464" height="94" alt="Screenshot 2026-01-05 170602" src="https://github.com/user-attachments/assets/37d57270-ee36-4e7d-a155-b4b13ae3e92f" />

Host IP: <ins>192.168.1.6</ins>

Network range entered:  
`192.168.1.0/24`

## 🌐 <ins>Enable Promiscuous Mode</ins>
Network interfaces normally only capture traffic addressed to them.  
Promiscuous mode allows Snort to see all traffic on the network.  

`sudo ip link set enp0s3 promisc on`

### 📝 <ins>Install Text Editor</ins>
I use vim, but for anyone following this repo can just use nano.  

`sudo apt-get install vim -y`

## ⚙️ <ins>Configure Snort</ins>

### 1️⃣ Edit Snort Configuration

`sudo vim /etc/snort/snort.conf`

In Step 1, set the HOME_NET variable:

ipvar HOME_NET 192.168.1.0/24  
<img width="375" height="115" alt="Screenshot 2026-01-05 170512" src="https://github.com/user-attachments/assets/d8bade06-68db-47b8-b825-92e19077d4fc" />

Save and exit.

## 🚨 <ins>Create a Custom Snort Rule</ins>

### 2️⃣ Edit Local Rules File

`sudo vim /etc/snort/rules/local.rules`

Add the following rule:  
`alert icmp any any -> $HOME_NET any (msg:"Ping Detected"; sid:100001; rev:1;)`  
<img width="365" height="143" alt="Screenshot 2026-01-05 155908" src="https://github.com/user-attachments/assets/7437e101-94be-4404-b03b-a4a2d6f0b0c9" />  
<img width="524" height="341" alt="Screenshot 2026-01-04 163531" src="https://github.com/user-attachments/assets/6833b1be-20b4-481c-8d49-e5de234d6ecd" />

<ins>Rule Explanation</ins>

- alert → Trigger an alert  
- icmp → Match ICMP traffic  
- any any → Any source IP and port  
- -> $HOME_NET any → Traffic destined for the home network  
- msg → Alert message  
- sid → Unique Snort rule ID  
- rev → Rule revision number  

<ins>This rule detects ICMP echo requests (ping) targeting the internal network.</ins>

Save and exit.

### ▶️ Run Snort

`sudo snort -q -l /var/log/snort -i enp0s3 -A console -c /etc/snort/snort.conf`

<ins>Command Breakdown</ins>  

- -q → Quiet mode  
- -l → Log directory  
- -i → Network interface  
- -A console → Display alerts in terminal  
- -c → Configuration file  

## 🧪 <ins>Validation Test</ins>

Launch a Kali Linux VM

Ping the Ubuntu machine: `ping 192.168.1.6`  
<img width="273" height="160" alt="Screenshot 2026-01-05 170321" src="https://github.com/user-attachments/assets/5724b70f-1c07-43d7-941b-24b01b00f158" />
 
Observe Snort output

## ✅ Snort successfully triggers:  

<ins>Ping Detected</ins>  
<img width="521" height="103" alt="Screenshot 2026-01-05 170337" src="https://github.com/user-attachments/assets/022ab749-bc42-4449-ad01-0985e07271ed" />

<ins>This confirms the custom rule is working as expected.</ins>

## 📝 <ins>Summary</ins>

This lab demonstrates the full lifecycle of deploying Snort:

- Installation and system preparation  
- Network interface configuration  
- Custom rule creation  
- Live traffic detection and validation  

> <ins>Snort provides real-time visibility into network activity and forms a foundational component of SOC-level intrusion detection.</ins>

