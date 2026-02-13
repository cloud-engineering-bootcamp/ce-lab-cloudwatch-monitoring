# Lab Solution
# CloudWatch Monitoring Lab – EC2 Instance

## Overview
This lab demonstrates how to monitor an EC2 instance using AWS CloudWatch and receive email alerts when CPU usage exceeds a defined threshold.

Monitoring was implemented using:
- CloudWatch metrics and alarms
- Amazon SNS for notifications
- A stress test to validate the alarm

---

## Step-by-Step Process

### 1. SNS Topic Creation
An SNS topic was created to handle alert notifications.  
An email subscription was added and confirmed via email.

### 2. CloudWatch Alarm Configuration
A CloudWatch alarm was configured to monitor:
- Metric: CPUUtilization
- Threshold: Greater than 80%
- Period: 5 minutes
- Evaluation periods: 2 consecutive periods

When the threshold is breached, the alarm sends a notification via SNS.

### 3. Stress Testing the Instance
The EC2 instance was stress tested using the `stress` tool to artificially increase CPU usage and trigger the alarm.

### 4. Alarm Validation
The alarm transitioned from:
- OK → ALARM (during stress test)
- ALARM → OK (after stress test completed)

Email notifications were received successfully.

---

## Why Monitoring Is Important
Monitoring allows teams to:
- Detect performance issues early
- Prevent outages
- Automatically notify engineers of failures
- Improve reliability and uptime

Without monitoring, issues such as high CPU usage could go unnoticed and cause downtime.

---

## Alarm Threshold Explanation
The 80% CPU threshold was chosen because:
- Sustained CPU usage above 80% often indicates overload
- It allows early warning before performance degrades
- It is a commonly used best-practice threshold

Using two evaluation periods prevents false alarms caused by short CPU spikes.

---

## How SNS Notifications Work
Amazon SNS acts as a messaging service:
- CloudWatch publishes a message when the alarm state changes
- SNS delivers the message to subscribed endpoints (email)
- The user receives an alert in real time

---

## Metrics Analysis (Stress Test Observations)
During the stress test:
- CPU utilization increased rapidly
- The alarm triggered after sustained high usage
- Once the test stopped, CPU returned to normal levels
- The alarm returned to OK state

This confirms the monitoring setup is working correctly.

---

## Real-World Use Cases
CloudWatch alarms are commonly used for:
- Auto-scaling triggers
- Infrastructure health monitoring
- Cost control alerts
- Incident response and on-call alerting

This setup mirrors real-world production monitoring patterns.

---

## Conclusion
The lab successfully demonstrates end-to-end monitoring of an EC2 instance, including alerting and validation through stress testing.
