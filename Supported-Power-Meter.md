## Overview

This is a list of the currently known supported power meter devices. Below are the setup instructions for hardware and the EVCC configuration settings.

- All meters supported by [MBMD](https://github.com/volkszaehler/mbmd):
  - ABB A/B-Series meters (`type:modbus, model: abb`)
  - Bernecker Engineering MPM3PM meters (`type:modbus, model: mpm`)
  - DZG Metering GmbH DVH4013 meters (`type:modbus, model: dzg`)
  - Inepro Metering Pro 380 (`type:modbus, model: inepro`)
  - Janitza B-Series meters (`type:modbus, model: janitza`)
  - Saia Burgess Controls ALE3 meters (`type:modbus, model: saia`)
  - Eastron SDM630 (`type:modbus, model: sdm`)
  - Eastron SDM220 (`type:modbus, model: sdm220`)
  - Eastron SDM230 (`type:modbus, model: sdm230`)
  - Any SunSpec grid inverter with connected power meter (`type:modbus, model: sunspec`)
- [SMA Home Manager 2.0](#SMA)
- [SMA Energy Meter 30](#SMA)

## Device specific setup

### Devices connected via Modbus RTU (Serial)

### Devices connected via Modbus TCP (Ethernet)

### E3/DC using Modbus/TCP E3/DC Simple-Mode

Current Modbus/TCP documentation can be found inside german E3/DC portal. Enable Modbus/TCP and select E3DC instead of SunSpec as desired protocol. All registers must be decremented by 1 to work.

Example configuration when running as a grid meter:

```yaml
chargers:
- name: e3dc-grid
  type: default
  power:
    type: modbus
    uri: 192.0.2.1:502 # IP address of E3/DC device, configured port (default is 502)
    id: 1 # Configured Modbus Device ID ("Gerät")
    register: # manual register configuration
      address: 40073 # (40074 - 1) "Leistung am Netzübergabepunkt in Watt (negative Werte = Einspeisung)"
      length: 2
      type: holding
      decode: int32s 
```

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

Example configuration when running as a charge meter, if you are using the original E3/DC wallbox connected to an E3/DC S10 (not tested):

```yaml
chargers:
- name: e3dc-charge
  type: default
  power:
    type: modbus
    uri: 192.0.2.1:502 # IP address of E3/DC device, configured port (default is 502)
    id: 1 # Configured Modbus Device ID ("Gerät")
    register: # manual register configuration
      address: 40077 # (40078 - 1) "Leistung der Wallbox in Watt"
      length: 2
      type: holding
      decode: int32s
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

### vzlogger (included in volkszaehler.org)

Values can be read from vzlogger with http. Virtual channels are supported and can be used to sustract channels for import and export. The values are read from vzlogger, middleware is not needed.

```yaml
meters:
- name: grid
  type: default
  power:
    type: http
    uri: http://volkszaehler/api/data/<uuid>.json?from=now
    jq: .data.tuples[0][1] # parse response json
```

or for separated import and export channels

```yaml
- name: grid
  type: default
  power:
    type: calc
    add:
      - type: http
        uri: http://volkszaehler/api/data/<uuid>.json?from=now # import channel
        jq: .data.tuples[0][1] # parse response json
      - type: http
        uri: http://volkszaehler/api/data/<uuid>.json?from=now # export channel
        jq: .data.tuples[0][1] # parse response json
        scale: -1 # export must result in negative values
```

Replace <uuid> with your uuid. Settings can be tested with `curl -s http://volkszaehler/api/data/<uuid>.json?from=now | jq .data.tuples[0][1]`