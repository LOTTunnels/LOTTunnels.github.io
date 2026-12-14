---
Name: TailRemote
Description: TailRemote is an open-source (AGPL-3.0), roughly 0.5 MB native remote desktop host for macOS (Apple Silicon), Windows (x64) and Arch Linux / Hyprland (Omarchy), built on Tailscale. The host streams the desktop as hardware HEVC/H.264 over peer-to-peer WebRTC to any browser on the tailnet at https://<host>.ts.net:7443, or on the LAN / any other VPN (Headscale, NetBird, ZeroTier, WireGuard) in "Direct Network" mode. There is no vendor cloud and no viewer app, so the session rides inside an existing WireGuard tunnel. It includes a scriptable CLI, keyboard/mouse control, file transfer to Downloads/Desktop/Clipboard, headless virtual displays, Wake-on-LAN relaying and an optional helper that unlocks the Lock Screen and answers UAC prompts remotely. Its Windows installer runs silently, adds a firewall rule and sets up launch at login, so it can be abused as a small, signed, persistent GUI remote access tool.
Author: Lewis Orton
Created: 2026-12-14
Commands:
    - Command: TailRemote-windows-x64-setup.exe /VERYSILENT
      Description: Installs the TailRemote host silently on Windows, adds tailremote to PATH, creates a Windows Firewall allow rule for TailRemote.exe and enables launch at login. May trigger UAC.
      Usecase: Deploy a persistent, signed remote desktop host on a compromised Windows machine without user interaction.
      Category: Install
      Privileges: Admin
      OperatingSystem: Windows

    - Command: sudo pacman -U tailremote-*.pkg.tar.zst && systemctl --user enable --now tailremote-host.service
      Description: Installs the host on Arch Linux / Hyprland (/usr/bin/tailremote plus a systemd user service). When ufw is active the package also runs "ufw allow in on tailscale0".
      Usecase: Install a persistent remote desktop host on a Linux workstation that starts with the user session.
      Category: Install
      Privileges: Admin
      OperatingSystem: Linux

    - Command: tailremote start
      Description: Starts the host silently in the background and prints the viewer URL (https://<host>.ts.net:7443 in Tailscale mode, or a tokenized ?token= URL in Direct Network mode). On Omarchy the command is "tailremote up".
      Usecase: Expose full interactive desktop control (keyboard, mouse, clipboard, file drop) of the host to any browser on the tailnet, LAN or VPN.
      Category: Access
      Privileges: User
      OperatingSystem: Windows, MacOS, Linux

    - Command: tailremote status
      Description: Prints the viewer URL, displays, granted permissions, active sessions, connected peers and network hints in plain Key - Value text.
      Usecase: Retrieve the access URL / token and confirm that the remote session is reachable.
      Category: Access
      Privileges: User
      OperatingSystem: Windows, MacOS, Linux

    - Command: tailremote display add --width 1920 --height 1080 --hidpi
      Description: Creates a HiDPI virtual display on a headless Mac (Hyprland uses --headless, and Windows uses a 1-click signed virtual display driver).
      Usecase: Get a usable GUI session on headless or lid-closed hosts, out of view of the local monitor.
      Category: Access
      Privileges: User
      OperatingSystem: MacOS, Linux, Windows

    - Command: tailremote wake <peer|mac> --broadcast <ip>
      Description: Sends Wake-on-LAN to a sleeping peer by tailnet name or MAC address. From another network, the request is relayed as POST /api/wake over Tailscale HTTPS through any online TailRemote host on the target LAN.
      Usecase: Wake hosts on an internal network from outside it so they can be accessed.
      Category: Access
      Privileges: User
      OperatingSystem: Windows, MacOS
Full_Path:
    - Path: /Applications/TailRemote.app/Contents/MacOS/TailRemote
    - Path: /usr/bin/tailremote
    - Path: /usr/lib/systemd/user/tailremote-host.service
    - Filename: TailRemote.exe
    - Filename: tailremote
    - Filename: TailRemote-arm64.dmg
    - Filename: TailRemote-windows-x64-setup.exe
Detection:
    - Domain: "tailremote.com"
    - Domain: "dl.tailremote.com"
    - Domain: "*.ts.net"
    - Command: Execution of TailRemote.exe / TailRemote / tailremote with the start, up, status, display, wake or panel subcommands, or TailRemote-windows-x64-setup.exe /VERYSILENT.
    - Command: Inbound TCP 7443 (HTTPS web viewer and WebRTC signaling) followed by ephemeral peer-to-peer UDP (WebRTC DTLS/SRTP media), usually on the tailscale0 / Tailscale interface.
    - Command: New Windows Firewall allow rule for TailRemote.exe, a systemd user service named tailremote-host.service, or "ufw allow in on tailscale0" added at package install time.
    - Command: macOS TCC grants of Screen Recording and Accessibility to TailRemote.app.
Resources:
    - Link: https://github.com/LewisOrton/tailremote
    - Link: https://tailremote.com
    - Link: https://tailremote.com/docs
    - Link: https://github.com/LewisOrton/tailremote/blob/main/SKILL.md
---
