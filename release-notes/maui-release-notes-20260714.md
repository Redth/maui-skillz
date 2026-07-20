# .NET MAUI Workload Release Notes - July 14, 2026

> **Date:** July 14, 2026  
> **Source:** NuGet.org

This document provides version information for .NET MAUI and related platform workloads for this release.

⬅️ [Back to Release Notes Index](maui-release-notes.md)

---

# .NET 11 (Preview 6)

## Workloads

**Workload Set:** [Microsoft.NET.Workloads.11.0.100-preview.6 @ 11.0.100-preview.6.26364.2](https://www.nuget.org/packages/Microsoft.NET.Workloads.11.0.100-preview.6/11.100.0-preview.6.26364.2)

## Installation

```bash
dotnet workload update --version 11.0.100-preview.6.26364.2
# Or install specific workloads
dotnet workload install maui ios maccatalyst android --version 11.0.100-preview.6.26364.2
```

### Recommended Tools:
- Xcode: 26.6
- Java JDK: 21.0.8
- Android API-36

<details>
<summary><h3>Workload Versions</h3></summary>

| Workload | Full ID | Version | SDK Band | Links |
|----------|---------|---------|----------|-------|
| **MAUI** | Microsoft.NET.Sdk.Maui | 11.0.0-preview.6.26360.8 | 11.0.100-preview.6 | [NuGet](https://www.nuget.org/packages/Microsoft.NET.Sdk.Maui.Manifest-11.0.100-preview.6/11.0.0-preview.6.26360.8) · [Releases](https://github.com/dotnet/maui/releases) |
| **iOS** | Microsoft.NET.Sdk.iOS | 26.5.11720-net11-p6 | 11.0.100-preview.6 | [NuGet](https://www.nuget.org/packages/Microsoft.NET.Sdk.iOS.Manifest-11.0.100-preview.6/26.5.11720-net11-p6) · [Release](https://github.com/dotnet/macios/releases/tag/dotnet-11.0.1xx-preview6-11720) |
| **Mac Catalyst** | Microsoft.NET.Sdk.MacCatalyst | 26.5.11720-net11-p6 | 11.0.100-preview.6 | [NuGet](https://www.nuget.org/packages/Microsoft.NET.Sdk.MacCatalyst.Manifest-11.0.100-preview.6/26.5.11720-net11-p6) · [Release](https://github.com/dotnet/macios/releases/tag/dotnet-11.0.1xx-preview6-11720) |
| **Android** | Microsoft.NET.Sdk.Android | 37.0.0-preview.6.59 | 11.0.100-preview.6 | [NuGet](https://www.nuget.org/packages/Microsoft.NET.Sdk.Android.Manifest-11.0.100-preview.6/37.0.0-preview.6.59) · [Release](https://github.com/dotnet/android/releases/tag/37.0.0-preview.6.59) |
| **tvOS** | Microsoft.NET.Sdk.tvOS | 26.5.11720-net11-p6 | 11.0.100-preview.6 | [NuGet](https://www.nuget.org/packages/Microsoft.NET.Sdk.tvOS.Manifest-11.0.100-preview.6/26.5.11720-net11-p6) · [Release](https://github.com/dotnet/macios/releases/tag/dotnet-11.0.1xx-preview6-11720) |
| **macOS** | Microsoft.NET.Sdk.macOS | 26.5.11720-net11-p6 | 11.0.100-preview.6 | [NuGet](https://www.nuget.org/packages/Microsoft.NET.Sdk.macOS.Manifest-11.0.100-preview.6/26.5.11720-net11-p6) · [Release](https://github.com/dotnet/macios/releases/tag/dotnet-11.0.1xx-preview6-11720) |

</details>

<details>
<summary><h3>MAUI NuGet Packages</h3></summary>

The following NuGet packages are the core .NET MAUI libraries. The **Implicit Version** is bundled with the workload, while **Latest Version** may be newer due to out-of-band releases.

| Package | Implicit Version | Latest Version |
|---------|------------------|----------------|
| **Microsoft.Maui.Controls** | [11.0.0-preview.6.26360.8](https://www.nuget.org/packages/Microsoft.Maui.Controls/11.0.0-preview.6.26360.8) | [11.0.0-preview.6.26360.8](https://www.nuget.org/packages/Microsoft.Maui.Controls/11.0.0-preview.6.26360.8) |
| **Microsoft.Maui.Controls.Compatibility** | Not included | [11.0.0-preview.5.26304.4](https://www.nuget.org/packages/Microsoft.Maui.Controls.Compatibility/11.0.0-preview.5.26304.4) |
| **Microsoft.Maui.Essentials** | [11.0.0-preview.6.26360.8](https://www.nuget.org/packages/Microsoft.Maui.Essentials/11.0.0-preview.6.26360.8) | [11.0.0-preview.6.26360.8](https://www.nuget.org/packages/Microsoft.Maui.Essentials/11.0.0-preview.6.26360.8) |
| **Microsoft.Maui.Graphics** | [11.0.0-preview.6.26360.8](https://www.nuget.org/packages/Microsoft.Maui.Graphics/11.0.0-preview.6.26360.8) | [11.0.0-preview.6.26360.8](https://www.nuget.org/packages/Microsoft.Maui.Graphics/11.0.0-preview.6.26360.8) |
| **Microsoft.Maui.Maps** | [11.0.0-preview.6.26360.8](https://www.nuget.org/packages/Microsoft.Maui.Maps/11.0.0-preview.6.26360.8) | [11.0.0-preview.6.26360.8](https://www.nuget.org/packages/Microsoft.Maui.Maps/11.0.0-preview.6.26360.8) |

`Microsoft.Maui.Controls.Compatibility` is not included in the Preview 6 workload manifest. Preview 5 remains the latest published version of that package.

</details>

<details>
<summary><h3>Native Tool & SDK Compatibility</h3></summary>

#### Apple (iOS, Mac Catalyst, tvOS, macOS)

| Tool | Min Version | Recommended Version |
|------|-------------|---------------------|
| **Xcode** | ≥ 26.6 | 26.6 |

#### Java JDK (Android)

| Tool | Min / Required Version | Recommended Version |
|------|-------------------------|---------------------|
| **Java JDK** | ≥ 21.0 and < 22.0 | 21.0.8 |

#### Android SDK Packages (Required)

| SDK Package | Description |
|-------------|-------------|
| **`build-tools;36.0.0`** | Android SDK Build-Tools 36 |
| **`cmdline-tools;19.0`** | Android SDK Command-line Tools (latest) |
| **`platforms;android-36`** | Android SDK Platform 36 |
| **`platform-tools`** | Android SDK Platform-Tools 36.0.0 |

#### Android SDK Packages (Optional)

| Package | Description |
|---------|-------------|
| `emulator` | Android Emulator (recommended 36.2.12) |
| `ndk-bundle` | NDK (recommended 27.2.12479018) |
| System Images | Google APIs ARM 64 v8a / x86_64 (`system-images;android-36.1;google_apis;...`) |

#### MAUI Windows Dependencies

| Dependency | Minimum Version | Recommended |
|------------|-----------------|-------------|
| **Windows App SDK** | ≥ 1.8.251106002 | 1.8.251106002 |
| **Windows SDK Build Tools** | ≥ 10.0.26100.4654 | 10.0.26100.4654 |
| **Win2D** | ≥ 1.3.2 | 1.3.2 |
| **WebView2** | ≥ 1.0.3179.45 | 1.0.3179.45 |

</details>

---

# Reference

## Version Notation

| Notation | Meaning |
|----------|---------|
| `[21.0,22.0)` | ≥ 21.0 AND < 22.0 |
| `[26.6,)` | ≥ 26.6 (no upper bound) |

For more information, see the [.NET Workload Sets documentation](https://learn.microsoft.com/dotnet/core/tools/dotnet-workload-sets).

## Platform GitHub Repositories

| Platform | Repository | Releases |
|----------|------------|----------|
| MAUI | [dotnet/maui](https://github.com/dotnet/maui) | [Releases](https://github.com/dotnet/maui/releases) |
| iOS, Mac Catalyst, tvOS, macOS | [dotnet/macios](https://github.com/dotnet/macios) | [Releases](https://github.com/dotnet/macios/releases) |
| Android | [dotnet/android](https://github.com/dotnet/android) | [Releases](https://github.com/dotnet/android/releases) |

> NOTE: macios releases may not use exact versions in their name/tag. For Preview 6, the matching release tag is `dotnet-11.0.1xx-preview6-11720`.
