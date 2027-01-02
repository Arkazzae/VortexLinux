# Linux Patches

Vortex for Linux carries 44 patches in [`patches/`](../patches/) on top of upstream Vortex (pinned at `2.12.0` in [`PKGBUILD`](../PKGBUILD)). They are applied in order with `patch -Np1` from `_patches` in `PKGBUILD`. Numbers stay fixed when a patch is retired or folded into another, which is why `0014` is absent.

Older releases in [`recipes/1.16.9/`](../recipes/1.16.9/) and [`recipes/2.6.2/`](../recipes/2.6.2/) keep their own frozen `patches/` snapshots and are not listed here.

| Group | Patches | Scope |
|---|---|---|
| [Runtime, Win32 shims, and paths](#runtime-win32-shims-and-paths) | 7 | `winapi-bindings` shims, native binaries, backslash paths, INI |
| [Wine and Proton prefixes](#wine-and-proton-prefixes) | 8 | Per-game prefix detection, user folders, Wine settings UI |
| [Stores, launching, and tools](#stores-launching-and-tools) | 6 | Steam, Heroic, Lutris, Bottles, Proton/Wine tool runners |
| [Deployment, staging, and archives](#deployment-staging-and-archives) | 11 | Hardlinks, case safety, atomic writes, purge, preflight |
| [Gamebryo and LOOT](#gamebryo-and-loot) | 4 | BSA/BA2 archives, native `libloot`, plugins, saves |
| [Extensions and downloads](#extensions-and-downloads) | 3 | Missing-dependency filtering, download recovery, symlinked roots |
| [Build, packaging, and desktop](#build-packaging-and-desktop) | 4 | Native rebuilds, container self-test, update checks, AppImage `nxm://` |
| [Upstream bug fixes](#upstream-bug-fixes) | 1 | Vortex bugs that aren't specific to Linux |

---

## Runtime, Win32 shims, and paths

Core compatibility layer that lets Windows-oriented Vortex code and extensions run on Linux without crashing on missing Win32 APIs, `.exe` paths, or case-sensitive filesystems.

### [0001 — Runtime compatibility and Win32 shims](../patches/0001-linux-runtime-compatibility.patch)

Vortex and its extensions import Windows-only `winapi-bindings`, spawn `.exe` and `.NET` helpers directly, and look up Windows-cased paths on case-sensitive filesystems. This patch adds `linuxWinapi.ts` (a `/proc`-backed shim with volume helpers), `linuxCompatibility.ts` (case-insensitive lookup, Wine `.exe`/`.NET` translation, `Z:\` argument mapping, and Mesa/EGL stderr filtering on exit `0`), and `requireRemap.ts` proxies for `winapi-bindings`, `child_process`, and `fs`. It also removes `"**/*.node"` from `asarUnpack` in `electron-builder.config.json`.

*Depends on:* `0002`, `0003`.

### [0002 — Native executable and user-path discovery](../patches/0002-linux-path-and-executable-discovery.patch)

Game extensions declare Windows `.exe` filenames even for games that ship native Linux binaries, and look for configs under native `~/Documents` instead of the game's prefix. Adds `nativeExecutable.ts` (`resolveNativeExecutable`, `resolvePlatformPath`) and `compatibilityPaths.ts` (`resolveWindowsUserPathSync`), wiring them into game discovery, verification, `getGameVersion.ts`, and `StarterInfo.ts`.

### [0012 — Extension path separators and BG3 replacer casing](../patches/0012-linux-extension-path-compatibility.patch)

Bundled and community extensions pass Windows backslashes to `path.join`, `path.normalize`, and `path.resolve`, which POSIX treats as literal filename characters. Adds `pathCompatibility.ts` and updates `monkeyPatching.ts` to convert `\` to `/` on Linux. Also fixes `game-baldursgate3`'s `installReplacer` to match `PUBLIC`/`GENERATED`/`DATA` case-insensitively without uppercasing `dataPath`.

### [0013 — `path.win32.normalize` compatibility](../patches/0013-linux-win32-normalize-compatibility.patch)

Legacy extensions call `path.win32.normalize()` on archive paths and compare the backslash output against forward-slash paths from Vortex. Extends `pathCompatibility.ts` and `monkeyPatching.ts` so `path.win32.normalize` delegates to native `path.normalize` on Linux after translating `\`.

*Depends on:* `0012`.

### [0015 — `.NET` game version detection](../patches/0015-linux-dotnet-game-version.patch)

Native Linux `.NET` games (such as Stardew Valley) ship ELF binaries or shell scripts without PE version resources, so `exe-version` fails or returns `0.0.0`. Adds `getDotNetGameVersion` in `getGameVersion.ts` to fall back to `.deps.json` manifests near the executable.

*Depends on:* `0002`.

### [0018 — Win32 INI support](../patches/0018-linux-ini-support.patch)

`vortex-parse-ini`'s `WinapiFormat` relies on `GetPrivateProfile*` and `WritePrivateProfileString` from `winapi-bindings`. Adds `linuxIni.ts` implementing all four functions—preserving comments, casing, EOL, BOM, UTF-16LE/UTF-8/Latin-1 encodings, and symlinks/hardlinks via in-place writes—and exposes them on `linuxWinapi.ts`.

*Depends on:* `0001`.

### [0034 — Case-only resolution for game and plugin paths](../patches/0034-linux-case-only-platform-paths.patch)

Resolving game installs or LOOT plugins through full prefix mapping would redirect games installed under `~/Documents` into a Wine prefix, while skipping case resolution breaks Windows-cased relative paths such as `game/eldenring.exe`. Exports `matchExistingCaseSync` from `linuxCompatibility.ts` for `nativeExecutable.ts` and `linuxLoot.ts`, and stops `resolveCaseInsensitiveSync` from remapping complete on-disk matches.

*Depends on:* `0001`, `0002`, `0020`.

---

## Wine and Proton prefixes

Maps Windows user folders (`Documents`, `AppData`, `Saved Games`) to the active game's Wine or Proton prefix, keeps Vortex's own data on the Linux host, and lets users override the prefix in settings.

### [0008 — Proton user folders and Wine environment](../patches/0008-linux-proton-user-folders.patch)

Extensions build paths from Windows environment variables and access them via `util/fs` (which bypasses `requireRemap` through `original-fs`), while Wine child processes break if they inherit Linux `APPDATA` or `DOTNET_ROOT`. Sets Linux `APPDATA`, `LOCALAPPDATA`, and `USERPROFILE` defaults in `main.ts`, expands `compatibilityPaths.ts` to cover all five Windows user roots, wraps `util/fs.ts` helpers with `resolveCaseInsensitiveSync`, and strips host profile and `DOTNET_ROOT*` variables from Wine environments.

*Depends on:* `0001`, `0002`.

### [0017 — Preserve Vortex `userData`](../patches/0017-linux-preserve-vortex-userdata.patch)

Because `appData` maps to `AppData/Roaming`, a leftover `%APPDATA%\Vortex` folder inside a Wine or Proton prefix can hijack Vortex's own staging, downloads, and state paths. Excludes `vortexUserDataPath()` (`VORTEX_USERDATA` or `{appData}/Vortex`) from `resolveWindowsUserPathSync()` in `compatibilityPaths.ts`.

*Depends on:* `0002`, `0008`.

### [0019 — Active-game prefix selection](../patches/0019-linux-game-prefix-selection.patch)

Global prefix scanning with mtime tie-breaking picked wrong prefixes or let stale host files shadow the active prefix, and volume checks tested the host filesystem instead of the prefix's drive. Adds `linux/steamLibraries.ts` (Steam roots including Flatpak/Snap, `libraryfolders.vdf`, and `appmanifest_*.acf` lookup), switches `compatibilityPaths.ts` to active-game selection with native-Linux detection and `EAMBIGUOUS`/`ENOENT` errors, resolves selected prefixes before `fs.existsSync`, and routes `volume.ts` and `getVolumePath.ts` through the resolved prefix.

*Depends on:* `0001`, `0002`, `0003`, `0008`, `0017`.

### [0025 — New game config folders in fresh prefixes](../patches/0025-linux-new-game-config.patch)

Fresh prefixes lacked game subdirectories so Vortex could not create new config folders, missing prefixes blocked unrelated host `Documents`/`~/.config` access, and prefixes with both `steamuser` and a host Wine profile triggered `EAMBIGUOUS`. Marks `Local`, `LocalLow`, `Saved Games`, and `Documents/My Games` as `gameData` in `compatibilityPaths.ts` (allowing creation of new paths inside an active prefix and limiting `ENOENT` to `gameData`), caches missing prefixes for 10 seconds, filters system accounts, and prefers `steamuser`.

*Depends on:* `0019`.

### [0030 — Extension `node:fs` prefix proxy](../patches/0030-linux-extension-config-paths.patch)

Many extensions call Node's `fs` or `fs/promises` directly instead of `util/fs`, causing config writes and partition checks to hit the Linux host instead of the active prefix. Adds `extensionFs.ts` (`wrapExtensionFs`) wired into `extensionRequire.ts` to proxy `fs` calls for extension callers only without mutating Node's shared `fs`. Also updates `compatibilityPaths.ts` to map exact Windows-only roots, symlinked user profiles, and uninitialized `AppData` directories.

Extensions that Nexus Mods generates from its Game Description Language resolve `${appDataLocal}`, `${appDataLocalLow}` and `${appDataRoaming}` only on Windows, so a game that uses them could be neither found nor managed. `gameAppData.ts` (`supplyAppDataFolders`, called from `registerGame`) passes those folders to `setup` with the discovery, and repeats the store lookup when `queryPath` fails on one of them.

*Depends on:* `0017`, `0019`, `0024`, `0025`.

### [0038 — Default Wine prefix fallback](../patches/0038-linux-default-wine-prefix.patch)

Manually added Windows games have no `store`, leaving Vortex with no prefix for their configs or tools even when plain Wine's prefix exists. Falls back to `$WINEPREFIX` or `~/.wine` (when `drive_c` is present) in `compatibilityPaths.ts` and points missing-prefix errors in `compatibilityPaths.ts` and `gameTools.ts` to Game settings → Wine.

*Depends on:* `0019`, `0021`. (Error text pairs with `0042`.)

### [0042 — Per-game Wine prefix settings UI](../patches/0042-linux-wine-prefix-setting.patch)

Users had no UI to inspect or override a game's Wine prefix and hit cryptic errors when Vortex had no prefix or only guessed `~/.wine`. Adds `winePrefixSetting.ts`, `WinePrefixSettings.tsx` (Game settings → **Wine** tab with `drive_c` and Steam `pfx` validation), and `winePrefixNotification.ts` for missing/default-prefix warnings, wired through `gamemode_management/index.ts`.

*Depends on:* `0019`, `0038`, `0039`, `0040`.

### [0043 — Steam `compatdata` across any library](../patches/0043-linux-steam-prefix-any-library.patch)

Steam can keep `compatdata/<appId>/pfx` in a different library than the game install (for instance after moving a game to an SD card), and caching a missing prefix forever prevented recovery after the game's first launch. Adds `findCompatDataPath` in `steamLibraries.ts` (picking the newest `pfx.lock` across all libraries), wires it into `proton.ts`, honors user-chosen Steam `pfx` paths in `gameTools.ts`, and expires missing predicted prefixes after `MISSING_PREFIX_RETRY_MS`.

Steam tools such as the Creation Kit install into the folder of their game but have an app id and a prefix of their own. Matching the folder alone took the first manifest in the directory, so Fallout 4 (377160) and Skyrim SE (489830) got the Creation Kit's prefix (1946160, 1946180): Vortex kept their files there and started F4SE and SKSE in it (#59). `CompatibilityGame` now carries the `steamAppId` the game's extension declares, and `gameAppFirst()` picks that app for the prefix, for tools and for Steam launches in `StarterInfo.ts`. Without a declared id the lowest one counts.

*Depends on:* `0005`, `0019`, `0021`, `0025`, `0042`.

---

## Stores, launching, and tools

Integrates Linux game launchers (Steam, Heroic, Lutris, Bottles) and routes Windows modding tools through the game's own Wine or Proton runtime.

### [0005 — Steam game launch and process tracking](../patches/0005-linux-steam-game-launch.patch)

Launching Steam games directly via Proton bypassed Steam's compatibility tool, launch options, and runtime; `startsWith` path matching confused sibling folders (`Starfield` vs `StarfieldTools`); and `ProcessMonitor` marked handed-off Steam launches as stopped immediately. Replaces `startsWith` with path-boundary `isPathInside` matching in `StarterInfo.ts`, hands Linux Steam game launches to `steamStore.launchGame` (keeping direct Proton for tools), and adds a 60-second launch grace period plus Windows-drive path matching in `ProcessMonitor.ts`.

*Depends on:* applies after `0002` in `StarterInfo.ts`.

### [0021 — Game tool runners and Proton resolution](../patches/0021-linux-game-tool-runners.patch)

Upstream's Proton tool runner only worked from `StarterInfo`, failed across multiple Steam libraries, sorted Proton versions lexicographically (`9` > `19`), and stripped double quotes from tool arguments on Linux. Rewrites `linux/proton.ts` (multi-library and `compatibilitytools.d` scanning, `compatibilitytool.vdf` manifests, default `"0"` fallback, numeric sorting, no silent substitution) and adds `linux/gameTools.ts` (`registerGameToolRunner`, `resolveGameTool`) called from `ExtensionManager.ts` (`runExecutable`) with intact Linux argument quoting. `gameToolEnvironment` gives a tool handed to Proton, Wine, or a launcher the same environment cleanup as `0008`, so it does not inherit Linux `APPDATA` or `DOTNET_ROOT`. Proton's `steam.exe` loads Steam's client library only from `$HOME/.steam/sdk64` and stops on an assertion without it, and Flatpak and Snap Steam keep that folder in their own home. `buildProtonEnvironment` therefore starts Proton in the home whose `.steam/sdk64` leads into the game's Steam installation (`steamClientHome`), or in a folder under `~/.cache/Vortex/steam-home` linking to it when Steam's own links only work inside its sandbox (#50).

*Depends on:* `0008`, `0019`.

### [0022 — Heroic Games Launcher stores](../patches/0022-linux-heroic-stores.patch)

Epic, GOG Galaxy, and Amazon launchers are Windows-only; Linux users manage those libraries through Heroic. Adds `linux/heroic.ts` and `Heroic.ts` (`HeroicStore` for `epic`, `gog`, and `amazon`), reading native and Flatpak Heroic configs, resolving prefixes, launching via `heroic://launch`, and running Windows tools via Wine, Proton+UMU, Proton, or Flatpak sandbox. Wires it into `EpicGamesLauncher.ts`, `GameModeManager.ts`, and `StarterInfo.ts`.

*Depends on:* `0019`, `0021`.

### [0026 — Wine `Z:\` path mapping for tool arguments](../patches/0026-linux-tool-file-arguments.patch)

Windows modding tools launched under Wine, Proton, or Heroic expect `Z:\...` paths in CLI arguments rather than POSIX `/...` paths. Maps `args` through `mapWineArgument` in `linux/gameTools.ts` before invoking store runners, Proton, or Wine, leaving native tools and non-path arguments unchanged.

*Depends on:* `0001`, `0021`, `0022`, `0024`, `0025`.

### [0039 — Lutris store](../patches/0039-linux-lutris-store.patch)

Adds `linux/lutris.ts` and `Lutris.ts` (`LutrisStore`, priority 70) to discover installed Wine games from native and Flatpak Lutris `pga.db` and YAML configs, resolve their prefixes, launch via `lutris:rungameid/<id>`, and run Windows tools with Lutris' configured Wine build. Registers `LutrisStore` in `GameModeManager.ts` and `StarterInfo.ts`.

*Depends on:* `0019`, `0021`, `0022` (`findProgram` in `linux/heroic.ts`).

### [0040 — Bottles store](../patches/0040-linux-bottles-store.patch)

Adds `linux/bottles.ts` and `Bottles.ts` (`BottlesStore`, priority 75) to read native and Flatpak Bottles configs (skipping `Environment === "Steam"`), parse `External_Programs`, resolve prefixes, launch via `bottles-cli run`, and run tools directly through the bottle's runner so Vortex can wait for exit. Registers `BottlesStore` in `GameModeManager.ts` and `StarterInfo.ts`.

*Depends on:* `0019`, `0021`, `0022`, `0039`.

---

## Deployment, staging, and archives

Makes mod installation, hardlink/symlink deployment, external-change handling, and purge reliable on case-sensitive Linux filesystems and across mounted drives.

### [0003 — Portable volume checks and deployment guards](../patches/0003-linux-filesystem-and-deployment.patch)

`winapi-bindings` volume calls and Win32 error codes fail on Linux, non-existent mod target folders fail pre-deploy device/write checks, unmanaging a never-deployed game fails purge, and auxiliary mod types with `undefined` deploy paths crash conflict detection. Adds `volume.ts` (`nearestExistingPath`, `assertPathWritable`, `getPathDevice`, `statfsSync`-backed `getDiskSpace`), wires it into `hardlink_activator`, `move_activator`, `stagingDirectory.ts`, and `transferPath.ts` with POSIX `ENOENT` checks, skips `purgeMods` when unmanaging a zero-mod game, and guards `undefined` `basePath` in `mod-dependency-manager/src/util/conflicts.ts`.

### [0006 — Optional INI backup purge](../patches/0006-linux-optional-ini-purge.patch)

Optional INI files that were never created on disk have no `.base` backup, which caused `ini_prep`'s `purgeChanges` to fail with `ENOENT`. Extracts `restoreIniBackup` in `ini_prep/index.ts` and ignores missing `.base` files.

### [0007 — POSIX hardlink purge](../patches/0007-linux-posix-hardlink-purge.patch)

On Linux, `turbowalk` does not populate Windows NTFS `idStr`/`linkCount`, so hardlink purge found zero matches and left deployed files behind. Adds `hardlink_activator/hardlinkIdentity.ts` (`collectHardlinkKeys`, `purgeMatchingHardlinks`) falling back to `lstat(..., { bigint: true })` `(dev, ino)` with `nlink > 1n`, and wires it into `hardlink_activator/index.ts`.

*Depends on:* applies after `0003` in `hardlink_activator/index.ts`.

### [0009 — Linux staging folder suggestions](../patches/0009-linux-staging-suggestions.patch)

Steam libraries on Linux often live on separate mounted filesystems from `userData`, breaking hardlink and move deployment out of the box. Defaults `installPathMode` to `"suggested"` on Linux in `mod_management/reducers/settings.ts`, and adds `stagingFix.ts` (`applySuggestedStagingPathIfEmpty`) so activator same-drive `fixCallback`s switch empty staging folders automatically before falling back to Settings.

*Depends on:* applies after `0003` and `0007`.

### [0011 — Case-safe deployment and inode-safe import](../patches/0011-linux-case-safe-deployment.patch)

Windows games under Wine/Proton expect case-insensitive paths on case-sensitive Linux filesystems; without forced case-insensitive normalization, mixed-case mods create duplicate sibling folders and trigger destructive external-change loops. Adds `caseInsensitive` to `getNormalizeFunc.ts` and `getDeploymentNormalizeFunc.ts` (enabled for `.exe` games across deploy/undeploy), preserves existing parent directory casing in `resolveCaseInsensitiveSync`, makes `externalChanges.ts` `"import"` copy via a temp file before unlinking, and defaults `"refchange"` to `"drop"`.

*Depends on:* `0001`, `0002`, `0008`.

### [0028 — Prefix-aware atomic config writes](../patches/0028-linux-atomic-config-writes.patch)

`tmp.file` bypasses `util/fs` prefix translation, causing temp files and atomic renames to target the Linux host instead of the Proton prefix. Resolves paths through `resolveCaseInsensitiveSync` before temp-file creation in `fsAtomic.ts` (`writeFileAtomic`, `copyFileAtomic`).

*Depends on:* `0019`, `0025`.

### [0029 — Prefix config purge and `turbowalk` fixes](../patches/0029-linux-prefix-config-purge.patch)

Raw `node:fs/promises` and `turbowalk` calls in deployment bypassed prefix translation; `turbowalk` returned `Date` for `mtime` on Linux (inflating stored timestamps 1000x); and `turbowalk`'s non-Windows fallback ignored `recurse: false`, making `postLinkPurge` `O(2^depth)`. Fixes `mtime` handling, resolves prefix paths in `LinkingDeployment.ts` and `activationStore.ts`, replaces non-Windows `postLinkPurge` walking with `node:fs/promises` `readdir`, and repairs legacy `> 1e14` manifest timestamps.

*Depends on:* `0019`, `0025`, `0028`.

### [0031 — Deployment target preflight validation](../patches/0031-linux-deployment-preflight.patch)

Deploying when a mod type's target folder is missing (such as an unavailable prefix) or changes mid-run could consume recent changes or apply stale manifests, and `turbowalk`/symlink checks missed case-mismatched staging paths. Adds `validateDeploymentTargets.ts` and runs it in `mod_management/index.ts` before manifest loading, `will-deploy`, `consumeRecentChanges`, and single-mod activation (aborting with `ProcessCanceled` and keeping `deploymentNecessary` set). Also resolves `sourcePath` via `resolveCaseInsensitiveSync` in `LinkingDeployment.ts` and `symlink_activator/index.ts`.

*Depends on:* `0001`, `0019`, `0029`.

### [0032 — Prefix resolution in `ensureDirWritableAsync` and deploy logs](../patches/0032-linux-deployment-target-paths.patch)

`fs-extra` bypasses prefix mapping, so `ensureDirWritableAsync` created empty directories on the Linux host for Windows-only targets, and deployment logs only recorded the logical host path. Resolves `dirPath` via `resolveCaseInsensitiveSync` in `util/fs.ts` (`ensureDirWritableAsync`) and logs the active prefix and resolved target path in `modActivation.ts` (`deployMods`).

*Depends on:* `0008`, `0019`.

### [0035 — Backslash archive paths and `rimraf` removal](../patches/0035-linux-backslash-archive-paths.patch)

7-Zip on Linux extracts Windows backslash archive entries as literal filenames containing `\`, and `rimraf` fails to delete them because `0012` patches `path.join` to rewrite `\` to `/`. Adds `mod_management/util/archivePaths.ts` (`splitBackslashNames`) called from `InstallManager.ts` (`buildFileList`) on Linux to split backslash names into real directories (rejecting `..` traversal), and replaces `rimraf` in `util/fs.ts` (`rimrafAsync`) with a recursive `removeTree` using raw `/` joins.

*Depends on:* interacts with `0012`.

### [0037 — Case-consistent directory creation during deploy](../patches/0037-linux-case-consistent-folders.patch)

Parallel deployment of mods spelling a new directory in different cases (`textures` vs `Textures`) raced and created duplicate folders on Linux, of which a Windows game under Wine only sees one. Normalizes `mDirCache` keys with `this.mNormalize` and serializes `fs.ensureDirAsync` calls through a promise queue (`mDirQueue`) in `LinkingDeployment.ts`.

*Depends on:* `0011`, `0029`, `0031`.

---

## Gamebryo and LOOT

Fixes Bethesda-family extensions (BSA/BA2 archives, native `libloot`, `plugins.txt`, and profile saves) for case-sensitive filesystems and Proton prefixes.

### [0016 — Gamebryo archive support on Linux](../patches/0016-linux-gamebryo-archive-support.patch)

`extensions/gamebryo-archive-support/package.json` skipped building on non-Windows, and `path.join` treated `\` separators inside BSA/BA2 archives as literal filename characters without traversal checks. Removes the `win32`-only build guard and adds `archivePath.ts` (`resolveArchiveOutputPath`) used by `ba2.ts` and `bsa.ts`.

### [0020 — Native `libloot` path and casing adapter](../patches/0020-linux-native-loot.patch)

Native Linux `libloot` opens exact paths on a case-sensitive filesystem, whereas Vortex passes lowercased plugin IDs and a host `localPath`. Adds `gamebryo_plugin_management/util/linuxLoot.ts` (`resolvePluginPaths`, `adaptLootForLinux`) and wires it into `autosort.ts` so `localPath` points into the prefix and `loadPlugins` receives on-disk casing (including `.ghost` files).

*Depends on:* `0001`, `0019`.

### [0041 — Plugin folder prefix and `plugins.txt` deduplication](../patches/0041-linux-plugin-folder-prefix.patch)

Gamebryo plugin management accesses `plugins.txt` and `loadorder.txt` via raw Node `fs`, and on case-sensitive filesystems a game-created `Plugins.txt` shadows Vortex's `plugins.txt`. Updates `gamebryo_plugin_management/util/gameSupport.ts` (`pluginPath`) on Linux to resolve through `resolveCaseInsensitiveSync` and normalize case-variant files to lowercase (backing up collisions to `.vortex_backup`).

*Depends on:* `0001`, `0019`.

### [0044 — Gamebryo save directories and INI paths](../patches/0044-linux-gamebryo-save-directories.patch)

`util.opn` and `turbowalk` bypassed prefix mapping (hitting host `~/Documents`), `turbowalk` ignored `recurse: false` on Linux (mixing per-profile saves into the global list), and Gamebryo INI files expect backslashes in `SLocalSavePath`. Adds `resolveSaveDirectory` (`node:fs/promises` `realpath`) in `profileSavePath.ts` for `openSaveDirectory` and `refreshSavegames.ts`, filters `refreshSavegames.ts` to direct children on Linux, and writes backslash-separated `SLocalSavePath` values in `applySaveSettings()`.

`local-gamesettings` checks and copies a game's INI files while Vortex switches games, when path mapping still follows the previous game. It looked for them in that game's prefix, reported them as missing and skipped the profile's own game settings. Adds `resolveGameUserPath(gameId, path)` to `compatibilityPaths.ts` and `util`, which maps a path for one given game, and uses it in `mygamesPath()`. `pluginPath()` uses it too, because a switch also restores the plugin list of the new game's profile. If a required INI is missing although the game's *My Games* folder exists, `createFromDefaults()` copies the `<name>_default.ini` from the game folder, as the game's launcher does, and adds the `.base` backup that leaving the game needs.

Before `0043` picked the right Steam app, `plugins.txt` and `loadorder.txt` of a game with the Creation Kit next to it ended up in the kit's prefix, or in the host's `Local` folder when the kit had none. Without them every plugin would be disabled after the update, so `collectPluginFiles()` in `gameSupport.ts` moves them to the game's folder. It runs when Vortex reads or replaces the files of a profile, at startup and on a switch, before `PluginPersistor` opens them. The newest `loadorder.txt` wins, because only Vortex writes that file, and lists it replaces stay as `.vortex_backup`. Lists that enable no plugin never count: Vortex wrote those when it found the kit's folder empty, while the game's own folder still has the good ones. Lists from the host count only if the kit has no prefix or the game has no lists yet. `pluginPath()` also returns an unmapped host path as it is now: `resolveCaseInsensitiveSync()` maps paths for the active game, which during a switch is still the previous one.

*Depends on:* `0008`, `0019`, `0030`, `0041`.

---

## Extensions and downloads

Fixes extension loading, dependency prompts, and in-flight downloads.

### [0004 — Suppress omitted bundled-extension dependency prompts](../patches/0004-linux-extension-dependency-handling.patch)

Linux builds omit Windows-only bundled provider extensions; without filtering, Vortex prompts users on startup to install those missing dependencies. Adds `dependencyNotifications.ts` (`isActionableDependencyFailure`) and filters `checkMissingDependencies` in `extension_manager/index.ts`, while keeping third-party missing dependencies and version mismatches actionable.

### [0010 — Download state recovery after rollback](../patches/0010-download-state-recovery.patch)

If a game setup failure rolls back state while an extension-initiated download is still in flight, completion fails with "Unknown Download". Caches `rawUrls`, `modInfo`, `gameIds`, `localPath`, and `resolvedMeta` on `ActiveDownload` entries in `IPCDownloadAdapter.ts` and reconstructs the Redux download record on completion if it was dropped.

### [0033 — Symlinked extension roots (e.g. `/home` → `/var/home`)](../patches/0033-linux-symlinked-extension-paths.patch)

On distributions where `/home` symlinks to `/var/home` (such as Fedora Atomic), Vortex stores `/home/...` while Node reports `module.filename` and stack traces under `/var/home/...`, breaking `require("vortex-api")` and crash attribution for user-installed extensions. Adds `util/extensionPaths.ts` (`isInsideExtensionRoot`, `extensionInStack`) checking both logical and `realpath`-resolved roots with regex escaping, wired into `extensionRequire.ts` and `renderer.tsx`.

*Depends on:* updates `extensionRequire.linux.test.ts` from `0030`.

---

## Build, packaging, and desktop

Linux build plumbing, container smoke tests, release notifications, and AppImage protocol handling.

### [0023 — Linux native rebuild scope and Nx outputs](../patches/0023-linux-native-build.patch)

Unfiltered `electron-rebuild` fails trying to compile Windows-only native addons on Linux, and missing Nx outputs break cached builds of `hash-worker.cjs`. Adds `build/hash-worker.cjs` and `.map` to `src/main/package.json` Nx outputs, and limits `electron-rebuild` in `src/main/postinstall.mjs` on Linux to `@nexusmods/fomod-installer-native,drivelist,leveldown,xxhash-addon,@parcel/watcher`.

### [0024 — Packaged artifact self-test](../patches/0024-linux-artifact-self-test.patch)

Adds `util/linuxSelfTest.ts` (`runLinuxSelfTest`) exercising prefix INI read/write, case-insensitive resolution, `VORTEX_USERDATA` preservation, hardlink purge, Heroic discovery, and `resolveGameTool`, bundled to `ASSETS/linux-self-test.cjs` in `src/main/copy-assets.mjs` so CI and `scripts/test-package.sh` can verify built packages in clean containers.

*Depends on:* `0007`, `0017`, `0018`, `0019`, `0021`, `0022` (extended by `0026`, `0030`).

### [0027 — Linux release notifications](../patches/0027-linux-release-notifications.patch)

Upstream's Windows auto-updater cannot update Linux packages or AppImages. Disables the Windows auto-updater on Linux in `src/main/src/extensions/updater.ts`, and adds `linuxBuild.ts` (stamped with `LINUX_PACKAGE_VERSION` by `PKGBUILD`) and `linuxRelease.ts` to check `Arkazzae/VortexLinux` GitHub releases and render Linux update settings in `SettingsUpdate.tsx`.

### [0036 — AppImage `nxm://` protocol registration and restart](../patches/0036-linux-appimage-nxm-links.patch)

AppImages do not install a system `.desktop` file and mount at a different `/tmp/.mount_*` path on every run, breaking `nxm://` handler registration. Updates `util/protocolRegistration/linux/nxm.ts` to detect `process.env.APPIMAGE` (outside Flatpak) and write a `NoDisplay=true` desktop entry plus wrapper script (`unset LD_LIBRARY_PATH`, `unset LD_PRELOAD`, `exec "<appImage>" "$@"`) that updates if the AppImage is moved.

For the same reason Electron's `app.relaunch()` had no executable left to start once Vortex quit. It can't start the AppImage file either: Chromium runs its relaunch helper with `no_new_privs`, and mounting an AppImage as a normal user needs the setuid `fusermount`. `relaunch()` in `src/main/src/cli.ts` now starts the AppImage file itself, from a small bash script that closes the files it inherited from Vortex and waits for it to quit. Without the first part the new Vortex keeps the old AppImage mounted.

---

## Upstream bug fixes

Bugs in Vortex itself that show up on every platform. They wait here until upstream fixes them, and new ones go into the same patch.

### [0045 — Upstream bug fixes](../patches/0045-upstream-bug-fixes.patch)

The Mods table's *Multiple versions installed* filter counted installed mods by Nexus mod id, so separate files of one mod page, such as a main file and an optional addon, matched although each had a single version (#52). `VersionFilter` now groups the rows of the Mods table with `groupMods` (`groupBy: "file"`), as the table does for its version dropdown, so an older version that is only an archive in the downloads folder counts too. Files match as in the table: same mod id and the same `logicalFileName` without the version, or the same `newestFileId`. With `multipleEnabled: true` two enabled versions of one file still count, although the table shows them as separate rows. Mods with neither a file name nor a newest file id no longer count as versions of each other, as in the table, and the table's other limits (for example, its grouping depends on the order of the mods) apply to the filter in the same way.
