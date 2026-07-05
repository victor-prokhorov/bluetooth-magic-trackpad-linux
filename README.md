# Apple Magic Trackpad Setup for Linux

A comprehensive script to configure and connect Apple's Magic Trackpad (including older models) to Linux systems.

## Credits

This script is based on the excellent guide by **Ivan Morgillo**:
- **Article**: [I made Apple's Magic Trackpad work on Ubuntu (XFCE)](https://www.ivanmorgillo.com/2026/01/17/i-made-apples-magic-trackpad-work-on-ubuntu-xfce/)
- **Author**: Ivan Morgillo

The original guide provided the critical insights needed to make the Magic Trackpad work properly on Linux, particularly the BlueZ configuration and xinput settings.

## Features

- Automated BlueZ configuration with `UserspaceHID` support
- Bluetooth service management and device pairing
- Trackpad detection and connection
- Optimal xinput settings for scroll speed and click behavior
- Auto-start configuration for persistent settings
- Works with older Magic Trackpad models that are tricky to pair

## What This Script Does

1. **Configures BlueZ**: Adds `UserspaceHID=true` to `/etc/bluetooth/input.conf` (required for the trackpad to be recognized as an input device)
2. **Restarts Bluetooth**: Applies the BlueZ configuration changes
3. **Scans and Pairs**: Finds your Magic Trackpad and pairs it automatically
4. **Optimizes Settings**: Configures scroll speed, click areas, natural scrolling, and tap-to-click
5. **Creates Autostart**: Ensures settings persist across reboots and reconnections

## Requirements

- Linux system with BlueZ and Bluetooth support
- `bluetoothctl` command-line tool
- `xinput` for trackpad configuration
- `libinput` for input device management
- Sudo privileges (the script will request them)

## Usage

### Quick Start

```bash
# Download the script
wget https://raw.githubusercontent.com/YOUR_USERNAME/YOUR_REPO/main/bluetooth-magic-trackpad-linux.sh

# Make it executable
chmod +x bluetooth-magic-trackpad-linux.sh

# Run it
./bluetooth-magic-trackpad-linux.sh
```

### Manual Steps

1. **Put your Magic Trackpad in pairing mode**:
   - Turn OFF the trackpad (switch on the side)
   - Hold the power button for 10+ seconds to reset any previous pairings
   - Turn it ON while holding the power button until the LED flashes rapidly (green)

2. **Run the script**:
   ```bash
   sudo ./bluetooth-magic-trackpad-linux.sh
   ```

3. **Follow the prompts** - the script will guide you through the pairing process

4. **Test your trackpad** - it should work immediately after setup

## What Gets Configured

The script configures the following trackpad behaviors:

- **Scroll Speed**: Set to 50 pixels (more usable than the default 15)
- **Click Method**: Area-based clicking enabled (bottom-left, bottom-right clicks)
- **Natural Scrolling**: Enabled (macOS-style - can be disabled in the script)
- **Tap to Click**: Enabled (can be disabled in the script)

## Customization

To customize trackpad settings, edit the generated script at:
```
~/.config/autostart/trackpad-fix.sh
```

Common customizations:

```bash
# Disable natural scrolling (traditional scroll direction)
xinput set-prop "$TRACKPAD_ID" "libinput Natural Scrolling Enabled" 0

# Disable tap-to-click
xinput set-prop "$TRACKPAD_ID" "libinput Tapping Enabled" 0

# Adjust scroll speed (higher = slower scrolling)
xinput set-prop "$TRACKPAD_ID" "libinput Scrolling Pixel Distance" 30
```

After editing, run the script to apply changes:
```bash
~/.config/autostart/trackpad-fix.sh
```

## Troubleshooting

### Trackpad not found during scan

Make sure:
1. The trackpad LED is flashing rapidly (green) during the scan
2. The trackpad isn't already paired to another device (unpair from Mac first)
3. Try the reset procedure: power off → hold 10s → power on while holding

### Trackpad paired but not working

```bash
# Check if it's recognized by libinput
libinput list-devices | grep -i trackpad

# If not found, try reconnecting
bluetoothctl connect $(cat ~/.magic-trackpad-mac)

# Then run the configuration script
~/.config/autostart/trackpad-fix.sh
```

### Settings not persisting after reboot

The script creates an autostart entry. Verify it exists:
```bash
ls -la ~/.config/autostart/trackpad-fix.*
```

### Manual reconnection

If the trackpad doesn't auto-connect on boot:
```bash
bluetoothctl connect $(cat ~/.magic-trackpad-mac)
```

## Files Created

- `/etc/bluetooth/input.conf` - BlueZ configuration
- `~/.config/autostart/trackpad-fix.sh` - Trackpad settings script
- `~/.config/autostart/trackpad-fix.desktop` - Autostart desktop entry
- `~/.magic-trackpad-mac` - Saved MAC address for reference

## Tested On

- Pop!_OS (Ubuntu-based)
- Ubuntu 20.04+
- Linux Mint
- Other Debian/Ubuntu derivatives

Should work on any Linux distribution with BlueZ and modern Bluetooth stack.

## Known Issues

- **Battery reporting**: On kernel 6.17+, battery percentage may show as 0% due to a driver regression (cosmetic issue only)
- **First connection**: May require running the trackpad-fix.sh script manually after first pairing

## Contributing

Issues and pull requests welcome! If you encounter problems or have improvements, please open an issue.

## License

This script is provided as-is under the MIT License.

## Acknowledgments

- **Ivan Morgillo** for the comprehensive guide that made this possible
- The BlueZ and libinput communities for excellent Linux Bluetooth and input support
- Apple for making a great trackpad (even if Linux support wasn't their priority!)
