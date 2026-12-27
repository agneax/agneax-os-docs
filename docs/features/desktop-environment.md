# Feature: Desktop Environment & Window Compositor

The Agneax Desktop environment pairs a hardware-accelerated KWin window manager with the custom Agneax UI shell.

![AgneaX Multitasking & Compositor](../../static/clips/clip_01_desktop_widgets_shimmer_and_dock.gif)
*Figure F.8: Live window focus switching with hardware compositor drop shadows and window management. ([Watch HD Video](../../static/clips/clip_01_desktop_widgets_shimmer_and_dock.mp4))*

![Control Center Sliders in Motion](../../static/clips/clip_01_desktop_widgets_shimmer_and_dock.gif)
*Figure F.8b: Status bar quick settings flyout with live volume and brightness adjustments. ([Watch HD Video](../../static/clips/clip_01_desktop_widgets_shimmer_and_dock.mp4))*

## Architecture Highlights

- **KWin-Based Window Management**: Proven Linux window manager handling virtual desktops, window snapping, and edge gestures.
- **Drop Shadows & Translucency**: High-definition GPU shadows and Gaussian blur beneath floating panels and active windows.
- **Desktop Widgets Layer**: `agneax-widgets` renders glassmorphic widgets strictly on the desktop layer (`KeepBelow`), with startup shimmer animations and real-time `AgniUI.Theme` Light/Dark and accent sync.
- **Precision X11 Tooltips**: `AgniUI.PopupTips` binds background, blur, and label geometry directly to `targetWidth` / `targetHeight` with X11 min/max size hints so edge tooltips (`user (Logout)`, `Launcher`) render cleanly without clipping.
- **Multi-Monitor Awareness**: Separate status panels and wallpaper management for each connected display.
