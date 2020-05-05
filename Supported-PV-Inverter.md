# PV Inverter

## Overview

This is a list of the currently known supported PV inverter devices. Below are the setup instructions for hardware and the EVCC configuration settings.

- Sunspec-compatible grid inverters (SMA, SolarEdge, KOSTAL, Fronius, Steca etc)

## Device specific setup

### E3/DC using Modbus/TCP E3/DC Simple-Mode

Current Modbus/TCP documentation can be found inside german E3/DC portal. Enable Modbus/TCP and select E3DC instead of SunSpec as desired protocol. All registers must be decremented by 1 to work.

Example configuration when running as a PV meter:

```yaml
chargers:
- name: e3dc-pv
  type: default
  power:
    type: modbus
    uri: 192.0.2.1:502 # IP address of E3/DC device, configured port (default is 502)
    id: 1 # Configured Modbus Device ID ("Gerät")
    register: # manual register configuration
      address: 40067 # (40068 - 1) "Photovoltaik-Leistung in Watt"
      length: 2
      type: holding
      decode: int32s
    scale: -1 # reverse direction, because the pv meter is expected to deliver negative values for export and should not return positive values.
```

### Kostal Plenticore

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