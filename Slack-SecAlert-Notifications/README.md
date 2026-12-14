## 🔔 Slack Security Alert Notifications - Wazuh & n8n Integration
## 🔍 What is Wazuh?
Wazuh is an open-source Security Information and Event Management (SIEM) and Extended Detection and Response (XDR) platform designed for threat detection, security monitoring, and incident response.

Wazuh provides key capabilities such as:

- Log analysis and security event correlation
- Intrusion detection
- File Integrity Monitoring (FIM)
- Vulnerability detection
- Security configuration assessment
- Automated threat detection and Active Response

## 💬 What is Slack?
Slack is a cloud-based communication and collaboration platform that enables teams to exchange messages, organize conversations into channels, and receive automated notifications from integrated applications.

Slack supports integrations through APIs, webhooks, and workflow automation platforms such as n8n.

In this Home Lab, Slack is integrated with Wazuh through n8n to:

- Receive automated security alert notifications
- Centralize security events in a dedicated Slack channel
- Provide visibility into endpoint security activities
- Receive notifications about file creation and deletion
- Monitor simulated malware detection events
- Support security monitoring and incident investigation

## 🤖 What is n8n?
n8n is a workflow automation platform that connects applications, services, and APIs to automate repetitive tasks with minimal coding.

In this project, n8n acts as the integration platform between Wazuh and Slack.

The workflow automatically:

- Executes every 1 minute using a Schedule Trigger
- Retrieves security alerts from Wazuh
- Processes and formats alert information
- Sends security notifications to Slack
- Records processed alerts for tracking
  
## 📁 What is File Integrity Monitoring (FIM)?
File Integrity Monitoring (FIM) is a security monitoring capability that detects changes to files and directories.

Wazuh FIM can monitor:

File creation
File modification
File deletion
File permission changes
File ownership changes
In this Home Lab, Wazuh FIM monitors a directory named testfolder on an Ubuntu endpoint.

Three test files are created and deleted to generate security events.

The detected activities are then forwarded to Slack through an automated n8n workflow.

## 🦠 What is EICAR?
EICAR (European Institute for Computer Antivirus Research) provides a standardized antivirus test file used to safely evaluate antivirus and endpoint security detection capabilities.

The EICAR test file is harmless and contains no actual malicious code.

However, antivirus and security solutions recognize its signature as a simulated threat.

In this project, EICAR is used to:

Simulate a malware detection event
Test Wazuh security monitoring
Generate security alerts
Validate automated threat response
Verify Slack security alert notifications

## 🎯 Project Focus
This project focuses on integrating Wazuh SIEM/XDR with Slack using n8n workflow automation to demonstrate automated security alert notifications.

The simulation is performed on an Ubuntu endpoint monitored by Wazuh.

Two security scenarios are demonstrated:

Scenario 1: File Integrity Monitoring (FIM)

Three test files are created and deleted inside a monitored directory named testfolder.

Wazuh detects the file creation and deletion activities and generates security alerts.

Scenario 2: EICAR Malware Detection Simulation

An EICAR antivirus test file is downloaded onto the Ubuntu endpoint.

Wazuh detects the simulated threat and generates security events associated with malware detection and automated threat removal.

The generated security alerts are retrieved by n8n through a scheduled workflow and delivered to a dedicated Slack channel.

The goal is to demonstrate how SIEM/XDR monitoring and workflow automation can improve security event visibility and reduce the need for continuous manual dashboard monitoring.

## 🌐 Lab Environment

Security Monitoring Platform: Wazuh SIEM/XDR
Monitored Endpoint: Ubuntu Linux
Wazuh Agent: ubuntuagent
Workflow Automation Platform: n8n
Communication Platform: Slack
Slack Channel: #wazuh-alerts
File Monitoring: Wazuh File Integrity Monitoring (FIM)
Monitored Directory: testfolder
Threat Simulation: EICAR Antivirus Test File
Automated Response: Wazuh Active Response
Workflow Trigger: Schedule Trigger
Automation Interval: Every 1 minute
Integration Method: HTTP Request / API
Alert Delivery: Slack Message Integration

## ⚔️ Security Simulation Overview
This project demonstrates how endpoint security events are detected by Wazuh and automatically delivered to Slack.

Security Monitoring Workflow:

- File creation and deletion activities are performed on the Ubuntu endpoint.
- Wazuh FIM detects the monitored file changes.
- Wazuh generates security alerts.
- An EICAR antivirus test file is downloaded to simulate malware detection.
- Wazuh detects the simulated threat and executes its configured Active Response.
- n8n executes the scheduled workflow every 1 minute.
- The HTTP Request node retrieves security alerts.
- JavaScript processing formats the retrieved alert data.
- The workflow sends security alert notifications to Slack.
- Processed alert information is recorded for tracking.
  
## 🧪 Lab Setup
The following components were configured:

