# PV Inverter

## Overview

This is a list of the currently known supported PV inverter devices. Below are the setup instructions for hardware and the EVCC configuration settings.

- Sunspec-compatible grid inverters (SMA, SolarEdge, KOSTAL, Fronius, Steca etc)

## Device specific setup

### Kostal Plenticore

#### EVCC configuration

Example configuration:

```yaml
meters:
- name: kostal-pv
  type: modbus
  model: kostal
  uri: 192.168.0.1:1502
  id: 71
  power: Power
```