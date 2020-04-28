# Vehicle

## Overview

This is a list of the currently known supported EV manufacturers. This helps EVCC getting the current state of charge of the connected vehicle. Below are the EVCC configuration settings.

- [Audi](#Audi)
- [BMW](#BMW)

## Device specific setup

### Audi

#### EVCC configuration

Example configuration:

```yaml
vehicle:
- name: audi
  type: audi
  title: Q55 TFSIe
  capacity: 10 # kWh
  user: # user
  password: # password
  vin: WAUZZZ...
```

### BMW

#### EVCC configuration

Example configuration:

```yaml
vehicle:
- name: bmw
  type: bmw
  title: i3
  capacity: 65 # kWh
  user: # user
  password: # password
  vin: WBMW...
  cache: 5m
```