- Installed and configured Wazuh SIEM/XDR
- Installed a Wazuh agent on the Ubuntu endpoint
- Enabled File Integrity Monitoring (FIM)
- Configured monitoring for the testfolder directory
- Enabled malware detection and Wazuh Active Response
- Installed and configured n8n workflow automation
- Integrated n8n with Wazuh using HTTP requests
- Configured a Schedule Trigger to execute every 1 minute
- Configured JavaScript processing for security alert data
- Integrated n8n with Slack
- Created a dedicated Slack channel named #wazuh-alerts
- Configured automated security alert notifications
- Configured workflow processing and alert tracking
  
## ⚡ Scenario 1: File Integrity Monitoring Simulation
The first simulation demonstrates Wazuh File Integrity Monitoring by creating and deleting files inside a monitored directory.

Step 1: Navigate to the Monitored Directory
On the Ubuntu endpoint, navigate to the directory monitored by Wazuh FIM.

cd /root/testfolder
Note: This example uses /root/testfolder. The actual directory must match the path configured in Wazuh FIM.

Step 2: Create Three Test Files
Execute the following command:

touch test1.txt test2.txt test3.txt
Command Explanation:

touch - Creates empty files if they do not already exist.
test1.txt - First test file.
test2.txt - Second test file.
test3.txt - Third test file.
Expected Security Behavior:

Three files are created inside the monitored directory.
Wazuh FIM detects the file creation activities.
Security events are generated for the monitored files.
Step 3: Delete the Three Test Files
Execute the following command:

rm test1.txt test2.txt test3.txt
Command Explanation:

rm - Removes the specified files.
The three test files are deleted from the monitored directory.
Expected Security Behavior:

Wazuh detects the file deletion activities.
File deletion events are recorded.
Security alerts are generated for the monitored changes.
The alerts become available for processing through n8n.

## 📊 File Integrity Monitoring Results
The simulation successfully demonstrated file activity monitoring on the Ubuntu endpoint.

Observed Results:

- ✅ Three test files created
- ✅ Wazuh detected file creation events
- ✅ Three test files deleted
- ✅ Wazuh detected file deletion events
- ✅ Security alerts generated
- ✅ n8n retrieved the security events
- ✅ Slack received automated security notifications
This demonstrates how File Integrity Monitoring can help identify changes to monitored files and directories.

## 🦠 Scenario 2: EICAR Malware Detection Simulation
The second simulation demonstrates how malware-related security events can be forwarded to Slack.

Step 1: Download the EICAR Test File
On the monitored Ubuntu endpoint, execute:

curl https://secure.eicar.org/eicar.com -o iecar
Command Explanation:

curl - Downloads content from a URL.
https://secure.eicar.org/eicar.com - Official EICAR test file download URL.
-o - Specifies the output filename.
iecar - Filename used in this simulation.
Step 2: Wazuh Threat Detection
After the EICAR test file is downloaded:

Wazuh monitors the endpoint.
The configured security detection identifies the test file.
Wazuh generates security alerts.
Wazuh Active Response executes the configured removal action.
The security events are recorded for investigation.

Step 3: Automated Slack Notification
The n8n workflow retrieves the generated security alerts during its scheduled execution.

The alert information is processed and delivered to the Slack channel.

Observed Results:

- ✅ EICAR test file downloaded
- ✅ Wazuh detected the simulated threat
- ✅ Security alerts generated
- ✅ Wazuh Active Response triggered
- ✅ Automated threat removal executed
- ✅ n8n processed the generated security alerts
- ✅ Slack received the security alert notifications
- 🔄 n8n Workflow Automation

The n8n workflow is responsible for retrieving Wazuh security alerts and automatically forwarding them to Slack.

Workflow Name: Wazuh_Slack_Alerts

## The workflow contains the following components:

1. Schedule Trigger
The Schedule Trigger automatically starts the workflow every 1 minute.

This eliminates the need to manually execute the workflow whenever new security events occur.

Configuration:

Trigger Type: Schedule Trigger
Execution Interval: Every 1 minute
Purpose: Automatically retrieve recent Wazuh security alerts

2. HTTP Request
The HTTP Request node retrieves security alert information from the configured Wazuh endpoint.

It connects n8n to the security monitoring environment through an API request.

Purpose:

Retrieve Wazuh security events
Collect alert information
Provide data for automated processing

3. Code in JavaScript
This node processes the retrieved alert information.

JavaScript is used to prepare the security events for subsequent workflow operations.

Purpose:

Process alert data
Extract relevant security information
Prepare alert information for Slack notifications

4. If Row Does Not Exist
This node checks whether the alert has already been recorded.

It supports alert tracking and helps prevent previously processed events from being repeatedly handled.

Purpose:

Identify previously recorded alerts
Filter duplicate alert records
Allow new alerts to continue through the workflow

