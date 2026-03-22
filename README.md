# LSTM-Based Threat Detection for Wazuh Alerts

## Overview

This project implements a **Bidirectional LSTM (BiLSTM)** deep learning model to detect malicious activities from Wazuh security alerts. The model analyzes sequences of security events to identify potential threats, helping SOC analysts prioritize suspicious activities.

## Purpose

The deep learning model serves as an **intelligent threat detection layer** that:

- **Identifies Attack Chains**: Detects sequences of events that indicate complex attacks
- **Reduces Alert Fatigue**: Prioritizes suspicious sequences over normal activities
- **Learns Patterns**: Understands temporal relationships between security events
- **Complements Rule-Based Detection**: Catches anomalies that static rules might miss

## Data Sources

The model processes Wazuh alerts generated from various log sources:

| Source | Description |
|--------|-------------|
| `/var/log/auth.log` | Authentication attempts, sudo usage, user logins |
| `/var/log/syslog` | System events and kernel messages |
| Linux Audit Framework | File permission changes, system calls |
| Process Monitoring | Command execution, process injection attempts |
| SSH Logs | Failed/successful connections, brute force attempts |
| PAM Logs | Session management, authentication failures |
| DPKG Logs | Package installations and updates |
| Netstat Monitoring | Port changes, network connections |

## 🧠 Deep Learning Integration

### Why Deep Learning?

Traditional rule-based detection (like Wazuh default rules) cannot:
- Detect novel attack patterns
- Understand sequential context of events
- Adapt to evolving threat landscapes

Deep learning addresses these gaps by:
- Learning complex patterns from historical data
- Understanding event sequences rather than isolated alerts
- Adapting through retraining with new data

### Attack Rules Detected

| Rule ID | Attack Type | MITRE ATT&CK |
|---------|-------------|--------------|
| 100110 | Privilege Escalation | T1548 |
| 100111 | Sudoers Modification | T1548.003 |
| 100190 | Process Injection | T1055 |
| 100160 | File Permission Change | T1222 |
| 5763 | SSH Brute Force | T1110 |
| 5551 | Multiple Failed Logins | T1110.001 |
| 2501/2502 | Authentication Failure | T1110 |
| 533 | Port Scanning | T1046 |
| 550 | Integrity Change | T1070 |

## 📈 Current Performance

| Metric | Value | Interpretation |
|--------|-------|----------------|
| Accuracy | 76.4% | 3 out of 4 predictions are correct |
| Precision | 75% | When predicting attack, 75% are true attacks |
| Recall | 2.6% | Only detects 2.6% of actual attacks |

## ⚠️ Limitations (Still Not Perfect)

1. **Low Recall**: Model misses 97.4% of attacks (high false negatives)
2. **Class Imbalance**: Normal events far outnumber attack events in training data
3. **Limited Attack Diversity**: Only 12 rule IDs labeled as malicious
4. **Context Limitations**: No user behavior profiling or time-based features
5. **Threshold Sensitivity**: Default threshold (0.33) may not be optimal

## 🚀 Quick Start

# Install dependencies
pip install torch numpy scikit-learn

Prepare data Place alerts.json in the same directory

# Run training
python lstm_detection.py

