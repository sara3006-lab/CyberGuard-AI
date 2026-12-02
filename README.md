# CyberGuard-AI

**AI-Powered Security Monitoring and Automated Incident Response Platform**

## Overview

CyberGuard-AI is a cybersecurity platform designed to centralize security alerts, detect anomalous behaviors using Machine Learning, assess security risks, and automate incident response.

## Objectives

- Centralize security events from different sources.
- Detect anomalous behaviors using Isolation Forest.
- Calculate risk scores based on AI analysis and Wazuh severity.
- Automate incident response through Shuffle.
- Monitor alerts and response actions through a centralized dashboard.

## Architecture

The platform integrates:

- **Wazuh:** Security monitoring and alert management.
- **Suricata:** Network threat detection.
- **Isolation Forest:** Unsupervised anomaly detection.
- **FastAPI:** AI analysis API.
- **Shuffle:** SOAR workflow orchestration.
- **pfSense:** Firewall management and IP blocking.
- **Streamlit:** SOC monitoring dashboard.
- **SQLite:** Analysis and response history storage.

## AI Engine

The AI component uses Isolation Forest with:
- 200 estimators.
- Contamination parameter: 0.03.
- 13 input features.
- Training data: 146,797 Suricata baseline events.

## Incident Response Workflow

1. Wazuh generates and forwards a security alert.
2. Shuffle receives and normalizes the event.
3. FastAPI analyzes the event using the AI model.
4. The system calculates a risk score.
5. Shuffle orchestrates the appropriate response.
6. pfSense can receive a request to block the source IP.
7. Notifications and response history are generated.

## Technologies

Python, FastAPI, Scikit-learn, Streamlit, Wazuh, Suricata, Shuffle, pfSense, SQLite, EVE-NG.

