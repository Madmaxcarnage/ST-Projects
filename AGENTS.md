# AGENTS.md - SmartThings Projects Development Log

## Project Overview
This repository contains SmartThings device handlers and SmartApps for various IoT devices and automation scenarios. The project is organized under the `SmartThings/src/` directory with subdirectories for each device type or integration.

---

## Recent Changes

### 2015-07-25: Initial Repository Setup - "Fixing Reporting Temps"
**Commit:** `fbe116f` by Ronald Gouldner

Initial commit establishing the SmartThings project repository with comprehensive device handlers and applications.

#### Devices Added

**AEON Multisensor**
- `AeonMultisensor.groovy` - Basic device handler for AEON multisensor
- `AeonMultisensorV2.groovy` - Enhanced version with additional features

**AEON DSC06 Smart Energy Switch**
- `AeonDSC06.groovy` - Device handler for Aeon Labs Smart Energy Switch (DSC06)
- `AlertOnPowerDetect.groovy` - SmartApp for generating alerts when power is detected

**eGauge Integration**
- `egauge.groovy` - Device handler for eGauge energy monitoring system

**Enlighten Integration**
- `Enlighten.groovy` - Integration for Enphase Enlighten solar monitoring

**Fibaro Motion Sensor**
- `FibaroMotion.groovy` - Enhanced device handler for Fibaro Motion Sensor by Todd Wackford, modified by Ronald Gouldner

**Fitbit Integration**
- `FitbitDevice.groovy` - Device handler for Fitbit data integration
- `Ecobee.Sameple.Oauth.groovy` - OAuth example for Ecobee thermostat integration (from SmartThings Labs)

**GD00Z Garage Door Controller**
- `GD00Z.groovy` - Device handler for Z-Wave garage door controller

**Virtual Devices**
- `AlwaysNotifyStateOnOffButton.groovy` - Virtual button that always sends state notifications
- `StatelessOnOffButton.groovy` - Virtual button without persistent state

**ZXT-120 IR Extender**
- `ZXT-120-Device.groovy` - Primary device handler for ZXT-120 IR extender
- `ZXT-120-DeviceNew.groovy` - Updated version of device handler
- Resources: PNG icons (tile, standard, opaque versions) and PSD source file
- Documentation: User Manual PDF (v05_20120810)

#### SmartApps Added

**ZXT-120 Automation Apps**
- `ZXT-120-SetModeOnSchedule.groovy` - Schedule-based mode switching (v1)
- `ZXT-120-SetModeOnScheduleV2.groovy` - Enhanced schedule-based mode switching (v2)
- `ZXT-120-SetModeOnTemp.groovy` - Temperature-triggered mode switching
- `ThermostatOnOffMapper.groovy` - Maps thermostat on/off commands
- `GentalWakeupScheduleExample.groovy` - Gentle wake-up scheduling example (822 lines)

#### Test & Development
- `TestSlider.groovy` - UI slider testing component

#### Project Configuration
- `.gitignore` - Excludes IDE settings, binaries, and IntelliJ files
- `.project` - Eclipse project configuration

---

## Project Structure

```
SmartThings/src/
├── AEON-Multisensor/Device/
│   ├── AeonMultisensor.groovy
│   └── AeonMultisensorV2.groovy
├── AeonDSC06/
│   ├── Apps/
│   │   └── AlertOnPowerDetect.groovy
│   └── Device/
│       └── AeonDSC06.groovy
├── egauge/Device/
│   └── egauge.groovy
├── Enlighten/
│   └── Enlighten.groovy
├── FibaroMotion/Device/
│   └── FibaroMotion.groovy
├── Fitbit/Device/
│   ├── Ecobee.Sameple.Oauth.groovy
│   └── FitbitDevice.groovy
├── GD00Z/Device/
│   └── GD00Z.groovy
├── TestSlider/
│   └── TestSlider.groovy
├── Virtual/Device/
│   ├── AlwaysNotifyStateOnOffButton.groovy
│   └── StatelessOnOffButton.groovy
└── ZXT-120/
    ├── Apps/
    │   ├── GentalWakeupScheduleExample.groovy
    │   ├── Temp.groovy
    │   ├── ThermostatOnOffMapper.groovy
    │   ├── ZXT-120-SetModeOnSchedule.groovy
    │   ├── ZXT-120-SetModeOnScheduleV2.groovy
    │   └── ZXT-120-SetModeOnTemp.groovy
    ├── Device/
    │   ├── ZXT-120-Device.groovy
    │   ├── ZXT-120-Device.groovy.save
    │   ├── ZXT-120-DeviceNew.groovy
    │   ├── ZXT-120.png
    │   ├── ZXT-120Opaque.png
    │   ├── ZXT-120Opaque.psd
    │   └── zxt-120-tile.png
    └── Docs/
        └── ZXT-120 User Manual_V05_20120810.pdf
```

---

## Key Features by Device Category

### Energy Monitoring
- **AEON DSC06**: Smart energy switch with power monitoring and alerts
- **eGauge**: Professional energy monitoring system integration
- **Enlighten**: Solar panel monitoring via Enphase platform

### Sensors
- **AEON Multisensor**: Multi-purpose sensor (motion, temperature, humidity, luminance)
- **Fibaro Motion Sensor**: Enhanced motion detection with additional parameters

### Climate Control
- **ZXT-120 IR Extender**: Control IR-based HVAC systems via Z-Wave
- Multiple automation modes: schedule-based, temperature-based, on/off mapping

### Access Control
- **GD00Z**: Z-Wave garage door controller

### Virtual & Test Devices
- Virtual buttons for automation testing and development
- UI component testing (sliders)

### Third-Party Integrations
- **Fitbit**: Health and activity data
- **Ecobee**: Smart thermostat with OAuth authentication

---

## Development Notes

### Licensing
Most device handlers are licensed under Apache License 2.0.

### Contributors
- Ronald Gouldner (gouldner@rgps.com) - Primary developer
- Todd Wackford - Fibaro Motion Sensor base implementation
- SmartThings Labs - Ecobee OAuth example

### Code Standards
- Groovy-based SmartThings platform
- Device handlers follow SmartThings DTH conventions
- SmartApps use event-driven architecture

---

## Future Considerations

Based on the current structure, potential areas for enhancement:
- Documentation for individual device capabilities
- Unit tests for device handlers
- Enhanced error handling and logging
- Migration guides for updated device handler versions
- Integration with newer SmartThings APIs

---

*Last Updated: 2025-11-18*
*Based on commit: fbe116f (2015-07-25)*
