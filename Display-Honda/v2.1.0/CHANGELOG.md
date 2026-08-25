# Changelog

All notable changes to the MasaMuda Display (Honda K-Line) project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [1.0.0] - 2026-08-25

### Added
- **Initial Release:** Core firmware for the MasaMuda Display targeted for Honda vehicles (HONDA hardware target).
- **Honda K-Line Protocol:** Integrated diagnostic data reading via Honda's proprietary K-Line communication protocol (`KLineManager`).
- **Engine Data Monitoring:** Real-time dashboard for critical metrics including:
  - RPM
  - Vehicle Speed (km/h)
  - Injector Pulse Width (INJ)
  - Throttle Position (TPS)
  - Battery Voltage
  - Engine Coolant Temp (ECT)
  - Intake Air Temp (IAT)
  - Manifold Absolute Pressure (MAP)
  - Ignition Timing (IGN)
  - Wideband Air-Fuel Ratio (AFR)
- **UI & Display:** 
  - Full ILI9341 TFT display support.
  - Interactive multi-page dashboard interface showing protocol status and metrics.
  - Integrated physical button operation (short-press to switch pages, long-press to toggle themes).
- **Over-The-Air (OTA) Updates:**
  - Built-in WiFi Access Point (`MasaMudaDisplay`) for wireless firmware deployment.
  - Web-based OTA firmware portal.
- **Hardware & Security:**
  - Robust hardware ID verification (checking for `HONDA` signature) to prevent cross-flashing with other firmware variants.
  - Secure premium feature licensing (AFR unlock mechanism) using ESP32 eFuse hardware salts and MAC address cryptography.
