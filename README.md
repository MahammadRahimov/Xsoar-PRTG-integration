# Xsoar-PRTG-integration
Use the PRTG Network Monitor integration to retrieve real-time monitoring data, including sensor alerts, statuses, and performance metrics. Query the PRTG API endpoints to track critical infrastructure health, detect downtime or warning conditions, and trigger automated responses in your SOAR workflows

## PRTG Integration for Cortex XSOAR: Overview and Capabilities

This integration connects Cortex XSOAR with the PRTG Network Monitor API to automate network monitoring and incident management. It authenticates using a username and passhash, enabling secure access to PRTG’s data.
The core functionality retrieves alerts about sensors that are either “down” (offline or failed) or in a “warning” state (potential issues). When new alerts are detected, the integration creates incidents in Cortex XSOAR with key details such as sensor name, device name, alert message, and severity level. This allows security teams to quickly identify and respond to network problems.

To prevent duplicate incidents, the integration tracks which alerts have already been fetched. It also detects when previously problematic sensors recover, ensuring the tracked alert list stays up-to-date.Users can manage alert exclusions by specifying sensors or devices to ignore for certain alert categories and messages. Commands are available to add, list, remove, or reset these exclusions, providing customizable alert filtering. Additional commands include retrieving detailed device information from PRTG and testing the integration connection to verify credentials and API access.

The integration also supports resetting the alert fetch state to clear previously fetched alerts and re-fetch all current alerts—useful for troubleshooting or after configuration changes. Built-in error handling manages common issues such as invalid credentials, access denial, or incorrect API endpoints, providing clear feedback for easier maintenance. This integration streamlines network health monitoring by automatically syncing PRTG alerts with Cortex XSOAR incidents, improving response times and operational visibility.
