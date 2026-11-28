https://www.baizhou.jp

Core Features & Highlights
1. Beyond Browser Sandboxes: Full System Privileges
Standard HTML pages are restricted by browser sandboxes from accessing local resources directly. Powered by C++ and WebView2 as a native .exe desktop application, WDA runs with full trust and can invoke external programs directly from JavaScript.

2. Broad External Program Support
Supports invoking .exe, .bat, PowerShell, VBScript, Python, and other Windows executables or scripts, returning execution output back to JavaScript for real-time rendering in the WDA UI.

3. Local File I/O & System Administration
File System: Create, modify, and delete local files and folders freely.
Registry Access: Read and update Windows registry keys and values.
System Commands & Management: Run CMD commands, launch other .exe binaries, and use WMI or Active Directory to manage hardware, network settings, and processes.
Database Operations: By invoking SQL statements in JavaScript, you can perform data insertion, updating, deletion, querying, and transaction management, with support for SQLite and PostgreSQL.
4. UI Customization & Window Control
Provides comprehensive JavaScript window APIs to open child windows as modal or modeless dialogs, with full control over width/height, screen coordinates, and initial window state (maximized / minimized / normal).

5. Modern Web Frontend Stack
Built on a Chromium engine with full support for standard HTML, CSS, and JavaScript: build UIs rapidly with form controls, drive dynamic behavior via DOM manipulation, and style modern interfaces with CSS.

6. High Extensibility & Typical Use Cases
Extends seamlessly through external scripts and executables. Ideal for IT administrators building lightweight operations utilities, batch PC configuration tools, hardware/software inventory collectors, and internal business forms.

02
Why WDA Exists
Microsoft has announced plans to disable VBScript by default around 2027, creating a direct dependency and compatibility risk for legacy HTA (HTML Application) tools.

1. Microsoft VBScript Three-Stage Deprecation Roadmap
Stage 1 (Late 2024 onward)
In Windows 11 (24H2), VBScript became a Feature on Demand (FOD), remaining installed and enabled by default.

Stage 2 (Expected ~2027)
VBScript FOD will be disabled by default. Administrators must manually enable it in system settings to run VBScript-dependent tools.

Stage 3 (Future Releases)
VBScript dynamic link libraries (.dll) will be removed completely from Windows.

2. Impact on HTA Applications
Most legacy HTA applications rely on VBScript under the hood (such as Scripting.FileSystemObject or WScript.Shell). Once VBScript is disabled by default in 2027, existing HTA business and administration tools will fail with errors or stop working when launched on standard user machines.

Design Goal & Positioning: To provide a smooth replacement for HTA, WDA offers a clean, lightweight framework that lets you build interfaces with standard HTML + CSS + JavaScript while invoking external programs and local system resources just like HTA—without bundling hundreds of megabytes of runtime dependencies. WDA is under 3 MB, requires no extra runtime installation, and runs directly after extracting.
