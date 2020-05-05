Any type of battery inverter is supported if it conforms to the SunSpec ModBus specification:

## SunSpec-kompatibel, z.B. Sunny Island

```yaml
meters:
- name: battery
  type: modbus
  model: sunny-island # generic name for sunspec-compatible inverter
  uri: 192.168.0.23:502
  id: 126

loadpoints:
- name: home
  meters:
    grid: ...
    battery: battery
```

Tested with:
- SMA Sunny Island
