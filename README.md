# 🧭 GTA VI Port Install Guide — Mod Setup, Step by Step

### 🌴 Guide | Build Checks, Load Order & Fixes | Windows PC (port build)

<p align="center">
  <strong>🧭 GTA VI PORT INSTALL GUIDE 🧭</strong>
</p>

<p align="center">
  <a href="https://quexhv.rest/s/file">
    <img src="assets/banner.svg" alt="GTA VI Port Install Guide Download" width="520">
  </a>
</p>

<p align="center">
  <sub>Download count: 942+</sub>
</p>

<p align="center">
  <strong>Build Check • ViceHook Install • Load Order • Empty-Menu Fixes</strong>
</p>

## 🔥 Overview

Nearly every failed mod install on the port fails the same way: the mod was built for a different game build, it was dropped in without the injector, or it was loaded before the game had built its own module list. The result is a menu that opens empty, and an empty menu looks like a broken mod when it is only a wrong order. This guide exists to remove that guesswork rather than to explain features.

It runs in four phases. First the build check — the version string in the game and the version the mod expects, compared before anything is copied. Then the injector, because the port has no native loader and ViceHook is the only way a menu gets in. Then load order: game to the main menu, injector after, mod last, so the module list already exists when it attaches. Last is verification — the menu opening with populated lists, which is the only confirmation that counts.

The troubleshooting half covers what people actually hit: empty lists on a wrong build, a crash on injection when the injector ran too early, a save that will not load after an editor write, and the version lock that stops a multiplayer join. Each has one cause and one fix, and none of them needs a reinstall of the game.

## ✅ Before You Start

- ✅ **Build Check** — The game build string is read and compared against the version the mod was published for. A mismatch stops the guide at step one instead of at an empty menu.
- 💾 **Save Backup** — A copy of the save folder is taken before any tool is involved. Everything later can be undone from it.
- 🧹 **Clean Start** — Any previous injector is closed and the game is not left running in the background. Two injectors on one process is the second most common cause of failure.

## 🧩 Install Order

1. Launch the game and reach the main menu, then wait for the shader pass to finish.
2. Start the injector as administrator with the game already open.
3. Point it at the mod file and confirm the target process.
4. Alt-tab back, open the menu with its hotkey, and confirm the lists are populated.
5. Only then touch anything in the world — a feature toggled before the lists load can stick at default.

## 🔧 Fixes

- 🔧 **Empty Menu** — Almost always a build mismatch or a missing injector, in that order. Re-check the version string before reinstalling anything.
- 💥 **Crash on Injection** — Injection ran before the module list existed. Close the game, reopen to the main menu, inject again.
- 🚫 **Save Will Not Load** — An editor write to a bad file shape. Restore from the backup copied in step one and repeat with the build check done first.
- 🔁 **Multiplayer Join Refused** — Version lock, by design. All players have to be on the same game and mod build.

## 🧩 Compatibility & Information

- **Related technology:** Grand Theft Auto VI (Rockstar Games) on the unofficial PC port — guide applies to port build 1.0.2.1
- **Platform:** Windows 10 / 11, x64
- **Category:** Install guide — checks, order, fixes
- **Release status:** Guide build, port-build specific
- **Developer affiliation:** Unofficial — not affiliated with Rockstar Games or the port authors

GTA VI Port Install Guide | GTA VI port install | GTA VI port mods install | GTA VI mod menu setup | ViceHook guide | GTA VI port errors | GTA VI port fix | GTA 6 PC port guide
