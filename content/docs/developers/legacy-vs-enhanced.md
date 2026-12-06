---
title: What's Changed in FiveM for GTAV Enhanced
weight: 50
description: >
    Differences between FiveM Legacy and FiveM for GTAV Enhanced: removed features, breaking changes, and new config variables.
---

This page covers what's changed for server owners and resource developers moving from FiveM Legacy to FiveM for GTAV Enhanced: removed features, breaking changes, new config variables, and behavioral differences. Review the breaking changes before switching, as some require code or config updates.

## Migration & Breaking Changes

### Removed Features

| Feature                            | Notes                                                                                                                                                                                                                                                                                              |
| ---------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| P2P Sync                           | FiveM for GTAV Enhanced no longer uses P2P synchronization and has instead switched to a client-server model. This change reduces latency.                                                                                                                                                         |
| OneSync non-big mode               | No longer exists; OneSync big mode is now the only mode. Non-big mode was the legacy OneSync behavior. The difference is player event scoping: in big mode, player connect/disconnect events only arrive when the player is in range, whereas in non-big mode they arrived regardless of location. |
| ARQ (`onesync_automaticResend`)    | Previously defaulted to `false`; now removed entirely                                                                                                                                                                                                                                              |
| Asset Escrow                       | Not implemented yet                                                                                                                                                                                                                                                                                |
| `sv_netHttp2`                      | HTTP/2 support removed                                                                                                                                                                                                                                                                             |
| Server debug GUI (`svgui`)         | Removed                                                                                                                                                                                                                                                                                            |
| `+set moo 31337` developer command | Was used in FiveM Legacy to enable devmode; removed. Use [`sv_devMode true`](#developer-mode) instead.                                                                                                                                                                                             |
| `sv_useAccurateSends`              | Deprecated (see `sv_syncTickRate` below)                                                                                                                                                                                                                                                           |
| `-cl2` parameter                   | Deprecated. Check the [running-two-fivem-clients](/docs/client-manual/running-two-fivem-clients/) article for more information.                                                                                                                                                                    |
| Mumble                             | Deprecated. Check the [voice](/docs/scripting-manual/voice/) article for more information.                                                                                                                                                                                                         |

---

### New Features

#### Unregistering Server Commands

You can now unregister server commands:

```lua
local commandID = RegisterCommand(...)
UnregisterCommand(commandID)
```

#### `stream_enhanced` Folder

Resources can now include a `stream_enhanced` folder alongside the existing `stream` folder. When a `stream_enhanced` folder is present, its contents are loaded instead of the `stream` folder on FiveM for GTAV Enhanced.
If no `stream_enhanced` folder is present, the `stream` folder is used instead.

The `stream` folder still works when no `stream_enhanced` folder is present, but it is deprecated. This allows a single resource to remain cross-compatible between Gen8 and Gen9: place Gen8 assets in `stream` and Gen9 assets in `stream_enhanced`.

### Breaking Changes

#### Change in Player ID Logic

The way player (server) IDs are assigned has changed.

In FiveM for GTAV Legacy, IDs are only ever incremented and never reused for the next player. They count up (`1, 2, 3, ..., 65535`) and wrap back around to `1` once the maximum is reached. For example:

```text
player connect    -> 1
player connect    -> 2
player disconnect -> 1
player connect    -> 3
```

In FiveM for GTAV Enhanced, an ID is released when a player disconnects and can be reused by the next player who connects. For example:

```text
player connect    -> 1
player connect    -> 2
player disconnect -> 1
player connect    -> 1
```

This behaviour is subject to change in the future, but for now it is a breaking change that may affect your resource logic.

#### Key-Value DB Files

Key-value DB files **must be migrated**.
The [kvdb-migrator](https://github.com/citizenfx/kvdb-migrator/) tool can be used to assist with this process.

#### Remote Commands

Remote commands no longer return the full log to the client. You must now explicitly call:

```lua
PrintRemoteCommandLog(message)
```

so that it appears on the client.

#### NUI Callback Strict Mode

All resources now have `nui_callback_strict_mode` enabled by default. See [NUI Callback Strict Mode](https://docs.fivem.net/docs/scripting-manual/nui-development/nui-callbacks/#nui-callback-strict-mode) for details.

You can opt out by adding the following line to your resource manifest:

```lua
nui_callback_strict_mode 'false'
```

#### Resource Builders

Resources can no longer be builders.

#### Remote Console (DevCon)

Remote Console support (formerly DevCon) is now disabled by default. You can
enable Remote Console from within the game by opening the F8 console, then
selecting "Remote Console" under the "Console" menu item.

The remote console is exposed over port `29200`. Port `29300` was previously
reserved for `-cl2` and is no longer used.

#### Mono to .NET

Mono was replaced by **.NET**.
The only requirement for .NET is a .NET 10 SDK and optionally some IDE.
We will share more information on what this means for developers in the future.

#### Lua 5.5

The Lua scripting runtime on FiveM for GTAV Enhanced is Lua 5.5 instead of Lua 5.4 (since the December 3 patch). FiveM for GTAV Legacy stays on Lua 5.4. Review your scripts for these incompatibilities:

- `global` is now a reserved word, so it can no longer be used as a variable or function name.
- The control variable of a `for` loop is read only. If your loop changes it, declare a local variable with the same name inside the loop body and change that instead.
- A chain of `__call` metamethods can have at most 15 objects.
- When `nil` is used as an error object, it is replaced by a string message.
- `_VERSION` is `"LuaGLM 5.5"`. Version checks such as `_VERSION:find('5.4')` fail, so a library that refuses to load without Lua 5.4 will not load on Enhanced.

`lua54 'yes'` in the resource manifest is still accepted.

#### Pure Mode

Pure mode is now **always enabled** and can no longer be turned off.
While FiveM for GTAV Enhanced is in early access, graphic mods cannot be used.

#### Endpoints

`endpoint_add_tcp` and `endpoint_add_udp` now support only a **single endpoint** instead of multiple endpoints.

#### Developer Mode

The `+set moo 31337` command (used in Gen8 to enable devmode) was removed.\
Enabling devmode in the client now requires `sv_devMode true` to be set on the server side (in the server.cfg).

#### Deprecated & Compatibility Variables

The following variables exist only for backward compatibility and have no effect:

| Variable                   | Type | Default | Notes                                             |
| -------------------------- | ---- | ------- | ------------------------------------------------- |
| `onesync_enableBeyond`     | bool | `false` | Does nothing.                                     |
| `sv_enhancedHostSupport`   | bool | `false` | Not used anymore.                                 |
| `sv_protectServerEntities` | bool | `false` | Not implemented. Use `sv_entityLockdown` instead. |

---

### New Configuration Variables

#### `sv_resourceFileDownloadTimeout`

The timeout in milliseconds for downloading resource files over HTTP. If the download does not complete within this time, it will be canceled.

| Property | Value                       |
| -------- | --------------------------- |
| Default  | 2 minutes                   |
| Type     | `std::chrono::milliseconds` |

#### `sv_syncTickRate`

Tick rate for the sync thread. Higher values can reduce latency but increase CPU usage.

| Property | Value |
| -------- | ----- |
| Default  | 60    |
| Range    | 1-120 |

> **Note:** `sv_useAccurateSends` is deprecated. Specify the sync tick rate explicitly with `set sv_syncTickRate [1, 120]`.

---

### Lockdown Mode Changes

- New lockdown mode: **`full`**, disables dummy object creation.
  - *Dummy objects:* objects on the map which are created dynamically from clients.
- In **relaxed** lockdown mode, population entities can only be spawned if the world grid is owned by the player.

For more information on lockdown modes, see [Entity lockdown](/docs/scripting-reference/onesync/#entity-lockdown) and the [SetRoutingBucketEntityLockdownMode](/natives/?_0xA0F2201F) native.

---

### State Bags & Replication

- State bags will only fire callbacks if the entity exists.
- Replicated values are only replicated if explicitly set.

---

### Gamebuilds

FiveM for GTAV Enhanced currently supports only the latest gamebuild (The Kortz Center Heist).
This gamebuild is loaded by default if no other gamebuild is specified.
If you wish to load the base game without any DLCs you can do so by setting `sv_enforceGameBuild 1` in the server.cfg.

For more information on gamebuilds, see [Gamebuilds](/docs/server-manual/server-commands/#sv_enforcegamebuild-build).

### File Name Changes

In FiveM for GTAV Enhanced, some server files are named differently. The `server.7z` / `fx.tar.xz` archive is named `cfx-server_win_x64` / `cfx-server-linux_x64`, and the `FXServer.exe` executable is named `cfx-server.exe`.
