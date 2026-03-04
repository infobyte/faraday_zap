# Faraday ZAP Extension

An [OWASP ZAP](https://www.zaproxy.org/) add-on that integrates with [Faraday](https://faradaysec.com), the collaborative penetration testing and vulnerability management platform. It allows you to send ZAP alerts and HTTP requests directly to a Faraday workspace.

**GitHub mirror:** [infobyte/faraday_zap](https://github.com/infobyte/faraday_zap)

## Features

- Send individual or bulk ZAP alerts to a Faraday workspace
- Send HTTP request history entries to Faraday
- Automatic creation of hosts, services, and commands in Faraday
- ZAP severity mapping to Faraday levels (informational / low / medium / high)
- Configurable Faraday server URL, credentials, and workspace
- SSL certificate validation bypass option
- Keyboard shortcut: `Alt+Ctrl+F`

## Prerequisites

- **JDK** (Java Development Kit) — 11 or later recommended
- **OWASP ZAP** 2.11.1 or later
- A running [Faraday](https://gitlab.com/faradaysec/faraday) server instance

```shell
# Ubuntu/Debian
sudo apt install default-jdk
```

## Building from Source

This add-on is built as part of the [zap-extensions](https://github.com/zaproxy/zap-extensions) project.

1. Clone the zap-extensions repository:
   ```shell
   git clone https://github.com/zaproxy/zap-extensions.git
   cd zap-extensions
   ```

2. Copy the `faraday/` directory from this repo into `addOns/`:
   ```shell
   cp -r /path/to/zap_plugin/faraday addOns/faraday
   ```

3. Register the add-on in `settings.gradle.kts`:
   ```kotlin
   "faraday"
   ```

4. Build:
   ```shell
   ./gradlew addOns:faraday:build
   ```

The built add-on will be at `addOns/faraday/build/zapAddOn/bin/faraday-release-2.zap`.

## Installation in ZAP

1. Open ZAP
2. Go to **File → Load Add-on File**
3. Select `faraday-release-2.zap` from the build output

## Usage

1. Go to **Tools → Faraday Configuration**
2. Enter your Faraday server URL (default: `http://127.0.0.1:5985/`), username, and password
3. Click **Login**
4. Select the target workspace from the dropdown
5. Click **Save**
6. Run a scan in ZAP
7. In the **Alerts** tab, right-click an alert and select **Send alert to Faraday**
   - You can also select multiple alerts for bulk sending
   - HTTP requests from the History tab can be sent via **Send request to Faraday**

## Project Structure

```
faraday/
├── faraday.gradle.kts                          # Gradle build configuration
├── CHANGELOG.md                                # Version history
└── src/main/java/org/zaproxy/zap/extension/faraday/
    ├── FaradayExtension.java                   # Main ZAP extension entry point
    ├── FaradayClient.java                      # HTTP client for Faraday API v3
    ├── Configuration.java                      # Settings persistence
    ├── ConfigurationDialog.java                # Swing configuration UI
    ├── PopupMenuItemSendAlert.java             # Right-click menu for alerts
    └── PopupMenuItemSendRequest.java           # Right-click menu for requests
```

### API Integration

The extension communicates with the Faraday REST API v3 (`/_api/v3/`):

| Endpoint | Purpose |
|----------|---------|
| `/_api/login` | Authentication |
| `/_api/v3/ws` | List workspaces |
| `/_api/v3/ws/{ws}/commands` | Create command entry |
| `/_api/v3/ws/{ws}/hosts` | Create host/asset |
| `/_api/v3/ws/{ws}/vulns` | Create vulnerability |

For each alert sent, the extension creates the full object hierarchy: **Command → Host → Service → Vulnerability**.

## Changelog

See [faraday/CHANGELOG.md](faraday/CHANGELOG.md) for the full version history. Current build version: **2** (targets ZAP 2.11.1, Faraday v4+).

## License

Copyright © [Faraday Security](https://faradaysec.com). All rights reserved.
