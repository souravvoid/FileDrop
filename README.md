# PeerLink (Filedrop)

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Java Version](https://img.shields.io/badge/Java-21%2B-blue.svg)](https://www.oracle.com/java/technologies/downloads/)

PeerLink is a lightweight, high-performance, serverless, peer-to-peer (P2P) file transfer application built with Java 21, JavaFX, and modern cryptography. It allows users to securely share files of any size over a Local Area Network (LAN) with zero configuration.

---

## 🚀 Key Features

- **Serverless LAN P2P**: Direct socket connections between peers.
- **Enterprise Security**: ECDH (secp256r1) key exchange with AES-256-GCM encryption.
- **Modern UI**: Dark Mode interface with smooth hover effects and micro-animations.
- **Scalable I/O**: Built with Java 21 Virtual Threads for high performance.
- **Native Packaging**: Available as AppImage, DEB, RPM, and EXE/MSI installers.

---

## 📦 Installation & Usage

### Linux
- **AppImage**: `chmod +x PeerLink-1.0.0-x86_64.AppImage && ./PeerLink-1.0.0-x86_64.AppImage`
- **DEB (Ubuntu/Debian)**: `sudo dpkg -i PeerLink-1.0.0.deb`
- **RPM (Fedora/RHEL)**: `sudo dnf install PeerLink-1.0.0.rpm`

### Windows
- **EXE**: Double-click the installer and follow the wizard.
- **MSI**: `msiexec /i PeerLink-1.0.0.msi /qn` (for silent install).

### Quick Start (Development)
```bash
git clone https://github.com/souravvoid/filedrop.git
cd filedrop
mvn clean compile exec:java -Dexec.mainClass="com.peerlink.ui.Launcher"
```

---

## 🛠️ Development

For detailed build commands, prerequisites, and packaging strategies, see [docs/DEVELOPMENT.md](docs/DEVELOPMENT.md).

---

## 🔒 Security

PeerLink implements a zero-trust design for local P2P transfers. For details on key exchange and encryption, see [docs/SECURITY.md](docs/SECURITY.md).

---

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.
