# DayBetter P04C

A custom Home Assistant integration for DayBetter P04C BLE lights.

## Features
- **Local Control**: Works directly via Bluetooth Low Energy (BLE).
- **Discovery**: Automatically discovers compatible devices via Bluetooth.
- **Control**: Supports On/Off, RGB color, and brightness control.

## Installation

### HACS (Recommended)
1. Add this repository to HACS as a custom repository.
2. Search for "DayBetter P04C" and install.
3. Restart Home Assistant.

### Manual
1. Copy the `custom_components/daybetter_p04c` directory to your Home Assistant `custom_components` folder.
2. Restart Home Assistant.

## Configuration
1. Go to **Settings > Devices & Services**.
2. Discovered lights appear automatically, or click **Add Integration** and search for "DayBetter P04C".
3. Confirm or select your device from the list.

## Supported Hardware
This integration supports devices advertising the Service UUID `0000c04c-0000-1000-8000-00805f9b34fb`.

## Troubleshooting
- Ensure your Home Assistant host has a working Bluetooth adapter.
- Ensure the device is within range.
- If the device is not found, try power cycling the light.
