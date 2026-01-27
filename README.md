# OrgCentri v1.1.0 - The "Genesis" Release
**The Local-First Governance Platform for Salesforce.**  
Secure. Private. Zero Latency.

---

### 📥 Download OrgCentri v1.1.0
| Platform | Installer | Architecture |
| :--- | :--- | :--- |
| 🍎 **macOS** | [**Download for Mac**](https://github.com/pchavali09/orgcentri-releases/releases/latest/download/OrgCentri-Mac.dmg) | Universal (Apple Silicon M1/M2/M3 + Intel) |
| 🪟 **Windows** | [**Download for Windows**](https://github.com/pchavali09/orgcentri-releases/releases/latest/download/OrgCentri-Windows.exe) | x64 |

> **⚠️ Note on Security:**  
> OrgCentri runs **100% locally** on your machine. Your Salesforce data is stored in an encrypted SQLite database on your device and **never sends data to our cloud**.

---

### 🚀 Release Highlights

#### 🤖 Agentforce & Prevention Intelligence
*   **"God Mode" Detector:** Flags AI Agents with excessive permissions (e.g., Modify All Data).
*   **Preventative Grading:** Scores Prompts (A-F) on efficiency and grounding quality.
*   **Einstein Bot Audit:** Deep scans bot dialog logic to find "Dead Ends" (interactions that stop abruptly) and "Hanging Interactions" (wait states with no prompt).
*   **Remediation Plans:** One-click script generation to fix identified gaps.

#### 🔐 Security & Identity Hygiene
*   **Hardened App Audit:** Scans all Connected Apps for missing IP restrictions, weak refresh token policies, and admin-approval gaps.
*   **Platform Protocol:** Verifies 10 critical Session Settings (HSTS, Clickjack Protection, Force Relogin).
*   **Ghost Admin Hunter:** Identifies "System Administrator" users who haven't logged in for 90+ days.
*   **License FinOps:** Calculates potential savings from inactive user licenses.

#### 🧬 Permission Intelligence
*   **Deterministic Classification:** Categorizes every Profile & Permission Set into 5 verdicts:
    *   **EMPTY:** 0 permissions.
    *   **REDUNDANT:** 100% duplicate of another profile.
    *   **UNASSIGNED:** 0 active users.
    *   **UNIQUE:** Distinct permissions.
    *   **FUNCTIONAL:** Healthy.
*   **Similarity Engine:** Detects "Near Duplicates" (95-99% match) to identify consolidation opportunities.

#### ⚡ Zero Latency Architecture
*   **Change Intelligence (Time Machine):** Every sync creates a snapshot. Instant diff checks between any two points in time.
*   **Local-First Speed:** Powered by `better-sqlite3` with WAL mode. Search your entire metadata cache in milliseconds.
*   **Encrypted at Rest:** All tokens secured via OS-native vaults (Keychain/DPAPI).
