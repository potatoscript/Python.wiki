# **🔐 Cybersecurity with Python – A Complete Guide 🔒**

In today's world, cybersecurity is critical to protect systems, networks, and sensitive data. Python offers a wide range of tools and libraries that can help automate tasks for testing, securing, and defending against cyber threats. This guide will walk you through using Python for cybersecurity tasks, from basic security analysis to penetration testing.

---

## **📌 1. Setting Up Python for Cybersecurity**

### **✅ Step 1: Install Required Libraries**
To start working with Python in cybersecurity, you need to install some key libraries:

```sh
pip install requests beautifulsoup4 scapy paramiko cryptography
```

Here’s what these libraries do:
- `requests`: Useful for making HTTP requests to test websites or APIs.
- `beautifulsoup4`: Helps in web scraping and analyzing websites for vulnerabilities.
- `scapy`: Used for network analysis, sending packets, and penetration testing.
- `paramiko`: Allows SSH connections for remote access.
- `cryptography`: Useful for encryption and securing data.

---

## **📌 2. Web Scraping for Security Testing** (Using `BeautifulSoup`)

Web scraping can help in identifying sensitive data on public websites and detecting vulnerabilities like open APIs.

### **✅ Step 1: Scrape a Website for Security Testing**
```python
import requests
from bs4 import BeautifulSoup

# Target Website URL
url = "https://example.com"
response = requests.get(url)

# Parse the content
soup = BeautifulSoup(response.content, 'html.parser')

# Find all links on the page
links = soup.find_all('a')

for link in links:
    print(link.get('href'))
```
✔ **Use this to identify open directories or external links that might be vulnerable.**

---

## **📌 3. Network Packet Analysis** (Using `Scapy`)

Scapy is a powerful Python library used for network packet manipulation and analysis. You can use it to capture network packets, analyze protocols, and identify suspicious activity.

### **✅ Step 1: Capture Network Packets**
```python
from scapy.all import sniff

# Function to print packet summary
def packet_callback(packet):
    print(packet.summary())

# Capture 10 packets from the network
sniff(prn=packet_callback, count=10)
```
✔ **This helps in identifying potential threats in network traffic.**

---

## **📌 4. Port Scanning & Vulnerability Detection** (Using `Scapy`)

Port scanning is the process of identifying open ports on a target system, which is useful for penetration testing.

### **✅ Step 1: Port Scanner**
```python
from scapy.all import sr1, IP, TCP

# Function to scan ports
def scan_port(target_ip, port):
    packet = IP(dst=target_ip) / TCP(dport=port, flags="S")
    response = sr1(packet, timeout=1, verbose=0)
    if response:
        if response.haslayer(TCP) and response.getlayer(TCP).flags == 0x12:
            print(f"Port {port} is OPEN")
        else:
            print(f"Port {port} is CLOSED")
    else:
        print(f"Port {port} is FILTERED")

# Scan the first 100 ports of a target IP
target = "192.168.1.1"
for port in range(1, 101):
    scan_port(target, port)
```
✔ **Helps detect open ports that could be potential entry points for an attacker.**

---

## **📌 5. SSH Access & Remote Execution** (Using `Paramiko`)

SSH (Secure Shell) is a common protocol used to access remote systems securely. Python’s `paramiko` library can be used to automate SSH connections and execute commands remotely.

### **✅ Step 1: SSH into a Remote System**
```python
import paramiko

# Set up SSH client
client = paramiko.SSHClient()
client.set_missing_host_key_policy(paramiko.AutoAddPolicy())

# Connect to the remote server
client.connect('hostname_or_ip', username='your_username', password='your_password')

# Run a command on the remote server
stdin, stdout, stderr = client.exec_command('ls')

# Print command output
print(stdout.read().decode())

# Close SSH connection
client.close()
```
✔ **You can use this to remotely manage servers or conduct ethical hacking tests.**

---

## **📌 6. Encrypting Data** (Using `cryptography`)

Encryption is crucial for securing sensitive data. The `cryptography` library in Python allows you to encrypt and decrypt messages or files securely.

### **✅ Step 1: Encrypt and Decrypt Messages**
```python
from cryptography.fernet import Fernet

# Generate a key for encryption
key = Fernet.generate_key()

# Create a cipher object using the key
cipher_suite = Fernet(key)

# Encrypt a message
message = "Sensitive Data"
encrypted_message = cipher_suite.encrypt(message.encode())

# Decrypt the message
decrypted_message = cipher_suite.decrypt(encrypted_message).decode()

print("Encrypted:", encrypted_message)
print("Decrypted:", decrypted_message)
```
✔ **This can be used to securely store and transmit sensitive information.**

---

## **📌 7. Password Cracking (Brute Force Attack)**

In penetration testing, a brute force attack is used to crack passwords by trying every possible combination. This technique should be used only for ethical hacking purposes.

### **✅ Step 1: Simple Brute Force Example**
```python
import itertools
import string

def brute_force(password):
    characters = string.ascii_lowercase + string.digits
    for attempt in itertools.product(characters, repeat=len(password)):
        guess = ''.join(attempt)
        print(f"Trying: {guess}")
        if guess == password:
            print(f"Password found: {guess}")
            break

# Example password to crack
password = "abc123"
brute_force(password)
```
✔ **This helps in testing the strength of password policies on a system.**

---

## **📌 8. Ethical Hacking & Penetration Testing**

Ethical hacking involves testing systems for vulnerabilities and ensuring they are secure. Python can help automate the tools and processes used during penetration testing, such as scanning networks, testing applications, and analyzing vulnerabilities.

### **✅ Step 1: Use Nmap for Penetration Testing**
You can automate penetration testing tasks with `nmap`, a powerful network scanning tool that can be used in Python through `python-nmap`.

```sh
pip install python-nmap
```

```python
import nmap

# Create an object for nmap
nm = nmap.PortScanner()

# Scan a host for open ports
nm.scan('192.168.1.1', '22-443')

# Print the scan results
print(nm.all_hosts())
```
✔ **You can use this to scan for vulnerabilities in a network.**

---

## **📌 9. Web Application Security Testing** (Using `OWASP ZAP`)

OWASP ZAP (Zed Attack Proxy) is an open-source security testing tool for web applications. You can interact with OWASP ZAP programmatically using Python to automate security testing.

### **✅ Step 1: Install ZAP and Use with Python**
```sh
pip install python-owasp-zap-v2.4
```

```python
from zapv2 import ZAPv2

zap = ZAPv2()

# Start the spider (crawling) on a target website
zap.spider.scan(url='http://example.com')

# Get the alerts (potential vulnerabilities)
alerts = zap.core.alerts(baseurl='http://example.com', start=0, count=10)
for alert in alerts:
    print(alert)
```
✔ **This allows you to automate security testing for web applications.**
