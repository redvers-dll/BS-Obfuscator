<div align="center">

# BADSECTOR - BS-Obfuscator Studio

### 24-Layer C# / .NET Protection, Anti-RE & Commercial Assembly Hardening Suite

[![Platform](https://img.shields.io/badge/Platform-Windows%20Desktop-0a0a0a?style=for-the-badge&logo=data%3Aimage%2Fsvg%2Bxml%3Bbase64%2CPHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCIgZmlsbD0iI0QwRkUwMSI%2BPHBhdGggZD0iTTIgMmg5LjV2OS41SDJWMnptMTAuNSAwSDIydjkuNWgtOS41VjJ6TTIgMTIuNWg5LjVWMjJIMnYtOS41em0xMC41IDBIMjJWMjJoLTkuNXYtOS41eiIvPjwvc3ZnPg%3D%3D)](https://badsector.cc)
[![Target](https://img.shields.io/badge/Target-C%23%20%2F%20.NET%20(.EXE%20%26%20.DLL)-0a0a0a?style=for-the-badge&logo=dotnet&logoColor=D0FE01)](https://badsector.cc)
[![Pipeline](https://img.shields.io/badge/Protection-24%20Active%20Layers-0a0a0a?style=for-the-badge&logo=shield&logoColor=D0FE01)](https://badsector.cc)
[![Cloud](https://img.shields.io/badge/Cloud-Shared%20Presets%20%26%20Vault-D0FE01?style=for-the-badge&logo=icloud&logoColor=0a0a0a)](https://badsector.cc)

<p align="center">
  <b>Protect your C# and .NET applications against decompilation, tampering, and reverse engineering.</b><br/>
  Powered by a <b>24-layer obfuscation pipeline</b>, <b>3-Gate ARX string encryption</b>, <b>EH-safe control flow flattening</b>, <b>single-EXE dependency packing</b>, <b>cloud-synced presets</b>, and an automatic <b>Local Vault</b> with full symbol mapping, all inside one dark Obsidian + Neon Lime studio.
</p>

<p align="center">
  <a href="#why-bs-obfuscator">Why BS-Obfuscator</a> &bull;
  <a href="#24-layer-c--net-protection-pipeline">Protection Pipeline</a> &bull;
  <a href="#symbol-engine--advanced-modules">Symbol Engine &amp; Modules</a> &bull;
  <a href="#cloud-presets-vault--telemetry">Cloud &amp; Vault</a> &bull;
  <a href="#settings--workflow-automation">Settings</a> &bull;
  <a href="#privacy-safety--intended-use">Privacy &amp; Safety</a>
</p>

<br/>

<img src="Github1.png" alt="BS-Obfuscator Studio - Main Preview" width="100%" />

</div>

> [!IMPORTANT]
> **Commercial IP Protection & Educational Use Only:** BS-Obfuscator Studio is built for software developers, security researchers, and legitimate publishers to protect proprietary C# / .NET intellectual property against unauthorized reverse engineering and tampering. **Do not** use this software to obfuscate malware, evade security controls on unauthorized payloads, or distribute malicious binaries.

---

## Why BS-Obfuscator?

Standard .NET assemblies (`.exe` and `.dll`) expose readable class names, methods, constants, and IL logic to decompilers like dnSpy, ILSpy, or de4dot in seconds.

**BS-Obfuscator Studio** gives developers enterprise-grade protection without breaking exception handling or bloating builds:

- **24 Modular Protection Layers:** Organized into 4 clean stages (*Renamer & Resources*, *Control Flow & Math*, *Calls & Metadata*, and *Runtime Shield & Packer*) with one-click presets like `Maximum (Commercial)`.
- **EH-Safe Control Flow & MBA Math:** Flattens control flow, injects opaque predicates and junk state blocks, and transforms constants into Mixed Boolean-Arithmetic (`MBA`) equations while keeping `try/catch/finally` exception handlers intact.
- **Zero-Hassle Single-EXE Packing:** Bundle external `.NET` `.dll` dependencies (such as WinForms or Guna.UI2 libraries) directly into a single standalone `.exe`.
- **Cloud Presets & Local Vault:** Download official or community-verified configs from Badsector Cloud, and automatically archive every protected build with its `SHA-256` hash, `Seal`, and `_mapping.txt` symbol map for crash stack-trace decoding.

<div align="center">
  <img src="Studio.png" alt="BS-Obfuscator Studio - 24-Layer Pipeline" width="100%" />
</div>

---

## 24-Layer C# / .NET Protection Pipeline

Drop or browse any target `.exe`, `.dll`, or folder, pick a preset or toggle individual layers, and click **PROTECT ASSEMBLY**.

### 1. Renamer & Resources
| Layer | What It Does |
| :--- | :--- |
| **Classes & Namespaces** | Renames internal type definitions and namespaces using your chosen identifier charset scheme. |
| **Methods & Overloads** | Obfuscates method names and collapses signatures with aggressive overload renaming. |
| **Fields, Props & Events** | Renames fields, properties, and event identifiers across the assembly. |
| **Polymorphic Strings (3-Gate)** | Encrypts string literals using 3-Gate ARX polymorphic decryption at runtime. |
| **Encrypt Resources (.pak)** | Packages and encrypts embedded `.NET` resources into a protected `.pak` container. |
| **Strip Debug / PDB Info** | Removes debug symbols, `.pdb` references, and compiler metadata from the output binary. |

### 2. Control Flow & Math
| Layer | What It Does |
| :--- | :--- |
| **Control Flow Flattening** | Converts linear method bodies into switch-based state machines (**EH-safe** for `try/catch` blocks). |
| **Opaque Predicates (EH Safe)** | Inserts mathematically guaranteed branch conditions to confuse static analysis and decompilers. |
| **Junk State Blocks** | Adds unreachable/decoy state transitions inside flattened control flow graphs. |
| **Const & Float Melting** | Breaks down numeric constants and floating-point values so they cannot be read directly from IL. |
| **MBA Arithmetic (`sizeof`)** | Replaces straightforward arithmetic and constants with Mixed Boolean-Arithmetic equations and `sizeof` expressions. |
| **IL Stack Confusion** | Scrambles evaluation stack patterns to break automated IL decompilation passes. |

### 3. Calls & Metadata
| Layer | What It Does |
| :--- | :--- |
| **Hide Calls (Reference Proxy)** | Routes method calls through generated reference proxy stubs to obscure call graphs. |
| **Calli Pointers (`ldftn`)** | Replaces direct `call`/`callvirt` instructions with indirect `calli` function pointers via `ldftn`. |
| **Dynamic Delegate Proxy** | Resolves sensitive calls dynamically through runtime-generated delegate proxies. |
| **Anti-De4dot & Trap Types** | Injects signature traps and decoy types designed to crash or mislead automated deobfuscators like `de4dot`. |
| **Custom Watermark** | Embeds your custom signature attribute (e.g., `Protected-by-BADSECTOR`) into assembly metadata. |
| **Export Symbol Map (`.txt`)** | Generates a `_mapping.txt` file alongside the build so you can decode obfuscated crash stack traces later. |

### 4. Runtime Shield & Packer
| Layer | What It Does |
| :--- | :--- |
| **Anti-Tamper (`SHA-256` Seal)** | Signs the assembly with a `SHA-256` integrity seal and verifies it at runtime against binary patching. |
| **Anti-Debugger + Watchdog** | Detects attached managed/native debuggers and monitors execution continuously via a runtime watchdog. |
| **Anti-Dump (Erase PE)** | Erases sensitive PE headers from memory after startup to prevent clean memory dumping. |
| **Pack .NET DLLs** | Embeds and compresses adjacent `.NET` library dependencies (`+ Add`) into a single output executable. |
| **Caller Assembly Guard** | Validates caller identity to prevent unauthorized reflection or external assembly invocation. |
| **AV Low-Entropy & CheckSum** | Applies low-entropy resource encoding and recalculates a valid PE CheckSum to minimize false positives on commercial releases. |

<!-- Optional Protection Summary Dashboard Screenshot:
<div align="center">
  <img src="YOUR_PROTECTION_SUMMARY_IMAGE.png" alt="Graphical Protection Summary Dashboard" width="90%" />
</div>
-->

---

## Symbol Engine & Advanced Modules

### Symbol & Identifier Engine
Customize exactly how renamed symbols appear in decompilers:
- **7 Charset Schemes:** `Clean`, `Mixed`, `Cyrillic`, `JP`, `Glitch`, `Zero-W` (zero-width invisible characters), and `Alpha`.
- **Symbol Length Scale (`6 - 64 chars`):** Adjust identifier length with an instant live preview showing generated `Class` and `Method` names.
- **Aggressive Charset Toggle & Custom Watermark:** Fine-tune naming density and metadata branding per build.

<!-- Optional Symbol Engine / Decompiler Comparison Screenshot:
<div align="center">
  <img src="YOUR_DECOMPILER_COMPARISON_IMAGE.png" alt="Before & After Obfuscation in Decompiler" width="90%" />
</div>
-->

### Advanced Studio Modules
| Module | What It Does |
| :--- | :--- |
| **Single-EXE .NET DLL Packer** | Queue and embed external `.dll` dependencies directly into one portable `.exe` file. |
| **Exclusions & Type Inspector** | Inspect assembly types and define exclusion rules to skip specific classes or methods from protection. |
| **Custom C# Startup Code Injector** | Compile and hook custom C# initialization code directly into `<Module>..cctor`. |
| **Live Build Terminal & Trace** | Open a real-time diagnostic execution console to inspect every pipeline stage during compilation. |

<!-- Optional Advanced Modules Screenshots (DLL Packer / Type Inspector / Live Terminal):
<div align="center">
  <img src="YOUR_DLL_PACKER_IMAGE.png" alt="Single-EXE .NET DLL Packer" width="90%" />
</div>
<br/>
<div align="center">
  <img src="YOUR_LIVE_TERMINAL_IMAGE.png" alt="Live Build Terminal & Trace" width="90%" />
</div>
-->

### Deployment & Build Controls
- **Custom Output Path:** Defaults to `<target>_protected.exe` or any custom destination.
- **Local Presets & Reporting:** `Save Preset`, `Load Preset`, and inspect `Last Report` in one click.

---

## Cloud Presets, Vault & Telemetry

### Shared Cloud Presets & Community Configurations
- **Official & Community Presets:** Browse and apply verified configurations directly from **Badsector Cloud**, including:
  - *WinForms + Guna.UI2 Standalone Packer* (optimized for desktop UI apps with automatic `.NET` DLL packing)
  - *AV-Clean Zero False-Positive Studio* (CleanCompiler naming + low-entropy encoding + valid PE CheckSum)
  - *Badsector Maximum Commercial v2* (full 24-layer protection with 3-gate ARX strings, Dynamic Delegate Proxy, EH-safe CFF & `SHA-256` Anti-Tamper)
- **Publish & Sync:** Share your own tuned configurations to the cloud (`+ Publish Current Config to Cloud`) or sync the latest presets (`Refresh Cloud`).

<div align="center">
  <img src="Cloud%26Presets.png" alt="BS-Obfuscator - Cloud & Presets" width="90%" />
</div>

### Local Protected Binaries Vault & Build History
Every protected build is automatically archived in your personal Vault with full audit details:
- **Build Metrics:** Displays timestamp, build duration (`ms`), protected `Types`, `Methods`, `Strings`, `Consts`, `CFF` blocks, `Proxies`, and file size delta.
- **Integrity Tracking:** Stores the generated `Seal` ID and `SHA-256` hash for every output binary.
- **Quick Actions:** Jump straight to **Locate Output**, **Vault Backup**, **Symbol Map**, or **Open Vault Storage Folder**.

<div align="center">
  <img src="Vault%26History.png" alt="BS-Obfuscator - Vault & History" width="90%" />
</div>

### Studio Profile & Telemetry
Track both your **Local Vault Telemetry** (protected builds, overloaded & CFF-flattened methods, 3-Gate ARX encrypted strings, MBA equations & dynamic proxies) and **Badsector Global Network Telemetry** across all Studio clients.

<div align="center">
  <img src="Profile%26Stats.png" alt="BS-Obfuscator - Profile & Telemetry" width="90%" />
</div>

---

## Settings & Workflow Automation

Tailor the Studio interface and post-build workflow to your monitor and release pipeline:
- **Interface Zoom / UI Scaling:** Switch cleanly between `85%`, `95%`, `100% (Default)`, `110%`, and `120%` scale.
- **Automation & Vault Preferences:**
  - Automatically archive every protected binary, symbol map & config in **Local Vault**.
  - Automatically open the **Graphical Protection Summary Dashboard** popup after each build.
  - Export **Symbol Mapping File (`_mapping.txt`)** by default for crash stack-trace decoding.
  - Play a subtle system sound notification when obfuscation finishes.

<div align="center">
  <img src="Settings.png" alt="BS-Obfuscator - Settings" width="90%" />
</div>

---

## Privacy, Safety & Intended Use

- **Local-First Processing:** Your source binaries, `.dll` dependencies, and symbol maps are processed locally on your machine and stored in your personal Local Vault. Cloud sync applies only to shared configuration presets and anonymized telemetry counters.
- **Integrity & Traceability:** Every protected build records its `SHA-256` hash, `Seal`, and optional `_mapping.txt` file so commercial publishers can verify releases and decode production crash reports.
- **Authorized Software Protection Only:** BS-Obfuscator Studio is intended strictly for protecting your own or authorized commercial/educational C# and .NET software against reverse engineering. You must never use this tool to pack, obfuscate, or distribute malware or unauthorized software.

---

<div align="center">

### Want to see BS-Obfuscator Studio in action?

Explore the full **BADSECTOR** suite, live previews, and more tools on our website.

<br/>

[![Explore BS-Obfuscator at badsector.cc](https://img.shields.io/badge/EXPLORE%20FULL%20SUITE%20AT-BADSECTOR.CC-D0FE01?style=for-the-badge&labelColor=0a0a0a&logo=rocket&logoColor=D0FE01)](https://badsector.cc)

<br/><br/>

<sub>&copy; BADSECTOR &bull; <a href="https://badsector.cc">badsector.cc</a> &bull; BS-Obfuscator Studio v1.5</sub>

</div>
