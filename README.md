# XSOAR-PRTG Integration

Use the PRTG Network Monitor integration to retrieve real-time monitoring data, including sensor alerts, statuses, and performance metrics. Query the PRTG API endpoints to track critical infrastructure health, detect downtime or warning conditions, and trigger automated responses in your SOAR workflows.

<!-- Images side by side with caption -->
<div align="center" style="display: flex; justify-content: center; gap: 2rem; flex-wrap: wrap; margin-bottom: 1rem;">
  <figure style="flex: 1; max-width: 300px;">
    <img src="https://searchvectorlogo.com/wp-content/uploads/2021/03/prtg-network-monitor-logo-vector.png" alt="PRTG Logo" style="width: 100%; height: auto; border-radius: 8px;" />
    <figcaption><strong>Device Overview</strong></figcaption>
  </figure>
  <figure style="flex: 1; max-width: 300px;">
    <img src="https://i0.wp.com/slashnext.com/wp-content/uploads/2020/11/Cortex_XSoar_logos_RGB-Vertical.png" alt="Cortex XSOAR Logo" style="width: 100%; height: auto; border-radius: 8px;" />
    <figcaption><strong>Sensor Status</strong></figcaption>
  </figure>
</div>

## PRTG Integration for Cortex XSOAR: Overview and Capabilities

This integration connects Cortex XSOAR with the PRTG Network Monitor API to automate network monitoring and incident management. It authenticates using a username and passhash, enabling secure access to PRTG’s data.

The core functionality retrieves alerts about sensors that are either **“down”** or in a **“warning”** state (potential issues). When new alerts are detected, the integration creates incidents in Cortex XSOAR with key details such as sensor name, device name, alert message, and severity level. This allows security teams to quickly identify and respond to network problems.

To prevent duplicate incidents, the integration tracks which alerts have already been fetched. It also detects when previously problematic sensors recover, ensuring the tracked alert list stays up-to-date.

Users can manage alert exclusions by specifying sensors or devices to ignore for certain alert categories and messages. Commands are available to add, list, remove, or reset these exclusions, providing customizable alert filtering.

Additional commands include retrieving detailed device information from PRTG and testing the integration connection to verify credentials and API access.

The integration also supports resetting the alert fetch state to clear previously fetched alerts and re-fetch all current alerts — useful for troubleshooting or after configuration changes.

Built-in error handling manages common issues such as invalid credentials, access denial, or incorrect API endpoints, providing clear feedback for easier maintenance.

This integration streamlines network health monitoring by automatically syncing PRTG alerts with Cortex XSOAR incidents, improving response times and operational visibility.

---

## Commands Overview

| **Command**             | **Description**                                                                                  | **Required Arguments**                     | **Optional Arguments** | **Example Usage**                                                               |
|-------------------------|-------------------------------------------------------------------------------------------------|--------------------------------------------|------------------------|---------------------------------------------------------------------------------|
| `exclude-sensor`        | Adds an exclusion rule to ignore future alerts for a specific sensor or all sensors on a device.| `alert_category`<br>`device`<br>`Username`| `sensor`<br>`message`  | `!exclude-sensor alert_category=Down device=Server01 Username=admin sensor=CPU` |
| `get-information`       | Retrieves detailed information about a PRTG device by device name.                               | `device_name`                              | –                      | `!get-information device_name=Server01`                                         |
| `list-excluded-sensors` | Lists all currently active sensor exclusion rules.                                               | –                                          | –                      | `!list-excluded-sensors`                                                        |
| `remove-exclusions`     | Removes an exclusion rule by its ID.                                                             | `ID`<br>`Username`                         | –                      | `!remove-exclusions ID=3 Username=admin`                                        |
| `reset-exclusions`      | Clears all existing exclusion rules.                                                             | –                                          | –                      | `!reset-exclusions`                                                             |
| `reset-last-run`        | Resets the fetch context so all current alerts are fetched again.                                | –                                          | –                      | `!reset-last-run`                                                               |

---

## Reminder

This repository contains only the **source code** for the **PRTG Integration v1** for Cortex XSOAR. It is **not a complete content pack** — it does not include Playbooks, Dashboards, Classifiers, or Layouts.

If you have questions, issues, or feedback, feel free to reach out:

- **Email**: Mahammad.Rahimov@proton.me  
- **LinkedIn**: [Mahammad Rahimov](https://www.linkedin.com/in/mahammadr/)


