# Changelog

All notable changes, improvements, and fixes for official Agneax OS releases are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

---

## [v0.4.5-beta] - 2027-01-02

### Added
- **Liquid Time Screen Saver (`screen-saver` `v0.1.2`)**: Hardware-accelerated Rust (`wgpu`) fluid particle clock screen saver with automatic idle launch via Settings → Display and Power Manager (`agneax-core` `1.0.16-1`, `agneax-settings` `0.9.24-1`).
- **Always On Display (`agneax-screenlocker` `0.7.5-1`)**: OLED-black low-power lockscreen clock mode (`--aod`) configurable from Settings → Display.
- **Face Biometric Lock (`agneax-screenlocker` `0.7.4-1`)**: Illumination-invariant DoG+Sobel+LBP face recognition with live circular enrollment preview (`--preview`), strict `passwd -S` password gate, and escalating wrong-password lockout.
- **Power & Session Hub (`agneax-core` `1.0.14-1`)**: Redesigned glassmorphic shutdown, reboot, suspend, and logout overlay.
- **SDDM Glassmorphic Login Theme (`agneax-sddm-theme`)**: Unified boot login screen matching the AgneaX OS lockscreen aesthetic.
- **UEFI Secure Boot ISO Support**: Hybrid ISO packaged with Microsoft-signed `shimx64.efi.signed` (`BOOTx64.EFI`), Canonical-signed `gcdx64.efi.signed` (`grubx64.efi`), and `mmx64.efi`.

### Fixed
- **Calamares Installer**: Restored native Ubuntu 24.04 `calamares` package, desktop launcher (`calamares.desktop`), and Polkit/X11 environment handling in `calamares-launcher`.
- **Google Chrome Sandbox**: Added `/etc/apparmor.d/google-chrome-stable` `userns` profile so Chrome launches cleanly with `kernel.apparmor_restrict_unprivileged_userns = 1` enabled.
- **Desktop Widgets (`agneax-widgets` `1.0.13-1`, `agneax-dock` `1.0.4-1`, `agneax-kwin-plugins` `0.8.4-1`)**: Excluded widgets from launcher, dock taskbar, and `Alt+Tab` switcher while remaining visible on `Super+D` (Show Desktop), with rounded `QRegion` X11 corner masking.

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
