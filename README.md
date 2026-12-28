# Ethical Hacking: Deploying and Monitoring a Honeypot with Cowrie on Kali Linux

![Kali Linux](https://img.shields.io/badge/Platform-Kali%20Linux-557C94?logo=kalilinux&logoColor=white)
![Cowrie](https://img.shields.io/badge/Honeypot-Cowrie-blue)
![Docker](https://img.shields.io/badge/Container-Docker-2496ED?logo=docker&logoColor=white)
![Splunk](https://img.shields.io/badge/SIEM-Splunk-000000?logo=splunk&logoColor=white)
![Security](https://img.shields.io/badge/Focus-Defensive%20Security-success)

## 1. Project Overview

This project demonstrates how to deploy and monitor a **Cowrie SSH/Telnet honeypot** on Kali Linux using Docker and integrate its security events with **Splunk SIEM**.

A honeypot is a deliberately exposed system or service designed to attract and record suspicious activity. It helps security professionals understand attacker behavior, identify commonly attempted credentials, observe commands entered during sessions, and analyze attack patterns.

Cowrie is a medium-to-high-interaction SSH and Telnet honeypot. Its default shell mode emulates a Unix-like environment and records activity without providing access to a real operating system shell.

The project covers:

- Deploying Cowrie using Docker.
- Verifying SSH honeypot availability.
- Simulating authorized test connections.
- Monitoring authentication attempts and command activity.
- Analyzing structured JSON security events.
- Forwarding Cowrie events to Splunk through HTTP Event Collector (HEC).
- Creating security alerts and dashboards in Splunk.

> [!IMPORTANT]
> Run this project in an isolated lab environment. Do not expose a honeypot to the public internet or production network without a documented security design, network isolation, monitoring, and an incident-response plan. Never connect Cowrie's proxy mode to a production system for this exercise.

## 2. Project Objectives

1. Understand the purpose and operation of a honeypot.
2. Deploy Cowrie on Kali Linux using Docker.
3. Simulate SSH login attempts against the honeypot.
4. Inspect authentication and command-execution events.
5. Understand Cowrie's JSON logging mechanism.
6. Integrate Cowrie with Splunk using HTTP Event Collector.
7. Create alerts for repeated failed login attempts.
8. Build dashboards to visualize suspicious activity.

## 3. Lab Environment and Architecture

### 3.1 Lab Components

| Component | Description | Example |
|---|---|---|
| Attacker / Test Machine | Kali Linux used to generate controlled test activity | `192.168.1.100` |
| Honeypot | Cowrie running in a Docker container | `192.168.1.101` |
| SSH Port | Cowrie SSH listener | `2222/TCP` |
| Telnet Port | Optional Cowrie Telnet listener | `2223/TCP` |
| SIEM Platform | Splunk Enterprise or another supported Splunk deployment | `192.168.1.102` |
| HEC Port | Splunk HTTP Event Collector | `8088/TCP` |

**Note:** These IP addresses are examples. Replace them with addresses from your isolated lab. The simplest initial deployment can run Cowrie and the test SSH client on the same Kali machine.

### 3.2 Network Architecture

```mermaid
flowchart LR
    A["Kali Linux<br/>Test Client<br/>192.168.1.100"]
    B["Cowrie Honeypot<br/>Docker Container<br/>192.168.1.101:2222"]
    C["JSON Audit Logs<br/>cowrie.json"]
    D["Splunk SIEM<br/>192.168.1.102:8088"]
    E["Security Dashboard<br/>Alerts and Reports"]

    A -->|"Controlled SSH activity"| B
    B --> C
    C -->|"Cowrie Splunk Output / HEC"| D
    D --> E

    style A fill:#dbeafe,stroke:#2563eb,color:#111827
    style B fill:#dcfce7,stroke:#16a34a,color:#111827
    style C fill:#fef3c7,stroke:#d97706,color:#111827
    style D fill:#ede9fe,stroke:#7c3aed,color:#111827
    style E fill:#cffafe,stroke:#0891b2,color:#111827
```

### 3.3 Tools and Technologies

| Tool | Purpose |
|---|---|
| Kali Linux | Lab operating system and test client |
| Cowrie | SSH/Telnet honeypot |
| Docker | Container deployment and management |
| OpenSSH Client | Simulating SSH login attempts |
| jq | Reading and formatting JSON events |
| Splunk Enterprise | Centralized log analysis and SIEM |
| HTTP Event Collector | Receiving Cowrie events in Splunk |

## 4. Prerequisites

Before starting, ensure that you have:

- Basic knowledge of Linux commands.
- Basic understanding of SSH and Telnet.
- Familiarity with Docker containers.
- Basic knowledge of IP addressing and TCP ports.
- Access to a Kali Linux system.
- Internet connectivity for downloading the required Docker image.
- A Splunk instance for the SIEM integration exercises.

### 4.1 Network and Port Requirements

| Source | Destination | Port | Purpose |
|---|---|---:|---|
| Test client | Cowrie | 2222/TCP | SSH test connections |
| Test client | Cowrie | 2223/TCP | Optional Telnet test connections |
| Cowrie | Splunk | 8088/TCP | HEC event forwarding |
| Administrator | Splunk | 8000/TCP | Splunk Web interface |

Only permit the required traffic between the lab systems. Do not expose the Splunk management interface or HEC endpoint unnecessarily.

## 5. Project Implementation

### Task 1: Install and Configure Docker on Kali Linux

**Objective:** Install Docker and prepare Kali Linux to run Cowrie in a container.

**Execution environment:** Kali Linux terminal.

#### Step 1.1: Update the Package Repository

```bash
sudo apt update
```

#### Step 1.2: Install Docker

```bash
sudo apt install -y docker.io
```

#### Step 1.3: Start and Enable Docker

```bash
sudo systemctl enable docker --now
```

#### Step 1.4: Verify Docker Installation

```bash
docker --version
```

Check Docker service status:

```bash
sudo systemctl status docker
```

#### Step 1.5: Verify Docker Functionality

```bash
sudo docker run hello-world
```

**Expected Output:**

Docker should download and execute the test image and display a confirmation message indicating that the installation is working.

**Validation:**

```bash
sudo docker ps
```

The command should display the currently running containers. An empty list is normal if no containers are running yet.

Official reference: [Kali Linux – Installing Docker](https://www.kali.org/docs/containers/installing-docker-on-kali/).

---

### Task 2: Download and Deploy Cowrie

**Objective:** Download the official Cowrie Docker image and start the SSH honeypot.

**Execution environment:** Kali Linux terminal.

#### Step 2.1: Download the Cowrie Image

```bash
sudo docker pull cowrie/cowrie:latest
```

This downloads the Cowrie image from Docker Hub.

#### Step 2.2: Start the Cowrie Container

For the initial local lab, bind the SSH listener to the Kali loopback interface:

```bash
sudo docker run -d \
  --name cowrie \
  --restart unless-stopped \
  -p 127.0.0.1:2222:2222 \
  cowrie/cowrie:latest
```

**Command explanation:**

| Parameter | Description |
|---|---|
| `docker run` | Creates and starts a container |
| `-d` | Runs the container in the background |
| `--name cowrie` | Assigns the container name |
| `--restart unless-stopped` | Restarts the container unless manually stopped |
| `-p 127.0.0.1:2222:2222` | Maps the host's loopback port 2222 to Cowrie's SSH port |
| `cowrie/cowrie:latest` | Cowrie Docker image |

The loopback binding keeps this initial demonstration accessible only from the same host.

> [!WARNING]
> If you intend to test from a second lab machine, use a dedicated isolated network and an appropriately restricted host-interface binding instead of `127.0.0.1`. Do not simply expose the honeypot to every network interface.

#### Step 2.3: Verify the Container

```bash
sudo docker ps
```

**Expected Output:**

A running container named `cowrie` should appear in the list.

#### Step 2.4: Inspect Container Startup Logs

```bash
sudo docker logs cowrie
```

Look for startup messages indicating that Cowrie initialized successfully and is ready to accept SSH connections.

#### Step 2.5: Verify Port Mapping

```bash
sudo docker port cowrie
```

Expected mapping should include the host's TCP port `2222` mapped to the container's TCP port `2222`.

**Validation:**

```bash
sudo docker inspect cowrie
```

Check the container's status and port configuration.

**Expected Result:** Cowrie should be running and accessible through the configured local SSH port.

---

### Task 3: Verify the Honeypot Through an SSH Connection

**Objective:** Generate controlled SSH login attempts and observe Cowrie's response.

**Execution environment:** Kali Linux terminal.

#### Step 3.1: Connect to Cowrie

```bash
ssh root@127.0.0.1 -p 2222
```

If SSH displays a host authenticity prompt, review it and accept the test honeypot's host key.

#### Step 3.2: Enter a Test Password

When prompted, enter a disposable test password.

Do not use a real password or any password associated with a personal, organizational, or production account.

#### Step 3.3: Explore the Emulated Shell

If the login is accepted by the honeypot, try harmless commands:

```bash
whoami
hostname
uname -a
pwd
ls
id
```

**Expected Output:**

Cowrie should present an emulated shell environment and record the interaction. Its responses are simulated and do not represent a real Kali Linux or production operating system.

#### Step 3.4: Exit the Session

```bash
exit
```

**Validation:**

Inspect the container output:

```bash
sudo docker logs --tail 50 cowrie
```

You should be able to identify activity associated with the test connection.

> [!NOTE]
> Cowrie is designed to record attempted authentication and shell activity. Its emulated shell is not a real operating system shell, and a successful honeypot login does not mean a real system account was compromised.

---

### Task 4: Monitor Cowrie Logs

**Objective:** Identify authentication attempts, connection events, and command activity.

Cowrie produces different types of logs:

| Log | Purpose |
|---|---|
| `cowrie.json` | Structured audit events in JSON format |
| `cowrie.log` | Application and operational logging |
| `tty/` session data | Recorded terminal sessions for replay |
| `downloads/` | Files transferred to the honeypot through supported mechanisms |

#### Step 4.1: View Docker Logs

```bash
sudo docker logs cowrie
```

To monitor new container output continuously:

```bash
sudo docker logs -f cowrie
```

Press `Ctrl + C` to stop following the logs.

#### Step 4.2: Locate Cowrie's JSON Log

The Cowrie documentation identifies `var/log/cowrie/cowrie.json` as its structured audit log.

Locate the file inside the container rather than assuming that every Docker image uses the same working directory:

```bash
sudo docker exec cowrie sh -c 'find / -path "*/var/log/cowrie/cowrie.json" 2>/dev/null'
```

Use the returned path in the following steps. For example, if the result is `/cowrie/cowrie/var/log/cowrie/cowrie.json`, substitute that exact path.

#### Step 4.3: Inspect JSON Events

If `jq` is not installed:

```bash
sudo apt install -y jq
```

Display the JSON log:

```bash
sudo docker exec cowrie sh -c 'cat /path/to/cowrie.json' | jq '.'
```

Replace `/path/to/cowrie.json` with the actual path found in Step 4.2.

To display the most recent entries:

```bash
sudo docker exec cowrie sh -c 'tail -n 20 /path/to/cowrie.json' | jq '.'
```

#### Step 4.4: Filter Important Events

Find failed login events:

```bash
sudo docker exec cowrie sh -c 'grep "cowrie.login.failed" /path/to/cowrie.json'
```

Find successful honeypot login events:

```bash
sudo docker exec cowrie sh -c 'grep "cowrie.login.success" /path/to/cowrie.json'
```

Find command-input events:

```bash
sudo docker exec cowrie sh -c 'grep "cowrie.command.input" /path/to/cowrie.json'
```

**Expected Output:**

The JSON records should contain event information such as:

- Event identifier.
- Timestamp.
- Source IP address.
- Session identifier.
- Username.
- Authentication result.
- Command input, where applicable.

> [!CAUTION]
> Cowrie can record attempted passwords in authentication events. These values may contain real credentials accidentally submitted by visitors. Treat the logs as sensitive security data. Restrict access, protect backups, and redact credentials and personal information before sharing screenshots or publishing logs.

**Validation:** Confirm that the events generated during Task 3 appear in the JSON log.

---

### Task 5: Enable Telnet Monitoring (Optional)

**Objective:** Enable Cowrie's Telnet listener for an additional protocol-monitoring exercise.

Telnet support is disabled by default in the current Cowrie configuration. Publishing Docker port `2223` alone does not enable the service.

**Execution environment:** Cowrie container.

#### Step 5.1: Locate the Configuration File

```bash
sudo docker exec cowrie sh -c 'find / -name cowrie.cfg 2>/dev/null'
```

#### Step 5.2: Edit the Configuration

Enter the container:

```bash
sudo docker exec -it cowrie sh
```

Use an available editor to modify the discovered configuration file. If `nano` is unavailable, edit the file on the host and copy it back using `docker cp`.

Add or update:

```ini
[telnet]
enabled = true
listen_endpoints = tcp:2223:interface=0.0.0.0
```

Do not create duplicate configuration sections. Update the existing `[telnet]` section if one is present.

#### Step 5.3: Recreate the Container with the Telnet Port Published

Stop and remove the existing container:

```bash
sudo docker stop cowrie
sudo docker rm cowrie
```

Start it again with both ports published to loopback:

```bash
sudo docker run -d \
  --name cowrie \
  --restart unless-stopped \
  -p 127.0.0.1:2222:2222 \
  -p 127.0.0.1:2223:2223 \
  cowrie/cowrie:latest
```

**Important:** The example above recreates the container. Any configuration changes made only inside the previous container will be lost unless you preserved the configuration in a host-mounted directory or copied it into a reusable image. Reapply the Telnet configuration before testing.

#### Step 5.4: Test Telnet

Install a Telnet client if necessary:

```bash
sudo apt install -y telnet
```

Connect:

```bash
telnet 127.0.0.1 2223
```

**Expected Result:** If Telnet is enabled correctly, Cowrie should accept the connection and record the session.

**Validation:** Check the Cowrie JSON log for new Telnet-related events.

---

### Task 6: Configure Splunk HTTP Event Collector

**Objective:** Prepare Splunk to receive Cowrie security events through HTTP Event Collector (HEC).

**Execution environment:** Splunk Web interface.

#### Step 6.1: Access Splunk

Open the Splunk Web interface:

```text
http://<SPLUNK_IP>:8000
```

Replace `<SPLUNK_IP>` with the actual Splunk server address.

#### Step 6.2: Enable HTTP Event Collector

In Splunk Web:

1. Open **Settings**.
2. Navigate to **Data Inputs** or **Add Data**, depending on the Splunk version.
3. Select **HTTP Event Collector**.
4. Enable HEC if it is not already enabled.
5. Create a new HEC token.
6. Give the token a meaningful name, such as `Cowrie-HEC`.
7. Configure the token's permitted index and source type as required.
8. Keep **Indexer Acknowledgment disabled** for the standard Cowrie HEC integration.
9. Save the configuration.
10. Copy the generated HEC token securely.

For a dedicated `cowrie` index, create the index first and ensure the HEC token is allowed to write to it.

#### Step 6.3: Confirm HEC Connectivity

The standard Splunk Enterprise HEC endpoint is:

```text
https://<SPLUNK_IP>:8088/services/collector/event
```

Ensure that the Splunk server is reachable from the Cowrie host on TCP port `8088`.

Do not disable TLS certificate validation as a routine workaround. Use a trusted certificate or configure the appropriate certificate trust on the Cowrie system.

---

### Task 7: Configure Cowrie to Forward Logs to Splunk

**Objective:** Enable Cowrie's native Splunk output plugin.

Cowrie supports a dedicated Splunk output plugin. Its configuration uses `url` and `token` rather than the `http_event_collector` setting in the original example.

#### Step 7.1: Locate the Cowrie Configuration File

```bash
sudo docker exec cowrie sh -c 'find / -name cowrie.cfg 2>/dev/null'
```

#### Step 7.2: Edit the Configuration

Open a shell inside the container:

```bash
sudo docker exec -it cowrie sh
```

Edit the configuration file identified in Step 7.1.

Add or update the following section:

```ini
[output_splunk]
enabled = true
url = https://<SPLUNK_IP>:8088/services/collector/event
token = <SPLUNK_HEC_TOKEN>
sourcetype = cowrie
source = cowrie
index = cowrie
```

Replace:

- `<SPLUNK_IP>` with the Splunk server's IP address.
- `<SPLUNK_HEC_TOKEN>` with the token created in Splunk.
- `cowrie` as the index only if that index exists and is permitted for the HEC token.

If you use a different index, update the setting accordingly.

> [!WARNING]
> Protect the HEC token as a secret. Do not upload it to GitHub, include it in screenshots, or share it in publicly accessible configuration files.

#### Step 7.3: Apply the Configuration

For an initial lab deployment, restart the existing container:

```bash
sudo docker restart cowrie
```

This restarts the same container and retains changes made inside it. It does not preserve those changes if the container is later removed and recreated.

For a more permanent deployment, keep the Cowrie configuration and state in persistent host-mounted storage, following the current Cowrie Docker image's documented layout.

#### Step 7.4: Verify the Output Plugin

Inspect the Cowrie application log:

```bash
sudo docker logs --tail 100 cowrie
```

If necessary, inspect the Cowrie application log file:

```bash
sudo docker exec cowrie sh -c 'find / -path "*/var/log/cowrie/cowrie.log" 2>/dev/null'
```

Check for errors relating to the Splunk output plugin, authentication, network connectivity, or TLS certificates.

**Expected Result:** Cowrie should load the Splunk output plugin and send new events to the configured HEC endpoint.

---

### Task 8: Search Cowrie Events in Splunk

**Objective:** Confirm that Cowrie events are successfully indexed in Splunk.

**Execution environment:** Splunk Web → Search & Reporting.

#### Step 8.1: Search for Cowrie Events

```spl
index=cowrie sourcetype=cowrie
```

If you did not configure a dedicated index, use the index that your HEC token is configured to write to.

#### Step 8.2: Search for Failed Login Attempts

```spl
index=cowrie sourcetype=cowrie eventid="cowrie.login.failed"
```

#### Step 8.3: Search for Successful Honeypot Logins

```spl
index=cowrie sourcetype=cowrie eventid="cowrie.login.success"
```

#### Step 8.4: Search for Commands Entered

```spl
index=cowrie sourcetype=cowrie eventid="cowrie.command.input"
```

#### Step 8.5: Identify Source IP Addresses

```spl
index=cowrie sourcetype=cowrie eventid="cowrie.login.failed"
| stats count by src_ip
| sort - count
```

#### Step 8.6: Identify Commonly Attempted Usernames

```spl
index=cowrie sourcetype=cowrie eventid="cowrie.login.failed"
| stats count by username
| sort - count
```

**Expected Result:** Splunk should return Cowrie events and allow you to identify authentication attempts, usernames, source IPs, and recorded commands.

> [!NOTE]
> These searches assume the events are indexed with the `cowrie` sourcetype and that the relevant fields are extracted. If your data uses different metadata or field extraction, inspect a raw event and adjust the searches accordingly.

---

### Task 9: Create Custom Security Alerts in Splunk

**Objective:** Detect repeated failed login attempts and generate alerts for suspicious activity.

#### Step 9.1: Search for Repeated Failed Login Attempts

Use the following SPL query:

```spl
index=cowrie sourcetype=cowrie eventid="cowrie.login.failed"
| stats count AS failed_attempts by src_ip
| where failed_attempts > 5
```

#### Step 9.2: Configure a Time Window

To identify source IP addresses with more than five failed login attempts in the previous ten minutes:

```spl
index=cowrie sourcetype=cowrie eventid="cowrie.login.failed" earliest=-10m@m latest=now
| stats count AS failed_attempts by src_ip
| where failed_attempts > 5
```

#### Step 9.3: Save the Search as an Alert

1. Open Search & Reporting.
2. Run the SPL query.
3. Select **Save As → Alert**.
4. Enter a descriptive alert name, such as `Cowrie - Repeated Failed Login Attempts`.
5. Configure the alert to run on a schedule that checks the intended ten-minute window.
6. Select the trigger condition based on whether the search returns results.
7. Configure an available notification action, such as email or webhook, if supported by your Splunk deployment.
8. Save the alert.

**Suggested Alert Configuration:**

| Setting | Example |
|---|---|
| Alert Name | Cowrie - Repeated Failed Login Attempts |
| Search Window | Previous 10 minutes |
| Threshold | More than 5 failures |
| Trigger Condition | Number of results greater than 0 |
| Severity | Medium |
| Notification | Email or supported webhook |

**Expected Result:** Splunk should trigger the alert when a source IP exceeds the configured failed-login threshold during the selected time window.

> [!TIP]
> Use a scheduled search with an explicitly defined time window and an appropriate trigger condition. Avoid configuring overlapping schedules that repeatedly alert on the same events.

---

### Task 10: Create a Splunk Security Dashboard

**Objective:** Visualize honeypot activity and identify patterns in connection and authentication events.

#### Step 10.1: Create a Dashboard

1. Open Splunk Web.
2. Navigate to **Dashboards**.
3. Select **Create New Dashboard**.
4. Name the dashboard `Cowrie Honeypot Security Monitoring`.
5. Add panels using the SPL searches below.

#### Step 10.2: Total Failed Login Attempts

```spl
index=cowrie sourcetype=cowrie eventid="cowrie.login.failed"
| timechart span=5m count AS failed_logins
```

Recommended visualization: Line chart.

#### Step 10.3: Top Source IP Addresses

```spl
index=cowrie sourcetype=cowrie eventid="cowrie.login.failed"
| stats count AS attempts by src_ip
| sort - attempts
| head 10
```

Recommended visualization: Bar chart.

#### Step 10.4: Most Commonly Attempted Usernames

```spl
index=cowrie sourcetype=cowrie eventid="cowrie.login.failed"
| stats count AS attempts by username
| sort - attempts
| head 10
```

Recommended visualization: Column chart or table.

#### Step 10.5: Successful and Failed Login Activity

```spl
index=cowrie sourcetype=cowrie (eventid="cowrie.login.failed" OR eventid="cowrie.login.success")
| stats count by eventid
```

Recommended visualization: Pie chart or bar chart.

#### Step 10.6: Common Commands Entered

```spl
index=cowrie sourcetype=cowrie eventid="cowrie.command.input"
| stats count AS command_count by input
| sort - command_count
| head 15
```

Recommended visualization: Table.

#### Step 10.7: Activity Over Time

```spl
index=cowrie sourcetype=cowrie
| timechart span=10m count by eventid
```

Recommended visualization: Stacked column chart or line chart.

#### Suggested Dashboard Panels

| Panel | Purpose |
|---|---|
| Failed Login Attempts | Monitor authentication failures |
| Top Source IPs | Identify frequently connecting hosts |
| Common Usernames | Identify attempted account names |
| Login Success vs Failure | Compare authentication outcomes |
| Common Commands | Understand activity in emulated sessions |
| Event Activity Over Time | Identify changes in activity levels |

**Expected Result:** The dashboard should provide a centralized view of Cowrie activity, allowing security analysts to investigate connection patterns and suspicious behavior.

---

## 6. Understanding Cowrie Security Events

Cowrie records structured events that can be used for security analysis.

Some commonly useful event identifiers include:

| Event ID | Description |
|---|---|
| `cowrie.session.connect` | A client establishes a connection |
| `cowrie.login.failed` | A login attempt fails |
| `cowrie.login.success` | A login attempt succeeds within the honeypot |
| `cowrie.command.input` | A command is entered into the emulated shell |
| `cowrie.session.closed` | A session is closed |

The exact events available depend on the activity performed and the Cowrie version.

### 6.1 Important Fields for Investigation

| Field | Description |
|---|---|
| `eventid` | Type of event generated |
| `timestamp` | Time at which the event occurred |
| `src_ip` | Source IP address |
| `session` | Session identifier |
| `username` | Username submitted |
| `password` | Password submitted, when recorded |
| `input` | Command entered, when recorded |

### 6.2 Example Investigation Workflow

```mermaid
flowchart TD
    A["Cowrie Event Generated"] --> B["Inspect Event ID"]
    B --> C["Identify Source IP"]
    C --> D["Review Authentication Activity"]
    D --> E["Examine Session Commands"]
    E --> F["Correlate Events in Splunk"]
    F --> G["Generate Alert or Investigation Report"]

    style A fill:#dbeafe,stroke:#2563eb,color:#111827
    style G fill:#dcfce7,stroke:#16a34a,color:#111827
```

## 7. Troubleshooting

### Problem 1: Docker Service Is Not Running

Check the service:

```bash
sudo systemctl status docker
```

Start it:

```bash
sudo systemctl start docker
```

Enable it at boot:

```bash
sudo systemctl enable docker
```

### Problem 2: Cowrie Container Is Not Running

Check all containers:

```bash
sudo docker ps -a
```

Inspect container output:

```bash
sudo docker logs cowrie
```

Restart the container:

```bash
sudo docker restart cowrie
```

### Problem 3: SSH Connection Refused

Check whether the container is running:

```bash
sudo docker ps
```

Check port mapping:

```bash
sudo docker port cowrie
```

Test the local TCP port:

```bash
nc -vz 127.0.0.1 2222
```

Check for another service already using the port:

```bash
sudo ss -lntp | grep 2222
```

### Problem 4: JSON Logs Are Not Found

Locate the JSON log:

```bash
sudo docker exec cowrie sh -c 'find / -path "*/var/log/cowrie/cowrie.json" 2>/dev/null'
```

If the file is missing, inspect application startup logs:

```bash
sudo docker logs cowrie
```

Also verify that Cowrie initialized successfully and that the JSON output plugin is enabled.

### Problem 5: Telnet Connection Fails

Check that Telnet is enabled in `cowrie.cfg`:

```ini
[telnet]
enabled = true
```

Confirm that Docker publishes the port:

```bash
sudo docker port cowrie
```

Remember that port publication does not automatically enable the Telnet service inside Cowrie.

### Problem 6: Splunk Is Not Receiving Events

Check the following:

- Splunk HEC is enabled.
- The HEC token is correct.
- The HEC endpoint URL is correct.
- TCP port `8088` is reachable from the Cowrie host.
- The configured index exists.
- The token is permitted to write to the configured index.
- TLS certificate verification succeeds.
- The `[output_splunk]` plugin is enabled.
- Cowrie's application logs do not show output-plugin errors.

Check network connectivity:

```bash
nc -vz <SPLUNK_IP> 8088
```

Check Cowrie logs:

```bash
sudo docker logs --tail 100 cowrie
```

### Problem 7: Splunk Search Returns No Results

Check the time range in Splunk Search & Reporting.

Start with a broad search:

```spl
index=* sourcetype=cowrie
```

If no results appear, inspect the HEC token configuration, index permissions, and Cowrie application logs.

## 8. Security Best Practices

A honeypot is a security monitoring tool, but it also introduces operational and network risks.

Follow these practices:

1. **Network Isolation:** Deploy Cowrie in a dedicated lab network or isolated virtual machine.
2. **Least Privilege:** Avoid unnecessary privileges and permissions for the Docker workload.
3. **No Production Connectivity:** Do not connect the honeypot to production servers, internal databases, or sensitive infrastructure.
4. **Restrict Outbound Traffic:** Apply firewall rules to prevent unauthorized outbound connections.
5. **Protect SIEM Credentials:** Store HEC tokens securely and rotate them if exposed.
6. **Secure Log Storage:** Restrict access to Cowrie logs because they can contain submitted passwords and other sensitive data.
7. **Use TLS:** Protect communication between Cowrie and Splunk with trusted certificates.
8. **Patch Regularly:** Keep Kali Linux, Docker, Cowrie, and Splunk updated.
9. **Monitor Container Health:** Review container status, application logs, and resource consumption.
10. **Preserve Evidence:** Retain relevant logs securely and record investigation timestamps.

> [!CAUTION]
> Cowrie can record downloaded or uploaded files in its storage area. Treat collected files as untrusted. Do not execute, open, or transfer suspicious files to a production workstation. Analyze them only in a separate, appropriately isolated malware-analysis environment.

## 9. Cleanup and Lab Teardown

After completing the exercise, stop the honeypot:

```bash
sudo docker stop cowrie
```

Remove the container:

```bash
sudo docker rm cowrie
```

Confirm that it has been removed:

```bash
sudo docker ps -a
```

If you no longer need the downloaded image:

```bash
sudo docker rmi cowrie/cowrie:latest
```

Remove only the lab resources you created. Retain any logs or evidence required for your project report before deleting the relevant storage.

## 10. Learning Outcomes

After completing this project, you should understand:

- The purpose of honeypots in defensive security.
- How Cowrie emulates SSH and Telnet services.
- How to deploy a honeypot using Docker.
- How to generate controlled authentication and command activity.
- How Cowrie records security events in JSON format.
- How to investigate authentication attempts and session activity.
- How to forward events to Splunk using HEC.
- How to build SPL searches, alerts, and dashboards.
- How centralized monitoring supports security investigation and threat awareness.

## 11. Technical Corrections and Implementation Notes

The following corrections improve the accuracy and reproducibility of the original exercise:

| Original Item | Technical Correction |
|---|---|
| `docker.io` installation | Appropriate for Kali Linux; use `sudo apt install -y docker.io`. |
| Publishing both `2222` and `2223` | SSH is enabled by default; Telnet is disabled by default and must be enabled separately. |
| `http_event_collector` configuration key | Cowrie's Splunk output configuration uses `url` and `token`. |
| Editing configuration inside the container | Changes survive a container restart but are lost when that container is removed and recreated unless persisted. |
| `docker logs cowrie` as the only log source | Container output and Cowrie's structured JSON audit log are different sources. |
| Passwords in event logs | Authentication events can contain submitted passwords; logs must be protected and redacted before sharing. |
| More than five failures in ten minutes | The alert search must use a defined ten-minute time window and an appropriate scheduled trigger. |
| Splunk dashboard | Searches depend on the configured index, sourcetype, and available event fields. |

## 12. Additional Resources and Official Documentation

### Cowrie

- [Cowrie Official Documentation](https://docs.cowrie.org/en/stable/)
- [Cowrie GitHub Repository](https://github.com/cowrie/cowrie)
- [Cowrie Docker Image](https://hub.docker.com/r/cowrie/cowrie)
- [Cowrie Installation Guide](https://docs.cowrie.org/en/stable/INSTALL.html)
- [Cowrie Splunk Integration Guide](https://docs.cowrie.org/en/stable/splunk/README.html)

### Kali Linux and Docker

- [Kali Linux Documentation](https://www.kali.org/docs/)
- [Kali Linux – Installing Docker](https://www.kali.org/docs/containers/installing-docker-on-kali/)
- [Docker Documentation](https://docs.docker.com/)

### Splunk

- [Splunk Documentation](https://docs.splunk.com/)
- [Splunk HTTP Event Collector](https://help.splunk.com/en/data-management/collect-http-event-data)
- [Splunk Search Reference](https://docs.splunk.com/Documentation/Splunk/latest/SearchReference)
- [Splunk Dashboard Documentation](https://help.splunk.com/en/splunk-enterprise/create-dashboards-and-reports)

## 13. Project Summary

This project demonstrates the deployment of a Cowrie honeypot on Kali Linux and its integration with Splunk for centralized security monitoring.

Cowrie captures connection attempts, authentication activity, and commands entered into its emulated shell. By forwarding these events to Splunk, security analysts can search the collected information, identify repeated login attempts, create alerts, and visualize suspicious activity.

The exercise provides practical experience with honeypot deployment, Docker, log analysis, SIEM integration, and defensive security monitoring.

**The key takeaway:** A honeypot is not designed to prevent attacks directly. It provides valuable visibility into suspicious activity and helps security teams understand, investigate, and monitor potential threats.

---

*Disclaimer: This project is intended for authorized cybersecurity education, defensive monitoring, and isolated laboratory testing. Do not deploy or expose a honeypot on networks without appropriate authorization and security controls.*
