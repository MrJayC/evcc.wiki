For EVCC to be able to control the charge process, it requires access to a few hardware devices.

The `evcc.yaml` configuration file tells EVCC which devices exist in the location installation and how to access them. The file can be edited with any text editor and is formated using the [YAML](https://en.wikipedia.org/wiki/YAML) syntax.

The basic structure has multiple elements:

- generic settings, like URL of the server, interval to fetch new data from each device
- plugin settings for accessing other services to access devices e.g. via `mqtt`, store data into `influx`, etc.
- define additional `menu` items to extend the web page menu
- define `messaging` services and events to inform you about charging process events
- `meters` for accessing generated PV power, exported power and current charge power. See [Supported Power Meter](supported-Power-Meter) and [Supported PV Inverters](supported-PV-Inverter) for a list of supported devices and their required settings.
- `chargers` for accessing and controlling the charging process. See [Supported Wallbox](supported-Wallbox) for a list of supported devices and their required settings.
- `vehicles` for getting the current state of charge (SOC) of the cars battery. See [Supported Vehicle](supported-Vehicle) for a list of supported cars and their required settings.
- and finally `loadpoints` reference the individual devices defined above

You need to define at least:

- 1 `meter` with the name `grid` providing the grid exported energy or 1 `meter` with the name `pv` providing the generated PV energy (via a meter or PV inverter device)
- 1 `chargers` device allowing to start & stop charging, adjust charging power
- the `loadpoints` section to reference your devices by their `name` values

Recommended:
- 1 `meter` with the name `charge` providing the charged energy (via a meter or charger device)
- 1 `vehicles` entry to provide battery state of charge (soc)

To setup your configuration:

- Download [evcc.dist.yaml](https://github.com/andig/evcc/blob/master/evcc.dist.yaml) and change its name to `evcc.yaml`
- Search for your device types and edit the settings
- Change the `loadpoints` section at the end and reference your devices by their name
- Save
