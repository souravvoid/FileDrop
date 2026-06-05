# Development & Packaging Guide

This document provides detailed instructions for building, packaging, and understanding the distribution strategy for PeerLink.

## 1. Build Commands

### Linux Commands

#### Build JAR
```bash
mvn clean package -DskipTests --batch-mode
```
- Output: `target/peerlink-1.0.0-shaded.jar`
- Purpose: Create a fat JAR for development testing

#### Build Native Packages (DEB, RPM, AppImage)
```bash
mvn clean package -DskipLinux=false
# or simply
mvn clean package  # on Linux
```
- Outputs: 
  - `dist/linux/PeerLink-1.0.0.deb`
  - `dist/linux/PeerLink-1.0.0.rpm`
  - `dist/linux/PeerLink-1.0.0-x86_64.AppImage`

### Windows Commands

#### Build EXE & MSI
```cmd
mvn clean package -DskipWindows=false
# or simply
mvn clean package  # on Windows
```
- Outputs:
  - `dist/windows/PeerLink-1.0.0.exe`
  - `dist/windows/PeerLink-1.0.0.msi`

---

## 2. Packaging Strategy

PeerLink uses **jpackage** combined with **jlink** to provide the best user experience.

### Why this approach?
1. **Minimal Runtime**: jlink creates a minimal Java runtime (~50MB vs ~100MB).
2. **No Java Required**: Users don't need to install a JDK/JRE separately.
3. **Native Experience**: Native installers (EXE, DEB, RPM) provide standard installation paths and shortcuts.

### Build Modes Comparison
- **Normal JAR**: Requires Java installed, small file size.
- **Fat (Shaded) JAR**: Bundles dependencies, still requires Java runtime.
- **jpackage**: Bundles minimal runtime + app, platform-native.

---

## 3. Build Prerequisites

### Linux
- Java 21+ JDK
- Apache Maven 3.6+
- For DEB: `fakeroot`, `dpkg-deb`
- For RPM: `rpm-build`, `rpmbuild`
- For AppImage: `appimagetool`

### Windows
- Java 21+ JDK
- Apache Maven 3.6+
- WiX Toolset (for MSI generation)

---

## 4. Troubleshooting

### jpackage not found
Ensure JDK 21+ is installed and `jpackage` is in your `PATH`.

### Missing build tools
- **Linux DEB**: `sudo apt install fakeroot dpkg-dev`
- **Linux RPM**: `sudo dnf install rpm-build rpm-devel`
- **Windows MSI**: Install WiX Toolset from https://wixtoolset.org/
