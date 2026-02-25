# 🚀 23Phantom08 Home Assistant Add-ons Documentation

Welcome to the official documentation for my Home Assistant Add-on collection. This repository provides specialized tools to bridge external service portals and system metrics into your Home Assistant via MQTT.

---

## 🛠️ General Installation
To add this repository to your Home Assistant instance:
1. Navigate to **Settings** > **Add-ons** > **Add-on Store**.
2. Click the **three dots** (top right) > **Repositories**.
3. Add the following URL:  
   `https://github.com/23Phantom08/ha_addons`
4. Click **Add**, then refresh the store to see the new add-ons.

---

## ⚡ 1. Digimeto Customer Portal
Automates electricity data extraction from the Digimeto VDIS5 portal using Playwright.

### Features:
* **Automated SAML Login**: Handles complex SSO authentication automatically.
* **MQTT Data Stream**: Publishes consumption, meter readings, and history.
* **History Support**: Provides 7-day and 13-month historical data points.

### Configuration:
- **Username/Password**: Your Digimeto portal login credentials.
- **MQTT Host**: Usually `core-mosquitto`.
- **Update Interval**: Set in seconds (default: 3600).

---

## 💧 2. Minol Customer Portal
Retrieves heating and water consumption data from the Minol web services and provides them as Home Assistant sensors.

### Features:
* **Energy Dashboard**: Fully compatible with the native HA Energy dashboard.
* **Detailed Metrics**: Monitors hot water (WW) and heating (HK) consumption.
* **Automatic Sync**: Periodically fetches the latest usage and billing data.

### Configuration:
- **Minol Login**: Use your official portal email and password.
- **Billing Start Month**: Adjust to match your utility contract month.

---

## 🖥️ 3. Home Assistant System Monitoring
A lightweight monitor for tracking the vital signs of your Home Assistant host machine.

### Features:
* **CPU & RAM**: Tracks load, temperature, and memory usage.
* **Storage**: Monitors disk health and available space.
* **MQTT Discovery**: Automatically creates sensors in Home Assistant.

### Configuration:
- **Important**: This add-on requires **Privileged Mode** and **Full Access** to be enabled in the Info tab to access hardware sensors like CPU temperature.

---

## 🔧 General Troubleshooting

### MQTT Authentication (Not Authorized)
If you encounter "Not Authorized" errors:
1. Create a dedicated **Local User** in Home Assistant (**Settings > People**).
2. Ensure this user has a password and use these credentials in the Add-on Options.
3. Restart the **Mosquitto Broker** if changes do not take effect immediately.

### Data Not Appearing
Use the [MQTT Explorer](http://mqtt-explorer.com) to verify if data is arriving at the broker. The default topics start with `homeassistant/sensor/` or the specific add-on prefix.
