# Waybar Configuration for Sway

A clean and functional Waybar configuration designed for the Sway window manager.

## Features

- **Position**: Top of screen
- **Height**: 24px (slim design)
- **Font**: JetBrains Mono
- **Modules**:
  - Workspace indicator with visual highlighting
  - Window title display
  - Battery percentage with charging indicators
  - CPU usage monitor
  - Memory usage monitor
  - Network status
  - Temperature sensor
  - Volume control (PulseAudio)
  - System tray
  - Clock with calendar

## Installation

1. Install Waybar:
   ```bash
   sudo dnf install waybar  # For Fedora
   ```

2. Copy configuration files to your config directory:
   ```bash
   cp config ~/.config/waybar/
   cp style.css ~/.config/waybar/
   ```

3. Add to your Sway config (`~/.config/sway/config` or `~/.config/i3/config`):
   ```
   exec_always --no-startup-id waybar
   ```

4. Reload Sway:
   ```bash
   swaymsg reload
   ```

## Customization

### Workspace Highlighting
The active workspace is highlighted with:
- Darker background color
- White text
- White bottom border

Inactive workspaces appear in gray for clear visual distinction.

### Battery Module
Shows battery percentage with icons:
- Battery level icons for different charge states
- Charging indicator (⚡)
- Plugged indicator ()
- Critical battery warning with animation

### Color Scheme
- Background: Dark semi-transparent (`rgba(43, 48, 59, 0.95)`)
- Text: White
- Active workspace: Gray background with white border
- Various colorful module backgrounds for easy identification

## Files

- `config` - Main Waybar configuration (JSON)
- `style.css` - Custom styling with JetBrains Mono font

## Requirements

- Sway window manager
- JetBrains Mono Nerd Font (or JetBrains Mono)
- Font Awesome 6 (for icons)

## License

Feel free to use and modify as needed.
