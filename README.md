# Homelab SIEM: MikroTik Log Monitoring with Splunk

## Overview
This project documents my homelab SIEM setup using Splunk to collect and analyse MikroTik router syslog data.

## Objective
The goal was to improve visibility into network activity by forwarding router logs into Splunk and creating searches/dashboards for security-relevant events.

## Tools Used
- Splunk Enterprise
- MikroTik RouterOS
- Linux
- Proxmox
- Syslog
- Docker / LXC environment

## What I Built
- Configured MikroTik to forward syslog data to Splunk
- Verified logs were being received in Splunk
- Built searches to review router events
- Created a basic security dashboard for easier log analysis

## Security Relevance
This project helped me practise basic SIEM workflows including log collection, searching, dashboard creation and monitoring for unusual network behaviour.

## Screenshots

<img width="2438" height="929" alt="image" src="https://github.com/user-attachments/assets/be930157-35fb-42bb-9232-4f6eb3522e37" />


## What I Learned
- How syslog forwarding works
- How to search and filter logs in Splunk
- How to make router logs easier to review
- Why logging and monitoring matter for incident detection

## Future Improvements
- Add alerts for failed login attempts
- Add Pi-hole DNS logs
- Add more dashboards for firewall and authentication events
- Create a short incident response style write-up
