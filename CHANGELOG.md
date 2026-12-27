# Changelog

All notable changes, improvements, and fixes for official Agneax OS releases are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

---

## [v0.4.0-beta] - 2026-12-27

### Added
- **Desktop Widgets (`agneax-widgets`)**: Floating glassmorphic desktop widgets (`Clock & Weather`, `Activity Rings System Monitor`, `Now Playing`, `Quick Notes & To-Do`) with startup shimmer skeleton animation, real-time 12h/24h sync with Settings → Date & Time, desktop-layer pinning (`KeepBelow`), and `NoDisplay=true` autostart.
- **Redesigned Settings → Widgets**: 2×2 `OptionCard` grid, live Desktop Widget Preview card, position lock, and weather city controls (`agneax-settings`).
- **Pre-installed Native Ecosystem**:
  - **Agni Security (`agni-security`)**: Real-time system security posture score, UFW firewall, AppArmor, kernel sysctl, and system Light/Dark + accent theme sync.
  - **Raagnix (`raagnix`)**: Default local & streaming music player with full-drive local music indexing and system theme integration.
  - **Quick Sender (`quick_sender_app`)**: Default local LAN file sharing app integrated with File Manager.
  - **InkFlare (`inkflare`)**: Default 130-tool local PDF workspace.
  - **Agni Store (`agni-store`)**: Unified software store with custom desktop app catalog support.
- **Screen Recorder**: Integrated video screen recording with microphone toggle alongside the Screenshot tool (`agneax-screenshot`).

### Fixed
- **Tooltip Rendering (`agniui`)**: Fixed `PopupTips` `Window.contentItem` resize desync on X11/KWin so Dock (`Launcher`) and Status Bar (`user (Logout)`) tooltips never clip borders or text.
- **Status Bar & Launcher**: Improved Status Bar network speed test accuracy, fixed CPU % calculation, and enabled bi-directional touch/swipe navigation in the Launcher grid.
- **Boot Experience**: Reduced default dual-boot GRUB menu timeout to 3 seconds.

---

## [v0.1.0] - 2026-10-26

### Added
- Initial public ISO release of Agneax OS.
- Complete **Agneax Desktop** shell with top status bar, notification center, control center, and dynamic bottom dock.
- Integrated **Agneax UI** design system supporting seamless Light and Dark mode transitions.
- Native application suite:
  - **Agneax File Manager**: Tabbed folder browsing, archive compression/extraction, and quick sidebar navigation.
  - **Agneax Terminal**: Hardware-accelerated terminal emulator with custom color themes and split layouts.
  - **Agneax System Settings**: Centralized control panel for display scaling, networking, audio, and personal appearance.
  - **Agneax System Updater**: Graphical package and system upgrade utility.
  - **Agneax Package Installer**: One-click installation and verification tool for standalone application packages.
  - **Agneax Multimedia Suite**: Native Image Viewer, Video Player, and Camera capture tools.
- Dedicated background **Application Engine** for instant cold app launches and optimized process life cycles.
- Graphical system installer supporting UEFI and Legacy BIOS boot architectures.

### Security
- Hardened default kernel parameters and long-term security maintenance base.
- Clean separation of standard user privileges with administrative elevation prompts.