5. Send a Message
This node sends the formatted security alert information to Slack.

The messages are delivered to the configured #wazuh-alerts channel.

Alert Information Includes:

Wazuh agent name
Alert severity level
Wazuh rule ID
Security event description
Alert timestamp
Source information

6. If
This conditional node evaluates the configured condition before the workflow proceeds.

It controls whether the processed event continues to the next step.

7. Insert Row
This node records the processed alert information.

The stored information supports tracking and helps the workflow identify alerts that have already been processed.

## 💬 Slack Security Alert Notifications
The Slack integration provides centralized visibility into Wazuh security events.

Instead of manually checking the Wazuh Dashboard, security alerts are automatically delivered to the dedicated Slack channel.

Slack Channel:

#wazuh-alerts

Example Security Alert Format:

🚨 WAZUH SECURITY ALERT

🖥️ Agent: ubuntuagent

⚠️ Rule Level: 7

🔎 Rule ID: 553

📋 Description: File deleted.

🕒 Timestamp: Alert event timestamp

Source: Wazuh SIEM via n8n

Automated with this n8n workflow

## 📊 Detection & Slack Notification Results
The demonstration successfully generated and delivered multiple Wazuh security alerts.

Observed Security Events:

1. File Integrity Monitoring Alerts

File creation events
File deletion events
Monitored directory activity

2. EICAR Detection Alerts

Simulated malware detection
Security event generation
Automated threat removal activity

3. Wazuh Active Response Alerts

Active Response execution
Automated remediation events

4. Additional Security Events

VirusTotal integration alerts
API rate-limit notifications
Example Wazuh Alerts Observed in Slack:

Rule ID 553: File deleted
Rule ID 657: Active Response execution
Rule ID 87101: VirusTotal public API rate limit reached
The Slack messages included security event details such as the agent name, rule level, rule ID, description, and timestamp.

## Automation Results:

- ✅ n8n workflow executed successfully
- ✅ Scheduled execution configured every 1 minute
- ✅ Wazuh security alerts retrieved
- ✅ Alert information processed
- ✅ Slack messages successfully delivered
- ✅ Processed alert information recorded
- ✅ Security event visibility improved
  
Note: The 1-minute schedule is a polling interval, not a guarantee of immediate alert delivery. Actual notification timing depends on workflow execution and API availability.

## 📸 Video and Evidence
The project include a recorded video demonstration covering:
Wazuh FIM, EICAR Detection & Automated Slack Security Alerts Demo

[![Watch the video](https://img.youtube.com/vi/DhaHcSTXG8c/0.jpg)](https://youtu.be/DhaHcSTXG8c)

1. File Integrity Monitoring Simulation

Creating test1.txt, test2.txt, and test3.txt
Deleting the three test files
Monitoring file activity through Wazuh FIM
2. EICAR Malware Detection Simulation

Downloading the EICAR antivirus test file
Generating Wazuh security alerts
Observing automated threat removal
3. n8n Workflow Automation

Schedule Trigger configuration
HTTP Request integration
JavaScript alert processing
Duplicate alert checking
Slack message delivery
Processed alert tracking
4. Slack Security Notifications

Receiving automated Wazuh alerts
Reviewing security event information
Monitoring file deletion alerts
Reviewing Active Response notifications
Observing successful workflow executions

## 📌 Key Learning Outcomes
Understanding Wazuh File Integrity Monitoring
Detecting file creation and deletion events
Simulating malware detection safely using EICAR
Understanding Wazuh Active Response
Integrating Wazuh with n8n
Configuring scheduled security automation
Retrieving security alerts through API requests
Processing security events using JavaScript
Integrating Slack with security monitoring platforms
Automating security alert notifications
Tracking processed security alerts
Understanding duplicate alert prevention
Improving security event visibility
Building practical SOC automation workflows

## ✅ Conclusion
This project demonstrates the successful integration of Wazuh SIEM/XDR, n8n workflow automation, and Slack for automated security alert notifications.

Through File Integrity Monitoring, three test files were created and deleted on an Ubuntu endpoint, allowing Wazuh to detect and record the activities.

The EICAR antivirus test file was also used to simulate malware detection and validate Wazuh security monitoring and automated threat response.

The n8n workflow was configured to execute every 1 minute, automatically retrieve security alerts, process the information, and deliver notifications to a dedicated Slack channel.

The demonstration successfully showed security alerts appearing in Slack, including file deletion events, Active Response execution, and additional security monitoring events.

Overall, this Home Lab demonstrates how SIEM/XDR monitoring can be integrated with workflow automation and collaboration platforms to improve security event visibility, reduce manual monitoring, and support Security Operations Center (SOC) activities.

🎥 Wazuh FIM, EICAR Detection & Automated Slack Security Alerts Demo
YOUR_SLACK_VIDEO_LINK
