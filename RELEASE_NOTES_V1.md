# OrgCentri v1.2.0 - Release Notes
**The Local-First Governance Platform for Salesforce.**  
Secure. Private. Zero Latency.

---

### 📥 Download OrgCentri v1.2.0
| Platform | Installer | Architecture |
| :--- | :--- | :--- |
| 🍎 **macOS** | [**Download for Mac**](https://github.com/pchavali09/orgcentri-releases/releases/latest/download/OrgCentri-Mac.dmg) | Universal (Apple Silicon M1/M2/M3 + Intel) |
| 🪟 **Windows** | [**Download for Windows**](https://github.com/pchavali09/orgcentri-releases/releases/latest/download/OrgCentri-Windows.exe) | x64 |

> **⚠️ Note on Security:**  
> OrgCentri runs **100% locally** on your machine. Your Salesforce data is stored in an encrypted SQLite database on your device and **never sends data to our cloud**.

---

### 🚀 Release Highlights (v1.2.0)

#### 🧬 Permission Intelligence & Profile Redundancy Verification
* **Subset Analysis Fix:** Fixed manual subset checks for Profile Redundancy. Explicitly fetches `createdAt` fallback timestamp when `sfdcCreatedDate` metadata is missing, restoring correct hierarchy evaluation.
* **True-State Pipeline:** Permission Intelligence pipeline hardened against SOQL injection and edge-case permission parsing issues.
* **Clustering Engine Validation:** Algorithmic validation for profile clustering and UI rendering performance.

#### 🛡️ Security & Observability Enhancements (v1.1 / v1.1.1)
* **React Router Security Patch:** Dependencies `react-router` and `react-router-dom` bumped to patch high-severity XSS and redirect vulnerabilities.
* **Flight Recorder Logging:** Persistent, centralized process logging using `electron-log` across main process and all background worker threads.
* **Lemon Squeezy Licensing:** Enterprise-grade entitlement management backed by server validation and offline Ed25519 cryptographic signatures.
* **Auto-Update System:** Configured seamless background updates via GitHub public releases repository.
