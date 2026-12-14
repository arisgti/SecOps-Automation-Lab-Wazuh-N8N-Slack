## 🤖 n8n AI Agent Integration

## 🔍 What is Wazuh?

Wazuh is an open-source Security Information and Event Management (SIEM) and Extended Detection and Response (XDR) platform designed for threat detection, security monitoring, and incident response.


## 🤖 What is n8n?

n8n is a workflow automation platform that allows users to connect applications, services, APIs, and AI models to automate tasks with minimal coding.

It supports AI agents, webhooks, HTTP requests, and integrations with external systems.

In this Home Lab, n8n is integrated with Wazuh to:

- Retrieve security alerts using natural language
- Automate security alert retrieval through API requests
- Analyze security events using an AI Agent
- Generate AI-assisted investigation recommendations
- Map security alerts to the MITRE ATT&CK framework
- Reduce manual effort during security investigations
  
## 🦠 What is EICAR?
EICAR (European Institute for Computer Antivirus Research) provides a standardized antivirus test file designed to safely evaluate antivirus and endpoint security detection capabilities.

The EICAR test file is harmless and contains no actual malicious code. However, antivirus and security solutions recognize its signature as a simulated threat.

This allows security professionals to test detection and response mechanisms without using real malware.

In this Home Lab, EICAR is used to:
- Simulate a malware detection event
- Test Wazuh security monitoring
- Validate automated threat removal
- Generate security alerts for investigation
- Test AI-assisted security alert analysis
  
## 🎯 Project Focus

This project focuses on integrating Wazuh SIEM/XDR with an n8n AI Agent to demonstrate automated threat detection, active response, and AI-assisted security investigation.

The simulation involves downloading an EICAR antivirus test file onto an Ubuntu endpoint monitored by Wazuh.

Once the simulated threat is detected, Wazuh generates a security alert and executes a configured Active Response action to automatically remove the detected file.

The generated security events are then investigated through an n8n AI Agent using natural language prompts.

The AI Agent is used to:

- Retrieve the most recent Wazuh security alert
- Analyze and summarize the detected security event
- Provide investigation and remediation recommendations
- Suggest MITRE ATT&CK mappings for the security alert
- The goal is to demonstrate how SIEM/XDR technology, automated threat response, and AI-assisted investigation can work together to improve Security Operations Center (SOC) workflows.

## 🌐 Lab Environment
- Security Monitoring Platform: Wazuh SIEM/XDR
- Monitored Endpoint: Ubuntu Linux
- Workflow Automation Platform: n8n
- AI Integration: n8n AI Agent
- AI Model: Google Gemini
- AI Agent Memory: Simple Memory
- Security Alert Retrieval: HTTP Request / API Integration
- Threat Simulation: EICAR Antivirus Test File
- Automated Remediation: Wazuh Active Response
- Threat Classification Framework: MITRE ATT&CK

## ⚔️ Security Simulation Overview
The simulation demonstrates how Wazuh detects a suspicious file and performs an automated response.

In this lab:

- An EICAR antivirus test file is downloaded onto an Ubuntu endpoint.
- Wazuh monitors the endpoint for suspicious file activity.
- The EICAR test file triggers the configured security detection mechanism.
- Wazuh generates a security alert.
- Wazuh Active Response automatically removes the detected file.
- The security event is recorded in Wazuh for investigation.
- The n8n AI Agent retrieves the most recent security alert.
- Google Gemini assists in interpreting the security event.
- The AI Agent provides investigation recommendations and suggests MITRE ATT&CK mappings.
- 
## 🧪 Lab Setup
The following components were configured:

- Installed and configured Wazuh SIEM/XDR
- Installed a Wazuh agent on the Ubuntu endpoint
- Configured security monitoring and malware detection
- Enabled Wazuh Active Response for automated file removal
- Installed and configured n8n workflow automation
- Created an AI Agent workflow in n8n
- Integrated Google Gemini as the AI language model
- Configured Simple Memory for conversational context
- Configured an HTTP Request tool for retrieving Wazuh alerts
- Enabled the n8n Chat interface for natural language interaction

## ⚡ EICAR Malware Detection Simulation

The simulation begins by downloading the EICAR antivirus test file onto the monitored Ubuntu endpoint.

EICAR Download Command:

curl https://secure.eicar.org/eicar.com -o iecar
Command Explanation:

curl - Downloads content from a specified URL.
https://secure.eicar.org/eicar.com - Official EICAR antivirus test file download URL.
-o - Specifies the output filename.
iecar - The local filename used to save the downloaded test file.
Note: The filename iecar is intentionally used in this simulation. The official test file is named eicar.com.

Expected Security Behavior:

- The EICAR test file is downloaded to the Ubuntu endpoint.
- The configured security monitoring detects the test file.
- Wazuh generates a security alert.
- Wazuh Active Response executes the configured removal action.
- The detected file is automatically deleted.
- The detection and response events are recorded for investigation.
- This demonstrates automated detection and response without requiring manual file removal.

## 📊 Wazuh Detection & Active Response Results

During the simulation, Wazuh successfully generated security events associated with the EICAR test file.

Observed Results:

- ✅ EICAR test file downloaded onto the Ubuntu endpoint
- ✅ Wazuh detected the simulated threat
- ✅ Security alert generated in the Wazuh Dashboard
- ✅ Wazuh Active Response triggered
- ✅ Detected file automatically removed
- ✅ Security events recorded for investigation
- ✅ Alert information available for AI-assisted analysis
The automated removal demonstrates how Wazuh Active Response can help contain detected threats by executing predefined remediation actions.

## 🔄 n8n AI Agent Integration

