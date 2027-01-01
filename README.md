# HA-SDM630 (Modbus)
[![Home Assistant](https://img.shields.io/badge/Home_Assistant-00A1DF?style=flat-square&logo=home-assistant&logoColor=white)](https://www.home-assistant.io)
[![Marketplace](https://img.shields.io/badge/Marketplace-custom_repository-41BDF5?style=flat-square)](#installation)
[![Validate](https://img.shields.io/github/actions/workflow/status/partach/ha_sdm630/validate-hacs.yml?label=Validate&style=flat-square)](https://github.com/partach/ha_sdm630/actions/workflows/validate-hacs.yml)
[![Installs](https://img.shields.io/github/downloads/partach/ha_sdm630/total?color=28A745&label=Installs&style=flat-square)](https://github.com/partach/ha_sdm630/releases)
[![License](https://img.shields.io/github/license/partach/ha_sdm630?color=ffca28&style=flat-square)](https://github.com/partach/ha_sdm630/blob/main/LICENSE)

**UPDATE: I created the [protocol wizard](https://github.com/partach/protocol_wizard). It supports any Modbus device, also the SDM630**<br>

SDM630 home assistant integration for easy setup and use of the device (via Modbus)


<p align="center">
  <img src="https://github.com/partach/ha_sdm630/blob/main/HA-SDM630%20hub.png" width="600"/>
  <br>
  <em>Integration after installation</em>
</p>
<p align="center">
  <img src="https://github.com/partach/ha_sdm630/blob/main/HA-SDM630 product%20pic2.png" width="200"/>
  <br>
  <em>The product that will be monitored via modbus</em>
</p>

## Features
- No need for any yaml configuration!
- Serial and TCP Modbus support
- USB/Serial port selection via dropdown
- Customizable communication settings
- Customizable registers (basic, basic plus, full). No need to clutter your entities with unwanted registers
- Hassle free use of the device
- Multiple hubs supported, ability to add many of the devices, all with different settings.
- Very easy and straight forward!

## Installation
Requires Home Assistant 2025.1 or newer.

### Marketplace (Home Assistant 2026.11 and newer)
Since Home Assistant 2026.11, HACS is built into Home Assistant as the [Marketplace](https://www.home-assistant.io/integrations/marketplace/). HA-SDM630 isn't in the Marketplace catalog, so you add it from its link once:

[![Open your Home Assistant instance and show HA-SDM630 in the Marketplace.](https://my.home-assistant.io/badges/marketplace_repository.svg)](https://my.home-assistant.io/redirect/marketplace_repository/?owner=partach&repository=ha_sdm630&category=integration)

Or step by step:
1. Go to **Settings > Marketplace**.
2. In the upper-right corner, select **Add from link**.
3. Enter `partach/ha_sdm630` and select **Add**. The first time, the Marketplace asks you to connect GitHub; that connection only reads public information.
4. Open **HA-SDM630** in the list and select **Install**. The setup dialog opens right away, no restart needed.

Updates show up under **Settings > Updates**. After an update, restart Home Assistant; a repair reminds you and can do it for you.

Already installed it through HACS? Then there is nothing to do: the update to 2026.11 moved it to the Marketplace, and it keeps getting updates.

### HACS (Home Assistant 2026.10 and older)
1. In HACS, open the three dots menu, choose **Custom repositories**, enter `partach/ha_sdm630` with type **Integration**, and download it.
2. Restart Home Assistant.
3. Go to **Settings > Devices & services > Add integration** and choose **HA-SDM630**.

### Manual
Copy the `custom_components/ha_sdm630` folder into the `custom_components` folder of your Home Assistant configuration, restart Home Assistant, and add **HA-SDM630** under **Settings > Devices & services**. Manual installs don't get update notifications.

The setup dialog asks for the connection details; the screenshots below show what to expect.

## Configuration options
<p align="center">
  <img src="https://github.com/partach/ha_sdm630/blob/main/HA-SDM630%20config1.png" width="300"/>
  <br>
  <em>Select Serial or TCP</em>
</p>
<p align="center">
  <img src="https://github.com/partach/ha_sdm630/blob/main/HA-SDM630%20config2.png" width="300"/>
  <br>
  <em>Serial Example, choose the settings you need</em>
</p>

### Options (after setup)
Open the integration and click **Configure** to change:
- **Register set**: basic, basic plus or full.
- **Update interval**: polling time in seconds (5 to 300).
- **Registers per read request** (default 40): values that sit close together are fetched in one request, so a poll needs 3 requests (Basic) to 7 (Full) instead of 10 to 46. If your gateway has trouble with long reads, lower it; 4 gives the behaviour of version 0.3.4 and earlier. If the meter refuses a long read, the integration falls back to reading those values one by one automatically.
- **Invert power sign**: use this if the meter shows negative power while it is drawing power (in/out wires or clamps swapped). Phase and total power are multiplied by -1.
- **Swap import and export counters**: for the same wiring problem, report the meter's export counters as import and the other way round.

Changing the swap option makes the import and export sensors jump to each other's values. Home Assistant records that jump in its long-term statistics, so if one of those sensors is already in the Energy dashboard, fix the spike in **Developer Tools > Statistics** or keep using the counter you already had and turn only *Invert power sign* on.

### Changing the connection
To move a meter to another USB port, IP address or Modbus address, open the integration, click the three dots and choose **Reconfigure**. The new settings are tested before they are saved, and the sensors and their history stay as they are.

### TCP: Modbus TCP or RTU over TCP
A real Modbus TCP gateway uses *Modbus TCP*. Many cheap RS485-to-Ethernet converters (in "transparent" mode) just pass the RS485 traffic through; choose *RTU over TCP* for those.

### When the meter can't be reached
- **At startup** (bus not powered, USB adapter missing, gateway down): the integration still loads, its sensors show *unavailable*, and it tries to connect again every 5 minutes.
- **While running**: it retries after 30 s, 1 min, 2 min and then every 5 min until the meter answers again. You get one error in the log when the connection drops and one message when it is back, not a line for every attempt.

### Debug logging
The integration keeps the pymodbus library quiet unless you set its log level yourself, for example:
```yaml
logger:
  logs:
    custom_components.ha_sdm630: debug
    pymodbus: warning
```

## Development
Tests run against a simulated meter:
```bash
pip install -r requirements_test.txt
pytest
```

## Discussion 
See [here](https://github.com/partach/ha_sdm630/discussions)

## Changelog
See [CHANGELOG.md](https://github.com/partach/ha_sdm630/blob/main/CHANGELOG.md)

## Issues
Report at GitHub [Issues](https://github.com/partach/ha_sdm630/issues)

## Support development
If you like it and find it usefull or want to support this and future developments it would be greatly appreciated :)

[![Donate](https://img.shields.io/badge/Donate-PayPal-green.svg?style=flat-square)](https://paypal.me/therealbean)
