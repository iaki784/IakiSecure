# IakiSecure
IakiSecure is a macOS security utility for scanning files with ClamAV and managing everyday security checks in one place.

Features
   • Run quick scans of common folders or full scans of mounted filesystems.
   • Monitor Downloads, Desktop, and Documents for file changes and scan detected files with ClamAV.
   • Generate strong passwords, store credentials in macOS Keychain, and check passwords against breach data.
   • Review macOS firewall status and see when connected over Wi‑Fi.
   • Check pasted messages for common scam indicators.

Requirements and limitations
   • Requires macOS 14 or later and ClamAV with current definitions for malware scanning.
   • Full scans may need Full Disk Access.
   • Real-time monitoring scans selected folders; it is not kernel-level malware blocking. Firewall status is informational and does not change macOS firewall rules. Scam checks are heuristic, not definitive.
   • This build is ad-hoc signed; macOS may show a security warning when opening it.
