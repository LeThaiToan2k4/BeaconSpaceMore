# Changelog

All notable changes to **Beacon More Space** for branch `Fabric-26.4` are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).

## [1.0.0] - Fabric 26.4

### Added
- Support for **Minecraft Java Edition `26.4`** on **Fabric** (verified artifact: `beaconmorespace-fabric-26.4-1.0.0.jar`).
- Explicit JVM method descriptors across `BeaconBlockEntityMixin`, `BeaconScreenHandlerMixin`, and `BeaconScreenMixin` for deterministic Mixin target resolution.

### Changed
- Updated target toolchain and dependencies to **Minecraft `26.4`** (unobfuscated Mojang mappings), **Java `25`**, **Gradle `9.9.4`**, **`net.fabricmc.fabric-loom` `1.20.2`**, **Fabric Loader `0.20.1`**, and **Fabric API `0.169.4+26.4`**.
- Migrated `BeaconScreenMixin` to Minecraft 26.4's updated GUI rendering signatures:
  - Updated `BeaconScreen#extractLabels(GuiGraphicsExtractor)` injection signature after removal of redundant cursor parameters.
  - Updated `AbstractContainerScreen#extractRenderState(GuiGraphicsExtractor)` override to read cursor coordinates from `GuiGraphicsExtractor#mouseX()` and `GuiGraphicsExtractor#mouseY()`.
- Prefixed all `@Unique` Mixin constants in `BeaconBlockEntityMixin` (`beaconmorespace$PAYMENT_TIER_KEY`) for strict cross-mod member isolation while preserving the `"PaymentTier"` saved block entity key.
- Hoisted resolved archive naming (`beaconmorespace-fabric-26.4`) in `build.gradle` for clean Gradle 9.9 task configuration and `LICENSE_beaconmorespace-fabric-26.4` packaging.
- Updated `fabric.mod.json` (`"minecraft": "~26.4"`, `"fabricloader": ">=0.20.1"`, `"java": ">=25"`) and bilingual English/Vietnamese installation docs in `README.md`.

### Fixed
- Resolved compilation failure against Minecraft 26.4 caused by `AbstractContainerScreen#extractRenderState` and `BeaconScreen#extractLabels` dropping separate `mouseX`, `mouseY`, and `deltaTicks` parameters in favor of `GuiGraphicsExtractor` state accessors.

### Removed
- Removed tracked local `org.gradle.java.home` path from `gradle.properties` for portable multi-environment builds.
