# X Battery Widget

**Your wireless controller battery status, right in Xbox Game Bar.**

X Battery Widget is an independent Windows PC utility by Robert Tucker. It displays battery information reported by supported wireless gaming controllers in a compact, resizable widget. Pin it over your game to keep the battery readings in sight.

[Get X Battery Widget from the Microsoft Store](https://apps.microsoft.com/detail/9NJRQLQ5PPKX?hl=en-US&gl=US&cid=github_xbw_showcase) — see the Store for current pricing and availability.

**Current release:** 1.0.1.0 — December 31, 2026. Corrected the Store installation and verified live controller battery readings after a fresh Store install.

## Watch the demo

- [X Battery Widget Demo](https://youtu.be/dptQK1vxD44) — full demonstration.
- [X Battery Widget Short](https://youtube.com/shorts/KO0pGjVKx-s) — quick look at multiple controllers and pinning.

## Features

- A separate battery bar and status for each detected compatible wireless controller.
- Move, resize, pin or favorite the widget using Xbox Game Bar.
- Automatic refresh every five seconds while the widget is open.
- Clearly labeled unavailable readings instead of estimated battery levels.
- Local processing, without an account, advertising, analytics or an internet service.

## Getting started

1. Install X Battery Widget from the Microsoft Store on your Windows PC.
2. Pair and wake your supported wireless controller in Windows Settings under Bluetooth & devices.
3. Press **Windows + G** to open Xbox Game Bar.
4. Open the **Widget Menu** and choose **X Battery Widget**.
5. Use the star to favorite it on the Home Bar and the pin to keep it visible during gameplay. Move or resize the widget while Game Bar is open.

## What the readings mean

Each detected device is displayed separately. The widget shows the battery percentage or charge tier Windows makes available for that device. Readings refresh every five seconds. Some controllers do not expose battery information, so they may show **Unavailable**. Sleeping, disconnected, or USB-only devices may disappear from the list. No unsupported values are guessed.

## Compatibility and troubleshooting

- Designed for Windows 11 x64 PCs with Xbox Game Bar enabled; not an Xbox console app.
- Use a compatible wireless gaming controller that reports battery information to Windows.
- If a controller does not appear, wake it and verify its Bluetooth connection before reopening the widget.
- If a controller is listed but its battery is unavailable, the connection or controller may not expose a reading to Windows.
- If the widget is missing from Game Bar, open the installed app once and reopen the Widget Menu.

## Privacy

Controller device identifiers, display names, connection status and battery readings are processed locally solely to show the current battery status. A temporary local snapshot supports the widget. The bundled reader exits shortly after the widget stops requesting updates. The app does not require an account, collect analytics, or transmit this information. Resetting or uninstalling the app removes local app data.

## Version history

### 1.0.1.0 — December 31, 2026

- Corrected the Microsoft Store package to resolve the initial launch issue.
- Fresh Store installation and live readings verified; no change to existing features.

### 1.0.0.0 — Initial Store release, December 31, 2026

- Initial Xbox Game Bar battery monitor for supported wireless gaming controllers.
- Per-device battery bars and status, refreshed every five seconds.
- Pin, resize, position and favorite the widget in Game Bar.
- Unavailable readings are labeled; local battery data is not uploaded.

See [CHANGELOG.md](CHANGELOG.md) for release notes.

## Community announcements

- [Reddit: ShowYourApp](https://www.reddit.com/r/ShowYourApp/comments/1yz4snf/i_built_x_battery_widget_to_keep_wireless/)
- [Reddit: WeTalkSoftware](https://www.reddit.com/r/WeTalkSoftware/comments/1yz4tcs/building_a_game_bar_battery_monitor_without/)
- [Reddit: sideprojects](https://www.reddit.com/r/sideprojects/comments/1yz4xjd/my_windows_gaming_side_project_a_pinned_battery/)
- [Reddit: IMadeThis](https://www.reddit.com/r/IMadeThis/comments/1yz4yf0/i_made_a_little_windows_game_bar_widget_that/)
- [Reddit: SideProject](https://www.reddit.com/r/SideProject/comments/1yz4ytn/a_small_batterystatus_overlay_for_pc_gamers_x/)
- [Discord announcement](https://discord.com/channels/1391523650120978572/1391523650120978575/1588665335526068285)

## Support

[Discord community](https://discord.gg/eAJXY3XXMe) · [Developer profile](https://github.com/robertemerytucker8825). If you report an issue, include the Windows version, controller model and wireless connection type.

This is the public documentation showcase only. Proprietary source code and internal build records are not included.

Copyright © 2026 Robert Tucker. All rights reserved. X Battery Widget is an independent utility, not affiliated with, endorsed by, or sponsored by Microsoft. Xbox and Microsoft trademarks are used descriptively for compatibility.
