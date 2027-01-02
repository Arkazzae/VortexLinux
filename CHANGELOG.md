# Changelog

What changed in each Vortex for Linux release, newest first. Describe changes
under *Unreleased* as they land. When `pkgrel` is bumped, the release workflow
moves those notes into a section named after the package revision
(`<Vortex version>-<package release>`), commits it and uses it as the GitHub
release notes; `scripts/changelog.py release --revision <revision>` does the
same by hand. The unattended update job writes its own section when it
publishes a new Vortex version, taking any pending notes with it.

## Unreleased

## 2.12.0-5 - 2027-01-02

- Fallout 4 and Skyrim Special Edition now use their own Wine prefix when the
  Creation Kit is installed next to them. Vortex took the Creation Kit's prefix
  instead, so it reported missing INI files, and F4SE and SKSE started the game
  with the wrong settings and saves. Your load order moves over by itself. Saves
  and INI changes from that time stay in `steamapps/compatdata/1946160`
  (Fallout 4) or `1946180` (Skyrim): copy what you need to the same place in
  `377160` or `489830`. (#59)
- The *Multiple versions installed* filter in the Mods table now shows every mod
  with a version dropdown, also when the other version is only a downloaded
  archive. (#52)

## 2.12.0-4 - 2026-12-31

- The AppImage now really starts again when Vortex restarts itself, for example
  after you add a game that needs an extension. 2.12.0-3 stopped with "Cannot
  mount AppImage, please check your FUSE setup" instead. (#57)

## 2.12.0-3 - 2026-12-31

- Gothic 1 Remake can now be added and managed, and so can other games whose
  Nexus Mods extension uses the game's AppData folder. Those extensions know the
  folder only on Windows, so Vortex said the game "was not found in the game
  store" or stopped with "unbound variable `appDataLocal`". (#54)
- The AppImage now starts again when Vortex restarts itself, for example after
  it installs support for a game. Before, it only closed. (#54)
- The Mods page's *Multiple versions installed* filter now shows only mods that
  have more than one version installed. It also listed every separate file of a
  mod page, such as an optional addon next to the main file. (#52)
- Switching between Bethesda games no longer reports the INI files of the new
  game as "missing or not writeable". Vortex looked for them in the Wine prefix
  of the previous game. For the same reason it skipped the profile's own game
  settings and didn't restore the profile's plugin list. (#56)
- Vortex now creates a missing main INI such as `Skyrim.ini` from the defaults in
  the game folder, as the game's launcher does. It can be missing when a game
  starts without its launcher, for example on a Steam Deck. (#56)

## 2.12.0-2 - 2026-12-16

- Windows tools of a Steam game now start when Steam is installed from Flatpak
  or Snap. Proton stopped them with an "Assertion failed!" message from
  steam.exe, because it looks for Steam's files in your home folder and those
  installs keep them elsewhere. (#50)
- Vortex now runs as a native Wayland app in a Wayland session. On COSMIC a
  maximized window no longer reaches past the right and bottom edges of the
  screen. `VORTEX_OZONE_PLATFORM=x11` brings back the previous XWayland mode.

## 2.12.0-1 - 2026-12-10

- Update to Vortex 2.12.0.
- Keep version detection for native .NET games, the staging folder default and
  deployment manifests kept in a Wine prefix working with the new upstream code.
- Settings no longer fail to open for a game its launcher has in more than one
  Wine prefix, such as a game added to two bottles in Bottles. The Wine page,
  where you choose the prefix, stays available.
- Windows tools of a Steam game that runs on Proton 6.3, 5.13 or an older
  version now start. Vortex couldn't match the names Steam gives those versions
  and said the selected Proton version was not installed.
- Windows tools that Vortex starts for a game through Proton, Wine, Heroic,
  Lutris or Bottles no longer inherit the location of Vortex's own Linux .NET
  runtime. With it, a Windows .NET program looks for its runtime there and
  can't find it.

## 2.11.0-3 - 2026-12-07

- Vortex now says when it doesn't know a Windows game's Wine prefix, or only
  falls back to Wine's default one, and takes you to Game settings, Wine, to
  choose it. Until then, mods for AppData or Documents can't be installed
  correctly, and some game extensions, such as the one for Clair Obscur:
  Expedition 33, only said the game, staging folder and AppData were on
  different drives. (#42)
- Purging hardlink deployments no longer hangs for minutes on games with deeply
  nested folders, such as Cyberpunk 2077. Deploying after removing mods was
  slowed down the same way. (#44)
- The global save list of Skyrim and other Gamebryo games no longer mixes in the
  saves of profiles that keep their own saves.

## 2.11.0-2 - 2026-11-27

- Hardlink and move deployment no longer refuse games that put their mods in
  the Proton prefix, such as Baldur's Gate 3, when the staging folder is on the
  same drive as the prefix. The suggested staging folder is on that drive too.
  (#37)
- Baldur's Gate 3 mods that keep their Generated, Public or Data folder inside
  another folder, such as Upscaled Tattoos and Makeup, no longer end with
  "Installation canceled". (#38)
- Building the package again for the same Vortex version no longer leaves out
  the hash worker, which made archives added by hand fail to hash. (#39)
- Skyrim Special Edition and other Gamebryo games now open and list saves in the
  selected Wine or Proton prefix. This also covers profile-specific saves. (#40)

## 2.11.0-1 - 2026-11-19

- Update to Vortex 2.11.0 and use its Linux dashboard disk-space support.
- Keep download recovery and Linux release notifications working with the new upstream code.
- Build native modules against the Electron version in the upstream dependency catalog.

## 2.10.1-2 - 2026-11-09

- Game settings has a Wine tab for Windows games: it shows the prefix Vortex
  uses and where it came from, and you can choose another folder. Vortex checks
  that the folder is a prefix before using it. Steam, Heroic, Lutris and Bottles
  still start their games in their own prefix, so a different folder there only
  moves the game's INI and plugin files and where tools run. The error message
  used to point at a button on the Dashboard that the current layout doesn't
  have. (#22)
- Steam games whose Proton prefix is in another Steam library than the game,
  for example after moving the game to an SD card, no longer fail with "Wine
  prefix is unavailable" or "Proton version is not installed". A game that really
  has no prefix yet now gets a message asking to start it once from Steam.

## 2.10.1-1 - 2026-11-05

Automatic update to Vortex 2.10.1, published after the usual checks passed. Upstream commit `0514276ed038745a059cf5230b289df6b576c87d`. The Linux patches and packaging are unchanged since 2.10.0-1.

## 2.10.0-1 - 2026-11-04

- Vortex 2.10.0. Some of our Linux fixes are part of Vortex itself now
  (finding the drive a folder is on, suggesting a staging folder on a mounted
  drive), so the patches that carried them got smaller.
- Choosing "import" for a file changed outside Vortex no longer leaves a
  `.vortex-import` folder in the staging folder, which Vortex then offered to
  add as a mod.
- Windows .NET programs started through Wine no longer inherit the location of
  the Linux .NET runtime that the AppImage and the packages bring, which could
  keep them from finding their own runtime.
- Game extensions that use Node's `fs` directly now find files in Documents
  and `%APPDATA%` where Vortex's own file functions put them: in the game's
  Proton prefix when the prefix has that folder. The Witcher 3 could not save
  its load order (`mods.settings`) because of this.
- Native packages for Debian, Ubuntu, Fedora and openSUSE: releases now
  include `vortex-linux_<version>_amd64.deb` for Ubuntu 24.04 or newer and
  Debian 13 or newer, and `vortex-linux-<version>-x86_64.rpm` for Fedora 43 or
  newer, openSUSE Leap 16 and Tumbleweed. apt, dnf or zypper install Vortex with
  its dependencies and an app menu entry. Like the AppImage, the packages bring
  their own .NET runtimes.

## 2.9.1-1 - 2026-10-27

Automatic update to Vortex 2.9.1, published after the usual checks passed. Upstream commit `c80326367cbe6d96621ad6cf4a5488ef49bac110`. The Linux patches and packaging are unchanged since 2.9.0-5.

## 2.9.0-5 - 2026-10-23

- Plugin management writes `plugins.txt` and `loadorder.txt` into the game's
  Proton or Wine prefix again. Vortex 2.9.0 rewrote that code to use Node's
  file system directly, which skipped the Linux folder mapping, so the files
  ended up in `~/Local/<game>` and the game loaded no plugins. A `Plugins.txt`
  the game left behind in a different letter case is renamed, so it can't
  shadow Vortex's list on a case-sensitive disk. (#31)

## 2.9.0-4 - 2026-10-23

- Experimental: games installed through Lutris' Wine runner are recognised.
  Point Vortex at the game folder and it deploys into the game's Lutris prefix,
  starts the game through Lutris and runs modding tools with the game's Wine
  build. GOG and Epic games from Lutris' services are also found when a game
  extension looks them up by store ID.
- Experimental: games installed in a Bottles bottle are recognised the same
  way. A game folder inside a bottle, or one holding a program added to a
  bottle, uses that bottle as its prefix, starts through `bottles-cli` and runs
  tools with the bottle's runner.
- The 2.6.2 recipe carries the Linux fixes from 2.8.2-3 through 2.9.0-3:
  extension config paths, deployment preflight and target logging, extensions
  behind a symlinked home, differently cased game paths, backslash archive
  paths, nxm:// links from the AppImage, mixed-case deployment folders and the
  default Wine prefix. The 1.16.9 recipe gets the last three. (#16, #20, #22)
- Building the package, also with the 1.16.9 and 2.6.2 recipes, no longer
  downloads QuickBMS from altervista.org: the server refuses the download and
  on some networks the request hung until the build was interrupted. The
  "Build a selected Vortex version" workflow works again on a fork; Git refused
  to read the checkout inside the build container. (#24)

## 2.9.0-3 - 2026-10-23

- A game added by hand, outside Steam and Heroic, runs in Wine's default
  prefix (`$WINEPREFIX` or `~/.wine`) instead of failing with "The game's Wine
  prefix is unavailable". The message now also says where to set a different
  prefix: edit the game on the Dashboard, Environment Variables. (#22)

## 2.9.0-2 - 2026-10-22

- Mods whose archives use Windows backslashes between folders install
  correctly. Vortex can also remove a leftover `.installing` folder, and mods
  that earlier releases installed with backslashes in their file names, instead
  of reporting them as "open in another application". (#16)
- Folders that mods spell in different case, such as `textures` and
  `Textures`, are deployed into one folder. Vortex created both when it linked
  their files at the same time, and the game found only one of them. (#20)

## 2.9.0-1 - 2026-10-19

- Vortex 2.9.0.
- LOOT uses the native binding that now comes with Vortex itself instead of
  one built from libloot's sources, so building the package no longer needs
  Rust. It is the same libloot version, 0.29.6.
- Mods whose archives use Windows backslashes between folders, such as
  Appearance Runtime Plugin for Cyberpunk 2077, install into those folders
  instead of as one file named after the whole path. (#16)
- The AppImage handles "Mod Manager Download" links from the Nexus Mods
  website. With "Handle Nexus Links" on, it adds its own hidden desktop entry
  for nxm:// links, since an AppImage installs none. (#18)

## 2.8.2-4 - 2026-10-16

- Extensions you install work when the Vortex settings folder is reached
  through a symlink, such as `/home` on Fedora Atomic or a `~/.config/Vortex`
  moved to another disk. They can load the modules bundled with Vortex (Elden
  Ring failed with "Cannot find module 'turbowalk'"), and an error in one shows
  the extension error notice instead of closing Vortex. (#14)
- Game files that an extension names in a different letter case from the
  install are found, such as Elden Ring's executable in its `Game` folder, so
  the game is recognised, starts and reports its version. (#15)

## 2.8.2-3 - 2026-10-15

- The AppImage embeds AppImageUpdate information and every release now ships a
  `.zsync` file, so Gear Lever, AppImageLauncher and `appimageupdatetool` can
  update it in place. (#13)
- The AppImage bundles AppStream metadata, and its `X-AppImage-Version` carries
  the package revision instead of just the Vortex version.
- Deploying a Windows-only mod type such as Local AppData config no longer
  creates an empty copy of the target folder on the Linux side; the files were
  already going into the Proton prefix, and `vortex.log` now records which
  folder each mod type deploys to. (#11)
- Vortex 1.16.9 and 2.6.2 can be built on demand from `recipes/` for
  collections that need an older Vortex. These pinned builds never update.
- Links and the in-app release check point at the renamed VortexLinux
  repository.
- Releases get their notes from this changelog.

## 2.8.2-2 - 2026-10-14

- Game extensions that read or write `%LOCALAPPDATA%`, `%APPDATA%` or
  `Saved Games` paths through Node's `fs` are redirected into the selected
  game's Proton profile, so config and save mod types deploy there.
- Deployment stops with a clear message before linking anything when a mod
  type has no target folder.

## 2.8.2-1 - 2026-10-13

Automatic update to Vortex 2.8.2.

## 2.8.1-1 - 2026-10-12

Automatic update to Vortex 2.8.1.

## 2.8.0-2 - 2026-10-10

- Proton config paths resolve correctly for deployment and purge.
- The AppImage runtime checks run reliably on a clean Ubuntu container.

## 2.8.0-1 - 2026-10-07

Vortex 2.8.0 with the Linux patches ported to the new release. Earlier
releases are described on their GitHub release pages.
