# Splunk SIEM Lab: Log Forwarding and Alert Triage

**By:** Ayaan Sheikh
**Tools:** Splunk Enterprise, Splunk Universal Forwarder, SPL, Ubuntu Linux, Windows, VirtualBox

## Summary

I built a small SIEM pipeline at home. An Ubuntu virtual machine sends its logs to Splunk Enterprise on Windows, where I search them for suspicious activity and practice alert triage the way a Tier 1 SOC analyst would.

```
Ubuntu VM (Universal Forwarder)  -->  TCP 9997  -->  Splunk Enterprise on Windows
```

## Part 1: Getting the logs into Splunk

### 1. Install and start the forwarder on Ubuntu

```bash
sudo dpkg -i splunkforwarder-*.deb
cd /opt/splunkforwarder/bin
sudo ./splunk start --accept-license
```

![Forwarder running on Ubuntu](screenshots/Screenshot%202025-11-29%20224226.png)

### 2. Point it at the Splunk server

```bash
sudo ./splunk add forward-server 10.0.0.133:9997
```

![Forward server added](screenshots/Screenshot%202025-11-29%20224303.png)

I set `inputs.conf` to watch `/var/log/auth.log` and `/var/log/syslog`.

### 3. Confirm the connection

On Ubuntu, the Splunk server shows as an active forward:

```bash
sudo ./splunk list forward-server
```

![Active forward to the Splunk server](screenshots/Screenshot%202025-11-29%20223829.png)

On Windows, port 9997 is open and listening:

```cmd
netstat -ano | find "9997"
```

![Windows listening on port 9997](screenshots/Screenshot%202025-11-29%20224356.png)

### 4. Confirm the data is arriving

The search returned events from the Ubuntu host, `as2iq`, so the pipeline worked from end to end.

```spl
index=_internal | head 20
```

![Events from the Ubuntu host in Splunk](screenshots/Screenshot%202025-11-29%20224428.png)

## Part 2: Finding and triaging suspicious activity

### 1. Search for failed logins

This search counts failed logins by source and shows any source with more than five:

```spl
index=* sourcetype=linux_secure "Failed password"
| stats count by src_ip
| where count > 5
```

### 2. Triage the result

I generated suspicious activity on the Ubuntu host, found it with searches like the one above, and worked through it in four steps:

1. Identify what the alert is about.
2. Pull the context: source IP, account, and time.
3. Judge how serious it is.
4. Decide whether to escalate it or close it, and note why.

## What I learned

- Check each step of a pipeline separately. The forwarder, the port, and the search can each look fine while another one is broken.
- A failed login count means little by itself. The source, the account, and the timing decide whether it matters.

## Skills

Splunk, SPL, SIEM, log forwarding, alert triage, Linux, Windows, TCP/IP
