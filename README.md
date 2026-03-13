# SOC Brute Force Attack Detection using Splunk

## Overview
This project demonstrates how a Security Operations Center (SOC) analyst can detect brute force attacks using Splunk SIEM.

## Lab Setup
- Windows Server
- Splunk Enterprise
- Splunk Universal Forwarder

## Attack Simulation
Multiple failed login attempts were generated on Windows.

## Detection Method
Splunk query used:

1.top 10 limit
source="WinEventLog:*" host="WIN-H682UAR3S28" | top limit=10 EventCode

2.counting by source name
source="WinEventLog:*" host="WIN-H682UAR3S28" sourcetype="WinEventLog:Security" | stats count by SourceName

3.sorting by 1h time 
source="WinEventLog:*" host="WIN-H682UAR3S28" sourcetype="WinEventLog:Security" | timechart span=1h count

4. getting name from which acc and workstation we get attack from 
source="WinEventLog:*" host="WIN-H682UAR3S28" sourcetype="WinEventLog:Security" EventCode="4625" | stats count by Account_Name , Workstation_Name

## Result
Splunk successfully detected multiple failed login attempts indicating a brute force attack.

## Skills Demonstrated
- SIEM Monitoring
- Log Analysis
- SOC Investigation
- Threat Detection