The second part of the project demonstrates how n8n integrates with Wazuh to retrieve and analyze security alerts using an AI Agent.

Instead of manually navigating through multiple security events, the user can interact with the AI Agent through natural language prompts.

n8n Workflow Components:

1. When Chat Message Received
This node acts as the workflow trigger.

It receives natural language messages entered through the n8n Chat interface.

Example:

"Give me the most recent alert"

The message is forwarded to the AI Agent for processing.

2. AI Agent
The AI Agent acts as the central component of the workflow.

It interprets user requests and determines how to process them using the connected AI model and tools.

Its functions include:

Understanding natural language requests
Retrieving security information
Analyzing Wazuh security alerts
Generating investigation summaries
Providing recommended investigation steps
Suggesting MITRE ATT&CK mappings

3. Google Gemini Chat Model
Google Gemini provides the language model capabilities used by the AI Agent.

It helps interpret security information and generate human-readable responses.

The AI model assists with:

Security event interpretation
Alert summarization
Investigation recommendations
Threat classification
MITRE ATT&CK analysis

4. Simple Memory
The Simple Memory node maintains conversational context within the chat session.

This allows the AI Agent to understand follow-up questions related to previously retrieved security alerts.

For example:

First prompt: "Give me the most recent alert"

Follow-up prompt: "Map it to MITRE ATT&CK"

The AI Agent can use the previous conversation context to understand which alert is being referenced.

5. HTTP Request
The HTTP Request tool connects the AI Agent workflow to the configured Wazuh alert retrieval endpoint.

It allows the AI Agent to request security event information from Wazuh through an API integration.

The retrieved alert data is then passed to the AI Agent for interpretation and analysis.


## 💬 AI Agent Chat Simulation

The video demonstrates how natural language prompts can be used to investigate Wazuh security alerts.

🔎 Prompt 1: Retrieve the Most Recent Alert
User Prompt:

"Give me the most recent alert"

AI Agent Process:

- The chat trigger receives the request.
- The AI Agent interprets the prompt.
- The HTTP Request tool retrieves alert information from Wazuh.
- Google Gemini processes the retrieved security event.
- The AI Agent generates a human-readable response.
- 
## Demonstrated Output:

The AI Agent retrieved a recent Wazuh security event associated with the configured automated threat removal response.

The output included information such as:

- Alert timestamp
- Endpoint information
- Wazuh rule ID
- Alert severity
- Security event description
- Active Response information
- Investigation recommendations
- The retrieved alert showed that Wazuh had executed its configured automated remediation action.

## 🛡️ Prompt 2: MITRE ATT&CK Mapping
User Prompt:

"Map it to MITRE ATT&CK"

AI Agent Process:

- The AI Agent receives the follow-up prompt.
- Simple Memory provides conversational context.
- The AI Agent references the previously retrieved alert.
- Google Gemini analyzes the security event.
- The AI Agent suggests relevant MITRE ATT&CK mappings.
  
Purpose:

MITRE ATT&CK is a knowledge base of adversary tactics and techniques based on real-world observations.

Mapping security alerts to MITRE ATT&CK can help security analysts:

- Understand potential attacker behavior
- Identify relevant tactics and techniques
- Categorize security events
- Support threat hunting
- Improve incident investigation
- Important: AI-generated MITRE ATT&CK mappings require validation against the actual security event. An EICAR test-file detection does not, by itself, prove that a real adversary technique occurred.

## 📸 Screenshots, Video & Evidence
The project includes a video demonstration covering:

1. EICAR Threat Simulation

Downloading the EICAR test file on Ubuntu
Monitoring the security event in Wazuh
Observing the automated removal of the detected file

2. Wazuh Detection & Active Response

Security alert generation
Detection and remediation events
Automated threat removal

3. n8n AI Agent Workflow

Chat trigger configuration
AI Agent integration
Google Gemini Chat Model
Simple Memory
HTTP Request tool

4. AI-Assisted Security Investigation

Retrieving the most recent Wazuh alert
Reviewing AI-generated security event summaries
Requesting MITRE ATT&CK mapping
Reviewing investigation recommendations

## 📌 Key Learning Outcomes
Understanding SIEM/XDR security monitoring
Simulating malware detection safely using EICAR
Configuring Wazuh Active Response
Automating threat removal
Integrating Wazuh with n8n
Building AI Agent workflows
Connecting Google Gemini to security automation
Retrieving security alerts through API integration
Performing natural language security investigations
Understanding conversational memory in AI workflows
Exploring MITRE ATT&CK mapping
Understanding the role of AI in Security Operations Centers

## - ✅ Conclusion
This project demonstrates the practical integration of Wazuh SIEM/XDR, n8n workflow automation, and Google Gemini AI to enhance security monitoring and investigation.

Using the EICAR antivirus test file, the lab successfully simulated a malware detection event on an Ubuntu endpoint.

Wazuh detected the simulated threat, generated security alerts, and automatically removed the detected file through its configured Active Response mechanism.

The integration with n8n extended the project by enabling natural language interaction with security alert information.

Through the AI Agent Chat interface, security events could be retrieved, summarized, and analyzed without manually searching through the Wazuh Dashboard.

The demonstration also explored AI-assisted MITRE ATT&CK mapping to support security event classification and investigation.

Overall, this Home Lab demonstrates how traditional SIEM/XDR capabilities can be combined with AI Agents and workflow automation to support more efficient security monitoring, threat investigation, and incident response.

## 🎥 EICAR Detection, Wazuh Active Response & n8n AI Agent Demo


[![Watch the video](https://img.youtube.com/vi/ySwrItnbhDc/hqdefault.jpg)](https://youtu.be/ySwrItnbhDc)



