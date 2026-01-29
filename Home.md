# YUCP Developer Tools

![Banner](https://github.com/user-attachments/assets/6dea7162-678b-45a7-ac66-9e393fd63d3d)

Welcome to the **YUCP Developer Tools** documentation wiki! This comprehensive toolset is designed for Unity developers working with VRChat avatars and packages, providing powerful features for package management, avatar workflows, and asset optimization.

## Quick Start

### Installation

**Via VCC (Recommended)**
1. Add the VPM repository: `https://dev.vpm.yucp.club/index.json`
2. Open your project in VRChat Creator Companion
3. Click "Manage Project" → Find "YUCP DevTools" → Click "+" to install
4. YUCP Components will be installed automatically as a dependency

**Manual Installation**
- Download the latest `.unitypackage` from [Releases](https://github.com/Yeusepe/YUCP-Dev-Tools/releases)
- Import into your Unity project
- Install [YUCP Components](https://vpm.yucp.club/) as a dependency

### Requirements
- Unity 2022.3 or later
- [YUCP Components](https://vpm.yucp.club/) >= 0.2.9
- VRChat SDK3 Avatars
- VRCFury

### Optional Dependencies
- **Unity FBX Exporter** - Required for Kitbash synthetic base generation (`com.unity.formats.fbx`)
- **ConfuserEx** - Automatically downloaded when obfuscation is first used

---

## Core Tools

### [Package Exporter](Package-Exporter)
Powerful Unity package export tool with advanced features:
- **Profile-Based Workflow** - Save and reuse export configurations
- **Version Management** - Auto-increment with custom versioning rules
- **Assembly Obfuscation** - ConfuserEx integration with preset system
- **Derived FBX Export** - Export FBX variants as binary patches using HDiff
- **Kitbash System** - Build synthetic FBX from multi-source recipes
- **Package Signing** - Certificate-based package authentication
- **Dependency Management** - Auto-detect VPM and Unity dependencies
- **Bulk Operations** - Export multiple profiles simultaneously

**Getting Started**: `Tools > YUCP > Package Exporter`

---

## Documentation Pages

### Main Features
- **[Package Exporter](Package-Exporter)** - Complete guide to the package exporter tool
  - Window layout and navigation
  - Creating and managing export profiles
  - Advanced features (obfuscation, derived FBX, signing)
  - Keyboard shortcuts and tips

### Coming Soon
- **Avatar Tools Guide** - Avatar uploader documentation
- **Model Revision Manager** - Variant management guide
- **Texture Array Builder** - Asset building workflows
- **Kitbash System** - Advanced multi-source FBX assembly
- **Custom Version Rules** - Creating custom versioning patterns

---

## License

MIT License - See [LICENSE.md](https://github.com/Yeusepe/YUCP-Dev-Tools/blob/main/LICENSE.md)

**Made with ❤️ by YUCP Club**