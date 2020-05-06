## Overview

This is a list of the currently known supported wallboxes. Below are the setup instructions for hardware and the EVCC configuration settings.

- [Wallbe Eco](#Wallbe-Eco)
- [Wallbe pre 2019](#Wallbe-pre-2019) with Phoenix EV-CC-AC1-M3-CBC-RCM-ETH controllers
- [OpenWB](#OpenWB)
- Any charger with [Phoenix EM-CP-PP-ETH controllers](#Phoenix)
- Any charger with [SimpleEVSE controllers](#SimpleEVSE-Modbus) connected via ModBus
- Any charger with [SimpleEVSE controllers](#SimpleEVSE)  using [SimpleEVSE-Wifi](https://github.com/CurtRod/SimpleEVSE-WiFi)
- [NRGKick](#NRGKick-Connect) chargers with Connect module
- [go-eCharger](#go-eCharger)
- [Mobile Charger Connect](#Mobile-Charger-Connect) (Audi, Bentley, Porsche)

## Device specific setup

### Wallbe Eco

#### Hardware preparation

Wallbe chargers are supported out of the box. The Wallbe must be connected using Ethernet. If not configured, the default address `192.168.0.8:502` is used.

To allow controlling charge start/stop, the Wallbe physical configuration must be modified. This requires opening the Wallbe. Once opened, DIP 10 must be set to ON:

![dip10](https://raw.githubusercontent.com/andig/evcc/master/docs/dip10.jpeg)

More information on interacting with Wallbe chargers can be found at [GoingElectric](https://www.goingelectric.de/forum/viewtopic.php?p=1212583). Use with care.

**NOTE:** The Wallbe products come in two flavors. Older models (2017 known to be "old", 2019 known to be "new") use the Phoenix EV-CC-AC1-M3-CBC-RCM controller. For such models make sure to set `legacy: true`. You can find you which one you have using [MBMD](5):

```sh
mbmd read -a 192.168.0.8:502 -d 255 -t holding -e int 300 1
```

Compare the value to what you see as *Actual Charge Current Setting* in the Wallbe web UI. If the numbers match, it's a Phoenix controller, if the reading is factor 10x the UI value then it's a Wallbe controller.

**NOTE:** Opening the wall box **must** only be done by certified professionals. The box **must** be disconnected from mains before opening.

#### EVCC configuration

Example configuration:

```yaml
chargers:
- name: wallbe
  type: wallbe
  uri: 192.168.0.8:502
```

### Wallbe pre 2019

#### EVCC configuration

Example configuration:

```yaml
chargers:
- name: wallbe
  type: wallbe
  legacy: true
```

### OpenWB

#### EVCC configuration

Example configuration:

```yaml
chargers:
- name: openwb
  type: openwb
  status:
    # with openWB, charging status (A..F) this is split between "plugged" and "charging"
    # the openwb type combines both into status (charging=C, plugged=B, otherwise=A)
    type: openwb
    plugged:
      type: mqtt
      topic: openWB/lp/1/boolPlugStat
    charging:
      type: mqtt
      topic: openWB/lp/1/boolChargeStat
  enabled:
    type: mqtt
    topic: openWB/lp/1/ChargePointEnabled
    timeout: 30s
  enable:
    type: mqtt
    topic: openWB/set/lp1/ChargePointEnabled
    payload: ${enable:%d}
  maxcurrent:
    type: mqtt
    topic: openWB/set/lp1/DirectChargeAmps
```

### Phoenix EM-CP-PP-ETH controller

#### EVCC configuration

Example configuration:

```yaml
chargers:
- name: phoenix
  type: phoenix-emcp
  uri: 192.168.0.4:23
  id: 255
```

### Phoenix EV-CC-AC1-M controller

#### EVCC configuration

Example ModBus configuration if meter is directly connected:

```yaml
chargers:
- name: phoenix
  type: phoenix-evcc
  id: 1
  device: /dev/ttyUSB0
  baudrate: 9600
  comset: "8N1"
```

Example ModBus configuration if meter is connected using RS485<->Ethernet adapter:

```yaml
chargers:
- name: phoenix
  type: phoenix-evcc
  id: 1
  uri: 192.168.0.4:23
```

### SimpleEVSE Modbus

#### EVCC configuration

Example configuration:

```yaml
chargers:
- name: simpleevse
  type: simpleevse
  id: 1
```

### SimpleEVSE

#### EVCC configuration

Example configuration:

```yaml
chargers:
- name: evsewifi
  type: evsewifi
  uri: 192.168.0.4
```

### NRGKick Connect

#### EVCC configuration

Example configuration:

```yaml
chargers:
- name: nrgkick
  type: nrgkick
  uri: 192.168.0.4
```

### go-eCharger

#### EVCC configuration

Example configuration:

```yaml
chargers:
- name: go
  type: go-e
  uri: 192.168.0.4
```

### KEBA KeContact P20/P30

#### Hardware Preparation

Requires enabled UDP function with DIP switch 1.3 = ON, see installation manual

#### EVCC configuration

Example configuration:

```yaml
chargers:
- name: keba
  type: keba
  uri: 192.168.0.4
```

### Mobile Charger Connect

#### EVCC configuration

Example configuration:

```yaml
chargers:
- name: mcc
  type: mcc
  uri: 192.168.0.4
  password: homeuserpassword
```
