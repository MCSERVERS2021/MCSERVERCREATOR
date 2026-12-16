# Version 2.0.0

- Required sign-in with a host owner account and invitation-only teammate accounts.
- Passwords protected with salted scrypt; HttpOnly sessions, CSRF checks, login throttling, password changes, and single-use account recovery codes.
- Per-server permissions for view, start, stop, console read/send, file read/write, options, content installation, and backups. Membership is checked on every request; revocation does not depend on signing out.
- Full file browser with breadcrumbs, multiple selection, uploads, folder and file creation, rename, downloads, text editing, conflict detection, and recoverable trash. Windows device names, alternate streams, traversal, junctions, and symbolic links are blocked.
- Options for slots, gamemode, difficulty, whitelist, account verification, flight, hardcore, PVP, view distance, spawn protection, memory, and resource packs.
- Structured level.dat editing for hardcore, difficulty, and enabled/disabled datapacks, preserving unknown NBT fields and feature flags.
- Full-server ZIP backups with download and restore. Restoring first saves the current state and rolls back failed replacement operations.
- Owner-visible activity history and shared-access presets with individual permission checkboxes.
- Private HTTPS panel configuration through an existing Tailscale installation, plus support for configured HTTPS reverse-proxy hostnames.
- Background hosting in the Windows system tray.

Java 17, 21 and 25 remain bundled. The version menu includes Minecraft 26.4; engine compatibility and experimental Paper labels are retained.

Validation: 27 automated tests passed. A teammate account started and stopped a real Fabric 26.4 server, while restricted file, console, sharing, and account-administration requests were rejected. UI checks covered sign-in, file browsing, the text editor, Options, and permission controls. A two-PC Tailscale connection remains a user setup step.
