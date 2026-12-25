# LiteZones 1.1.0 (轻格)

[English](README.en.md) | [简体中文](README.md)

**Windows 10/11 x64 · MITNC-1.1 License**

LiteZones (轻格) is a lightweight desktop window manager that arranges application windows into reusable screen zones with a quick Shift-and-drag gesture. Use the notification-area menu to manage layouts and appearance.

### What's new in 1.1.0

- Turn snapping on or off for each display. LiteZones remembers the setting after restart.
- Fixed an issue where the layout preview could cover the editor toolbar and block clicks. The toolbar can now move to the top or bottom of the screen.
- Improved left/right and top/bottom splits, merging, and resizing by pixel dimensions. Reset to a single zone and split it into up to 12 zones.

### Features

- Preview zones while dragging; release the mouse to snap a window into place.
- Choose from six built-in layouts or create up to 12 custom layouts for each display.
- Resize custom zones by dragging dividers or entering pixel dimensions.
- Swap managed windows, fill occupied zones, and restore a window's original size when dragging it out.
- Adjust zone spacing, preview opacity, color themes, and visible edge compensation.
- Choose whether LiteZones starts with Windows.
- Switch between English and Simplified Chinese from the notification-area menu. On first launch, LiteZones follows the Windows UI language: Chinese uses Simplified Chinese and other languages use English. Manual choices are saved.

### Use LiteZones

1. Run LiteZones.exe.
2. Find the LiteZones icon in the Windows notification area.
3. Hold Shift while dragging a window to preview the layouts.
4. Release the mouse while still holding Shift to snap the window. Releasing Shift first cancels the snap.

Right-click the notification-area icon to select a display and layout, edit custom layouts, change appearance, switch language, or exit. Drag a managed window out of its zone without Shift to detach it; by default, it returns to its original size.

If another tool manages a display, open that display's submenu and uncheck **Snap on this display**. LiteZones remembers the setting and leaves window position and size alone when you drop a window on that display.

### Settings and compatibility

LiteZones saves layouts, per-display snapping, appearance, and language preferences in %APPDATA%\LiteZones\settings.ini. Window assignments last until LiteZones closes or the display arrangement changes. The app runs locally without an account or network connection. Some elevated, protected, full-screen, or minimum-size-restricted windows may not be repositioned precisely.

### License

LiteZones is licensed under the MIT + No Capture License (MITNC-1.1), a source-available license (not OSI open source), permitting use, modification, distribution and commercial use subject to its exclusions for parties meeting the defined conditions, including asymmetric research restrictions or asymmetric VIP gating. See [LICENSE](LICENSE) and the [upstream license project](https://github.com/the-shop/mitnc). Previously granted MIT permissions remain unaffected.
