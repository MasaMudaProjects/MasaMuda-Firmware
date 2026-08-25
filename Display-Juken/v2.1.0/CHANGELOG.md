# Changelog

All notable changes to the MasaMuda Display project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [1.0.0] - 2026-08-25

### Added
- **Initial Release:** Core firmware for the MasaMuda Display (JUKEN hardware target).
- **Engine Data Monitoring:** Real-time dashboard for vital engine metrics including RPM, Throttle Position (TPS), Battery Voltage, Air-Fuel Ratio (AFR), Engine Coolant Temp (ECT), Intake Air Temp (IAT), Manifold Absolute Pressure (MAP), and Ignition Timing.
- **Data Integration:** Dual support for data fetching via CAN bus (`CanManager`) and Serial connection (`SerialManager`).
- **UI & Display:** 
  - Implementation of ILI9341 TFT display support.
  - Interactive multi-page dashboard interface.
  - Integrated physical button handling with short-press (change page) and long-press (toggle theme) functionality.
- **Over-The-Air (OTA) Updates:**
  - Built-in WiFi Access Point (`MasaMudaDisplay`) for wireless firmware updates.
  - Web-based OTA portal for easy flashing.
- **Hardware & Security:**
  - Robust hardware ID verification to prevent incorrect firmware cross-flashing.
  - Secure premium feature licensing (AFR unlock) using ESP32 eFuse hardware salts and MAC address cryptography.
