# XSOAR-PRTG Integration

Leverage the **PRTG Network Monitor** integration to fetch real-time network data, including sensor alerts, statuses, and performance metrics. Query PRTG’s API endpoints to monitor critical infrastructure health, detect downtime or warnings, and automate responses directly in your Cortex XSOAR workflows.

---

<div align="center" style="display: flex; justify-content: center; gap: 2.5rem; flex-wrap: wrap; margin: 2rem 0;">
  <figure style="flex: 1 1 300px; max-width: 320px; text-align: center;">
    <img src="https://searchvectorlogo.com/wp-content/uploads/2021/03/prtg-network-monitor-logo-vector.png" alt="PRTG Logo" style="width: 100%; height: auto; border-radius: 12px; box-shadow: 0 4px 10px rgba(0,0,0,0.1);" />
    <figcaption style="font-weight: 600; margin-top: 0.5rem; color: #2c3e50;">Device Overview</figcaption>
  </figure>
  <figure style="flex: 1 1 300px; max-width: 320px; text-align: center;">
    <img src="https://i0.wp.com/slashnext.com/wp-content/uploads/2020/11/Cortex_XSoar_logos_RGB-Vertical.png" alt="Cortex XSOAR Logo" style="width: 100%; height: auto; border-radius: 12px; box-shadow: 0 4px 10px rgba(0,0,0,0.1);" />
    <figcaption style="font-weight: 600; margin-top: 0.5rem; color: #2c3e50;">Sensor Status</figcaption>
  </figure>
</div>

---

## Overview

This integration connects **Cortex XSOAR** with the **PRTG Network Monitor API** to automate network monitoring and incident management.

- Authenticates securely using username and passhash.
- Retrieves sensor alerts with status **“Down”** or **“Warning”**.
- Automatically creates incidents in Cortex XSOAR with detailed alert data.
- Tracks and prevents duplicate alerts.
- Detects sensor recovery and updates alert tracking.
- Supports exclusion rules for sensors/devices by alert category and message.
- Offers commands to add, list, remove, and reset exclusions.
- Provides device detail queries and integration connection tests.
- Supports reset of fetch state to re-fetch alerts for troubleshooting.
- Handles errors clearly for invalid credentials, permissions, or endpoint issues.

This seamless sync of PRTG alerts into Cortex XSOAR improves visibility and accelerates network incident response.

---

## Commands Overview

| Command               | Description                                                       | Required Arguments                    | Optional Arguments       | Example Usage                                                    |
|-----------------------|-------------------------------------------------------------------|-------------------------------------|--------------------------|-----------------------------------------------------------------|
| `exclude-sensor`      | Add exclusion rule to ignore future alerts on sensor/device.      | `alert_category`, `device`, `Username` | `sensor`, `message`     | `!exclude-sensor alert_category=Down device=Server01 Username=admin sensor=CPU` |
| `get-information`     | Retrieve detailed information about a PRTG device by name.        | `device_name`                       | –                        | `!get-information device_name=Server01`                         |
| `list-excluded-sensors` | List all current sensor exclusion rules.                          | –                                   | –                        | `!list-excluded-sensors`                                         |
| `remove-exclusions`   | Remove an exclusion rule by ID.                                   | `ID`, `Username`                    | –                        | `!remove-exclusions ID=3 Username=admin`                        |
| `reset-exclusions`    | Clear all existing exclusion rules.                              | –                                   | –                        | `!reset-exclusions`                                              |
| `reset-last-run`      | Reset fetch context to re-fetch all alerts.                      | –                                   | –                        | `!reset-last-run`                                                |

---

## Reminder

> ⚠️ This repository contains **only the source code** for the **PRTG Integration v1** for Cortex XSOAR.  
> It is **not a complete content pack** — it does not include playbooks, dashboards, classifiers, or layouts.

If you have any questions or feedback, feel free to reach out:  
✉️ **Email:** Mahammad.Rahimov@proton.me  
🔗 **LinkedIn:** [Mahammad Rahimov](https://www.linkedin.com/in/mahammadr/)

---

