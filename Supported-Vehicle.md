# Vehicle

## Overview

This is a list of the currently known supported EV manufacturers. This helps EVCC getting the current state of charge of the connected vehicle. Below are the EVCC configuration settings.

- [Audi](#Audi)
- [BMW](#BMW)
- [Tesla](#Tesla)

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

### Tesla

The client keys can be obtained here: [https://pastebin.com/pS7Z6yyP](https://pastebin.com/pS7Z6yyP)

#### EVCC configuration

Example configuration:

```yaml
vehicle:
- name: tesla
  type: tesla
  title: Model 3
  clientid: # client id
  clientsecret: # client secret
  email: # your email address used on Tesla website
  password: # your password used on Tesla website password
  vin: # the VIN of you car (can be obtained from Tesla website)
  cache: 5m
```