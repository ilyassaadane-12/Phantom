<div align="center">

# Phantom

**A community-maintained LiquidBounce-derived client for Minecraft 1.21.11**

[Source](https://github.com/ilyassaadane-12/Phantom) · [Issues](https://github.com/ilyassaadane-12/Phantom/issues)

</div>

## About

Phantom is a community-maintained fork based on [LiquidBounce](https://github.com/CCBlueX/LiquidBounce), using the Fabric modding toolchain. This repository contains the source code and build configuration for the project.

Phantom is not an official CCBlueX release. The upstream project and its contributors retain their original attribution.

## Requirements

- Java Development Kit (JDK) 21
- Git
- Node.js (required by the bundled theme build)

## Build

Clone the repository:

```bash
git clone https://github.com/ilyassaadane-12/Phantom.git
cd Phantom
```

On Linux or macOS:

```bash
./gradlew build
```

On Windows:

```powershell
.\gradlew.bat build
```

The build output is placed under `build/libs/`. A successful build has not been claimed until the Gradle task completes successfully in your environment.

## Development

Open the repository as a Gradle project in your IDE. To generate Minecraft sources (optional):

```bash
./gradlew genSources
```

## Upstream and licensing

This project is derived from [CCBlueX/LiquidBounce](https://github.com/CCBlueX/LiquidBounce). Original copyright notices and upstream attribution are retained in the source files.

The upstream project is licensed under the GNU General Public License v3.0. See [LICENSE](LICENSE). Modifications and distributions must comply with the applicable GPLv3 terms, including providing corresponding source code when required.

Phantom is an independent community fork and is not affiliated with or endorsed by CCBlueX.
