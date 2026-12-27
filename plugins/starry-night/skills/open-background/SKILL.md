---
name: open-background
description: Open the Starry Night ChatGPT wallpaper controls on Windows when the user asks to start 星月夜, open the art background, or change its settings.
---

When the user asks to open the background or its controls on Windows, locate bin/StarryNight.exe two directories above this SKILL.md's containing directory. Resolve it relative to this installed skill. Launch that executable using PowerShell Start-Process with its absolute path and -WindowStyle Normal so the user can see and use the controls. An existing instance opens its panel on launch. If local desktop execution is unavailable, explain how to launch the bundled file on Windows 11 x64.

For an informational question, answer directly. To import a picture or change login startup, use 更多设置 in the panel. Use 收至托盘 to keep the wallpaper active and 退出 to close it.
