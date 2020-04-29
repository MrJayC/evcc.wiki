## Overview

This is a list of the currently known supported power meter devices. Below are the setup instructions for hardware and the EVCC configuration settings.

- All meters supported by [MBMD](https://github.com/volkszaehler/mbmd):
  - ABB A/B-Series meters (`model: abb`)
  - Bernecker Engineering MPM3PM meters (`model: mpm`)
  - DZG Metering GmbH DVH4013 meters (`model: dzg`)
  - Inepro Metering Pro 380 (`model: inepro`)
  - Janitza B-Series meters (`model: janitza`)
  - Saia Burgess Controls ALE3 meters (`model: saia`)
  - Eastron SDM630 (`model: sdm`)
  - Eastron SDM220 (`model: sdm220`)
  - Eastron SDM230 (`model: sdm230`)
  - Any SunSpec grid inverter with connected power meter (`model: sunspec`)
- [SMA Home Manager 2.0](#SMA)
- [SMA Energy Meter 30](#SMA)

## Device specific setup

### Devices connected via Modbus RTU (Serial)

### Devices connected via Modbus TCP (Ethernet)

### SMA Home Manager 2.0 and SMA Energy Meter 30


Example configuration when running as a grid meter:

```yaml
chargers:
- name: sma-grid
  uri: 192.168.1.4 # IP Address of the device
```

Example configuration when running as a PV meter:

```yaml
chargers:
- name: sma-pv
  uri: 192.168.1.4 # IP Address of the device
```

### KOSTAL Smart Energy Meter (KSEM/TQEM)

The KSEM supports the SunSpec ModBus standard:

```yaml
meters:
- name: netz
  type: modbus
  model: ksem # unknown models will be interpreted as sunspec device
  uri: ...:502
  id: 1
  power: Power
  energy: Export
```