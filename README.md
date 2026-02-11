# Lab M2.06 - CloudWatch Monitoring and Alarms

**Repository:** [https://github.com/MaryaAhmadi/ce-lab-cloudwatch-monitoring.git/ce-lab-cloudwatch-monitoring](https://github.com/cloud-engineering-bootcamp/ce-lab-cloudwatch-monitoring)

**Activity Type:** Individual  
**Estimated Time:** 30-45 minutes

## Learning Objectives

- [ ] View and interpret CloudWatch metrics
- [ ] Create CloudWatch alarms
- [ ] Set up SNS notifications
- [ ] Install CloudWatch agent for custom metrics
- [ ] Monitor application health

## Your Task

Set up comprehensive monitoring for your EC2 instance:
1. Create CPU utilization alarm
2. Create StatusCheckFailed alarm
3. Set up email notifications
4. Stress test instance to trigger alarm
5. Document monitoring strategy

**Success:** Receive email when CPU exceeds threshold

## Step-by-Step Process

### 1. Create SNS Topic for Notifications
- Topic name: `ec2-alerts`
- ARN: `arn:aws:sns:us-east-1:202145728564:ec2-alerts`
- Email subscription: `maryamahmadi.apply@gmail.com`
- Subscription confirmed in email
- Purpose: Receive notifications when an alarm is triggered

### 2. Create CPU Utilization Alarm
- Metric: `CPUUtilization`
- Instance: `i-0f75c7fd2c3f4f7a9`
- Threshold: 80%
- Statistic: Average
- Period: 5 minutes
- Evaluation periods: 2
- Alarm actions: `ec2-alerts` SNS Topic
- Alarm name: `high-cpu-alarm`
- Purpose: Alert when CPU usage exceeds 80% to detect high load

### 3. Create StatusCheckFailed Alarm
- Metric: `StatusCheckFailed_System`
- Instance: `i-0f75c7fd2c3f4f7a9`
- Threshold: 0
- Statistic: Maximum
- Period: 1 minute
- Evaluation periods: 1
- Alarm actions: `ec2-alerts` SNS Topic
- Alarm name: `status-check-failed-alarm`
- Purpose: Detect EC2 instance system failures immediately

### 4. Stress Test CPU
- SSH to EC2 instance:
  ```bash
  ssh -i ~/Downloads/ce-lab-key.pem ec2-user@100.53.186.189

Install stress tool:
sudo dnf install -y stress


Run CPU stress test for 10 minutes:

stress --cpu 2 --timeout 600s



Observed alarm trigger and email notification

5. CloudWatch Metrics and Alarms

Verified CPU Utilization dashboard

Alarm triggered when CPU exceeded 80%

Alarm returned to OK after stress test ended

StatusCheckFailed alarm remained in OK state (no system failures during test)




1.Why Monitoring is Important:

Monitoring EC2 instances is critical to detect performance issues, prevent downtime, and optimize costs. CloudWatch alarms provide real-time alerts for CPU spikes, system failures, and other metrics, allowing immediate action.

2.Explanation of Alarm Thresholds:

CPU Alarm threshold = 80% to detect high load
StatusCheckFailed threshold = 0 to detect system failures immediately

3.SNS Notifications:

CloudWatch alarms send messages to the SNS topic, which then forwards notifications to all subscribers (email in this case).

4.Metrics Analysis:

During the stress test, CPU utilization reached near 100%. The high-cpu-alarm changed from INSUFFICIENT_DATA → ALARM → OK. Email notification was received successfully


