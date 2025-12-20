# VirtualBox Snort IDS Home Lab (Ubuntu + Kali)

This project is a small SOC-style home lab that uses **Snort IDS** on Ubuntu to monitor and detect attacks in a virtual network built with VirtualBox. The lab simulates a simple environment with an Ubuntu Snort sensor and a Kali attacker to demonstrate end‑to‑end detection of reconnaissance and basic attacks.

The goal is to showcase practical skills in IDS deployment, rule writing, and network lab design relevant to SOC analyst roles.

---

## Lab Architecture

The lab runs in VirtualBox with two VMs:

- **Ubuntu Server – Snort Sensor**
  - Runs Snort 2 in NIDS mode.
  - Two network adapters:
    - **Adapter 1:** NAT (for internet access).
    - **Adapter 2:** Host‑only network (e.g. `vboxnet0`, subnet `192.168.56.0/24`).
  - Snort listens on the **host‑only interface** to see traffic from Kali.

- **Kali Linux – Attacker**
  - Same adapter setup: NAT + Host‑only.
  - Used to generate reconnaissance and attack traffic (ping sweeps, Nmap scans, HTTP requests) against the Ubuntu sensor and other IPs in the lab subnet.

Traffic over the `192.168.56.0/24` host‑only network is monitored by Snort on Ubuntu.

---

## Snort Configuration

Snort is installed via `apt` on the Ubuntu VM and tuned for the VirtualBox lab network.

### Key snort.conf settings

Important parts of `/etc/snort/snort.conf` (see `configs/snort.conf` in this repo):

Lab network (VirtualBox host-only)
ipvar HOME_NET 192.168.56.0/24
ipvar EXTERNAL_NET !$HOME_NET

Rule paths
var RULE_PATH /etc/snort/rules

Include local custom rules
include $RULE_PATH/local.rules

Fast alert logging
output alert_fast: alert

text

With this configuration, alerts are logged in fast format to:

/var/log/snort/snort.alert.fast

text

(on this Ubuntu build, the filename is `snort.alert.fast` rather than just `alert`).

### Snort run command

Snort is typically run on the **host‑only interface** (e.g. `enp0s8`) with:

sudo snort -A console -q -k none
-c /etc/snort/snort.conf
-i <hostonly_iface>
-l /var/log/snort

text

- `-A console` – show alerts in the terminal.  
- `-q` – quiet startup output.  
- `-k none` – mitigates checksum offload issues in virtual environments.  
- `-i <hostonly_iface>` – host‑only interface bound to `192.168.56.0/24` (e.g. `enp0s8`).  
- `-l /var/log/snort` – log directory for `snort.alert.fast` and `snort.log.*` files.

---

## Custom Rules

Custom detection rules are stored in `configs/local.rules` and loaded via:

include $RULE_PATH/local.rules

text

Example rules:

Detect ICMP ping to lab network
alert icmp any any -> $HOME_NET any (
msg:"ICMP ping to HOME_NET";
sid:1000001; rev:1;
)

Detect possible Nmap SYN scan against lab hosts
alert tcp any any -> $HOME_NET any (
flags:S;
msg:"Possible SYN scan detected";
sid:1000002; rev:1;
)

Detect HTTP requests to port 80 in the lab (e.g. simple web server on Ubuntu)
alert tcp any any -> $HOME_NET 80 (
msg:"HTTP request to lab web server";
sid:1000003; rev:1;
)

text

These rules detect:

- **ICMP reconnaissance** from Kali to any host in the lab network.  
- **TCP SYN scans** (e.g. `nmap -sS`) against the host‑only subnet.  
- **HTTP requests** to port 80 on lab hosts (for example, a Python `http.server` on Ubuntu).

---

## How to Reproduce the Lab

### 1. VirtualBox networking

For **both VMs** (Ubuntu and Kali):

1. In VirtualBox Manager → **Settings → Network**:
   - **Adapter 1:**
     - Enable Network Adapter
     - Attached to: **NAT** (for internet).
   - **Adapter 2:**
     - Enable Network Adapter
     - Attached to: **Host‑only Adapter** (e.g. `vboxnet0`).

2. Boot both VMs and confirm they each have a host‑only IP in the same subnet, e.g.:

- Ubuntu: `192.168.56.101`  
- Kali: `192.168.56.102`  

Use `ip a` on both systems to verify host‑only addresses on the second interface.

### 2. Install Snort on Ubuntu

On the **Ubuntu** VM:

sudo apt-get update
sudo apt-get install snort -y

text

During installation, set `HOME_NET` to the host‑only subnet, e.g.:

192.168.56.0/24

text

Verify Snort is installed:

snort -V

text

### 3. Configure Snort

On Ubuntu:

1. Copy the provided configs from this repo (or manually mirror them):

From the repo root on Ubuntu
sudo cp configs/snort.conf /etc/snort/snort.conf
sudo cp configs/local.rules /etc/snort/rules/local.rules

text

2. Check the host‑only interface name:

ip a

text

Find the interface with `192.168.56.x` (often `enp0s8`).

3. Test the configuration:

sudo snort -T -c /etc/snort/snort.conf -i <hostonly_iface>

text

You should see: **“Snort successfully validated the configuration”** and a count of rules loaded.

### 4. Run Snort and generate traffic from Kali

Run Snort on Ubuntu:

sudo snort -A console -q -k none
-c /etc/snort/snort.conf
-i <hostonly_iface>
-l /var/log/snort

text

From **Kali** (replace IPs with your actual host‑only addresses):

ICMP reconnaissance
ping 192.168.56.101 # Ubuntu Snort sensor

SYN scan of the lab subnet
nmap -sS 192.168.56.0/24

Optional: start a simple HTTP server on Ubuntu and hit it from Kali
On Ubuntu:
sudo python3 -m http.server 80
On Kali:
curl http://192.168.56.101/

text

On Ubuntu, you should see alerts appear in the Snort console. After generating traffic, view the alert log:

sudo tail -n 20 /var/log/snort/snort.alert.fast

text

You should see entries with your custom SIDs (e.g. `1000001`, `1000002`, `1000003`) and the corresponding messages.

---

## Evidence (Screenshots / Logs)

The `docs/` directory (optional) can include:

- `lab-diagram.png` – diagram of Ubuntu (Snort) and Kali on VirtualBox with NAT + Host‑only networking.  
- `snort-console.png` – screenshot of Snort console output showing ICMP and SYN scan alerts.  
- `snort-alert-fast.png` – screenshot of `tail /var/log/snort/snort.alert.fast` showing timestamps, SIDs, messages, and IP/port information.

These demonstrate end‑to‑end detection: traffic from Kali → Snort on Ubuntu → alerts logged and available for analysis.

---

## Skills Demonstrated

- Designing and implementing a **two‑VM security lab** with VirtualBox networking (NAT for internet, Host‑only for monitored lab traffic).  
- Deploying and tuning **Snort IDS** on Linux (HOME_NET, interfaces, output plugins, logging).  
- Writing and validating **custom Snort rules** for reconnaissance (ICMP, Nmap scans) and basic HTTP behavior.  
- Performing **attack simulation** with Kali and validating detections via Snort console output and alert logs, building a foundation for future SIEM/SOC integrations.
