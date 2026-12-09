# PerWorldPluginsGUI v1.2.2 Release Notes

## 📄 Overview
**PerWorldPluginsGUI v1.2.2** updates the plugin for full **Paper/Purpur 26.4** support, removes deprecated `Plugin#getDescription()` calls in favor of Paper's modern `PluginMeta` API, and updates the author metadata to **FrostByte**.

---

## 🚀 What's New in v1.2.2

### 1. 🧩 Paper 26.4 Compatibility & Build Profile
- Updated the `v26` Maven build profile in `pom.xml` to target **`26.4`** (`26.4.build.53-alpha`) with Java 25.
- Default `v121` build (`api-version: '1.21'`) continues to work seamlessly across **Paper/Purpur 1.21.x and 26.1–26.4**.

### 2. ✨ Modern Paper `PluginMeta` API
- Replaced deprecated `Plugin#getDescription().getVersion()` in the plugin selection menu with `Plugin#getPluginMeta().getVersion()`.
- Scoped `@SuppressWarnings("deprecation")` in `CommandPluginResolver` where `PluginDescriptionFile#getCommands()` is still needed to inspect legacy `plugin.yml` commands.

### 3. 👤 Author Update
- Updated plugin author in `paper-plugin.yml` and JAR manifest `Built-By` to **FrostByte**.

---

## 📦 Installation
1. Download **`PerWorldPluginsGUI-1.2.2.jar`**.
2. Place the file into your Paper/Purpur server's `plugins/` folder.
3. Restart your server and run `/pwp` in-game to configure per-world plugin rules.
