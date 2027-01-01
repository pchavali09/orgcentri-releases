# OrgCentri v2.0.0 - Release Notes
**The Local-First Governance Platform for Salesforce.**  
Secure. Private. Zero Latency.

---

### 📥 Download OrgCentri v2.0.0
| Platform | Installer | Architecture |
| :--- | :--- | :--- |
| 🍎 **macOS** | [**Download for Mac**](https://github.com/pchavali09/orgcentri-releases/releases/latest/download/OrgCentri-Mac.dmg) | Universal (Apple Silicon M1/M2/M3 + Intel) |
| 🪟 **Windows** | [**Download for Windows**](https://github.com/pchavali09/orgcentri-releases/releases/latest/download/OrgCentri-Windows.exe) | x64 |

---
### 🚀 Release Highlights (v2.0.0)

**A new Command Center, clearer recommendations, and a view of your access before and after cleanup. After updating, sync each org once and run your scans again.**

#### Before you update
* **Mac:** this version needs macOS 13 or newer.
* **License keys are replaced by license files.** Have an old key? Contact **contact@orgcentri.ai** for your license file before you update.
* **Updated Terms (1.1):** you will be asked once to review and accept them.
* **Your orgs and snapshot history stay in place.**

#### Command Center
* **Overall org health:** one score, with a card for each module.
* **High risk counted apart:** a good score never hides a serious item.

#### Profile and Permission Intelligence
* **One recommendation per item:** Remove, Merge, Consolidate, Review, Keep or Keep For Now, with the reason and the steps.
* **Profiles, permission sets, groups and muting are judged together.**
* **Before and after:** see what people can access today and after cleanup, and whether anyone's access would change.
* **Compare** profiles or permission sets side by side.

#### Identity Intelligence
* **Idle users:** see who stopped signing in, what they can still do, and what depends on them.
* **Compare Users:** see why two people have different access.

#### Agent Intelligence
* **Agents with more access than they need,** and how to limit them.

#### Security Intelligence
* **Sign-In Methods:** see how each integration signs in, and which ones use a stored password, an outdated method or an admin user.

#### License files
* **Checked on your computer,** with no license server. Add yours in **System Configuration > License**.
* **After the 5-day trial,** Idle Users and the Profile and Permission lists with basic results stay free.

#### Security and privacy
* **Removing an org also ends its login at Salesforce,** when Salesforce can be reached.
* **User IDs saved by earlier versions are replaced with random numbers** the first time you start 2.0.0.
* **Your Salesforce data stays on your computer.** OrgCentri connects only to your Salesforce org and to GitHub to check for and download updates. While you sign in, Salesforce's own page may load other web content.

#### Windows
* **Updates:** OrgCentri tells you when a new version is out. You download and install it yourself.

---
### 🚀 Release Highlights (v1.2.9)

**Sign-in now works with passkeys and company sign-in. No changes to your data.**

#### Sign-in
* **Passkeys:** if your Salesforce account uses a passkey, OrgCentri now helps you finish signing in. When asked, choose **Open In Browser**; OrgCentri completes the connection when you return.
* **Open In Browser:** if the sign-in window seems stuck, you can continue in your web browser.
* **Clear result page:** after a browser sign-in, a page confirms whether it worked and says it is safe to close the tab.
* **Closing the window:** closing the sign-in window no longer leaves OrgCentri on "Connecting".
* **Fresh sign-in in the browser:** you choose which Salesforce user signs in each time.

---
### 🚀 Release Highlights (v1.2.8)

**A fix for Mac Keychain access and an easier way to reconnect. No changes to your data.**

**Mac users:** if macOS asks about "OrgCentri Safe Storage", click **Always Allow**. OrgCentri needs it to read your saved Salesforce login.

#### Keychain access
* **Clear guidance:** if access is not allowed, OrgCentri now tells you what happened and how to fix it. Quit, open it again and click Always Allow.
* **Your orgs and history stay in place:** you do not need to remove an org to fix this.

#### Reconnect
* **Reconnect button on every org:** sign in again from System Configuration and keep the org's name and history.
* **Clearer Remove Org warning:** it now says that scan history and snapshots are permanently deleted.
* **Better error logs:** easier for support to see what went wrong.

---
### 🚀 Release Highlights (v1.2.7)

**A new look. No changes to your data or settings, and no need to sync again.**

#### New brand
* **New logo and app icon:** OrgCentri has a new mark. You will see it on the Mac app icon, the Windows installer and shortcuts, and the taskbar.
* **OrgCentri Desktop:** the sidebar and start-up screen now show the new logo with the name "OrgCentri Desktop", with sharper text in light and dark mode.

---
### 🚀 Release Highlights (v1.2.6)

**After updating, sync your org and run the Security check again** so results use the new checks.

#### Rebuilt Security Intelligence
* **Salesforce Health Check inside OrgCentri:** see your org's Health Check score and settings, and switch between the standard baseline and your own custom baselines.
* **Connected App and token review:** each app and each user holding access tokens is listed once, with plain risk labels and a recommended action.
* **Honest results:** when something can't be read, OrgCentri shows Not Available or Partly Checked instead of a false OK, and keeps your last good result.
* **Clearer layout:** tabbed sections, wording that matches Salesforce Setup, consistent score colours, and the Health Check score on the Dashboard after each scan.

#### Reliability and safety
* **Safer sign-in to Salesforce** and stronger licence checks.
* **More reliable sync:** a failed batch is retried once, and a sync that can't finish stops with an error instead of saving partial data.
* **Offline notice:** if your licence hasn't been rechecked recently, a notice tells you.
* **One log folder:** all logs now go to a single OrgCentri folder, which makes support easier.

---
### 🚀 Release Highlights (v1.2.5)

**After updating, sync your org again** so results reflect the new analysis.

#### Smarter, more cautious advice
* **Overlap, not just identical twins:** OrgCentri looks at how much permission sets and profiles overlap, and weighs risky permissions more heavily.
* **Near-duplicates are marked Review:** you see the differences and decide.
* **Fewer Delete recommendations, more Review:** expect some earlier results to change.
* **Extra guards:** more checks before suggesting a merge, replace or delete, including licence, login restrictions and permission set group membership.

#### More reliable sync and remediation
* **No silent gaps in user data:** if user or assignment data can't be read, the sync fails with an error.
* **Expired sessions:** you're prompted to reconnect your org.
* **Safer remediation scripts and steps:** tighter checks on what is generated and when.

---

### 🚀 Release Highlights (v1.2.4)
* **Trial Period Update:** The free evaluation trial period is now 5 days.

---

### 🚀 Release Highlights (v1.2.3)

#### 🔄 Verified Over-The-Air (OTA) Updating
* **Live Update Delivery:** Seamless zero-downtime background update deployment.
* **Apple Notarization & Code Signing:** Full Gatekeeper compliance with Developer ID signatures.
* **Performance Optimizations:** Enhanced IPC event handling and worker thread efficiency.
