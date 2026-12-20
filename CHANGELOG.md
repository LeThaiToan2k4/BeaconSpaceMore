# Changelog

All notable changes to **Beacon More Space** for branch `Fabric-26.4.1` are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).

## [1.0.0] - Fabric 26.4.1

### Added
- Support for **Minecraft Java Edition `26.4.1`** on **Fabric** (verified artifact: `beaconmorespace-fabric-26.4.1-1.0.0.jar`).
- Dual runtime verification against Minecraft `26.4.1` client (`runClient` with strict Mixin verification) and Dedicated Server (`runServer`).

### Changed
- Updated target toolchain and dependencies to **Minecraft `26.4.1`** (unobfuscated Mojang mappings), **Java `25`**, **Gradle `9.9.4`**, **`net.fabricmc.fabric-loom` `1.20.2`**, **Fabric Loader `0.20.1`**, and **Fabric API `0.170.0+26.4.1`**.
- Verified all bytecode injection descriptors across `BeaconBlockEntityMixin` (`loadAdditional(ValueInput)`, `saveAdditional(ValueOutput)`, `applyEffects`, `createMenu`), `BeaconScreenHandlerMixin` (`BeaconMenu#<init>`, `updateEffects`), and `BeaconScreenMixin` (`extractLabels(GuiGraphicsExtractor)`, `extractRenderState(GuiGraphicsExtractor)`).
- Updated `fabric.mod.json` (`"minecraft": "~26.4.1"`, `"fabricloader": ">=0.20.1"`, `"java": ">=25"`) and bilingual English/Vietnamese installation documentation in `README.md`.
- Standardized packaged artifact and license naming for `26.4.1` (`beaconmorespace-fabric-26.4.1-1.0.0.jar`, `LICENSE_beaconmorespace-fabric-26.4.1`).

### Fixed
- Preserved cross-mod Mixin safety with zero `@Overwrite` or `@Redirect` usages, full `@Unique` `beaconmorespace$` member isolation, and strict client/server separation so Dedicated Servers never reference client GUI classes.

### Removed
- Removed obsolete `26.4` dependency constraints in favor of `26.4.1` metadata.
