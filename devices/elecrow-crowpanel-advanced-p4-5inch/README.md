# Espcontrol — Elecrow CrowPanel Advanced P4 5"

Port of [espcontrol](https://jtenniswood.github.io/espcontrol/) for the
**Elecrow CrowPanel Advanced P4 5"** (800×480, ESP32-P4, ESP32-C6 WiFi).

## Hardware summary

| Feature | Guition 7" (original) | Elecrow P4 5" (this port) |
|---|---|---|
| Display | MIPI-DSI, 1024×600 | Parallel RGB, 800×480 |
| Display driver | JC1060P470 (mipi_dsi) | ST7262 (mipi_rgb custom) |
| Backlight | LEDC PWM, GPIO23 | I2C, addr 0x2F, cmd [0x20, level] |
| I2C SDA/SCL | GPIO7/GPIO8 | GPIO45/GPIO46 |
| Touch RST/INT | GPIO22/GPIO21 | GPIO36/GPIO42 |
| WiFi co-proc | ESP32-C6, SDIO GPIO14-17/18/19/54 | ESP32-C6, SDIO GPIO49-52/53/54/32 |
| PSRAM mode | Hex | Default (200 MHz) |
| LDO (DSI PHY) | Yes (ch3 2.5V, ch4 2.7V) | Not needed |

## Quick start

1. Flash via ESPHome (Home Assistant add-on or CLI).
2. Edit `esphome.yaml` — set `name`, `friendly_name`, WiFi credentials.
3. On first boot the panel shows a captive portal hotspot if WiFi fails.
4. Open the device IP in a browser to configure buttons.

## Known issues / notes

- The `device_slug` is `elecrow-crowpanel-advanced-p4-5inch`. The web UI JS
  bundle for this slug does not yet exist upstream; you may need to build it
  or borrow the Guition bundle temporarily.
- WiFi is 2.4 GHz only (ESP32-C6 co-processor limitation in ESPHome).
- `engineering_sample: true` is required for current ESP32-P4 silicon.
- If you hit SDIO/watchdog reboots, add `CONFIG_ESP_SDMMC_USE_IOMUX: "y"`
  to `sdkconfig_options` in device.yaml.
