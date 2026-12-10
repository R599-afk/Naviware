# 🛡️ Naviware

Naviware is a specialized optimization utility that syncs your personalized in-game profile data through a fast, cloud-based service. It runs quietly in the background, applies your chosen configuration, and stays out of your way while you play.

---

## What's New in v1.3.0

* **Prestige and Items switches** - the Loadout tab now has on/off switches for Prestige and Items, like the Skins one. You can switch each one off on its own.
* **Items off** - also turns off add-ons, offerings and perks. You get DBD's real Bloodweb, where buying spends your real Bloodpoints.
* **Presets** - saved presets remember both switches.
* **Optional crash report** - a new checkbox on the Console tab, off by default. If DBD crashes while it is ticked, Naviware saves a report to your own Desktop. It is never sent automatically.
> Building on **v1.2.10** (license activation fix and more reliable saved settings), **v1.2.8** (updated terms and plan-specific acknowledgements), **v1.2.7** (verified updates, stricter cleanup and license reliability), **v1.2.5** (update progress popup, in-app device reset, and Naviware support links), **v1.2.4** (overlay, setup guidance, and Loadout redesign), **v1.2.3** (behind-the-scenes security and reliability improvements), **v1.2.2** (the Skins on/off toggle & Dashboard skins status), **v1.2.1** (license plans aligned to each store listing), and everything from **v1.2.0**: five preset slots, last-setup memory, the Violet Glass sidebar interface, clear plan-lock indicators, instant preset feedback, the live dashboard, and the built-in auto-updater.

---

## Usage and account risk

Naviware is unofficial and is not affiliated with the game publisher. Using unearned items, add-ons, offerings, prestige, or cosmetics can lead to account penalties, including a permanent ban; no plan or quantity setting guarantees safety.

Some equipped or saved state can remain after Naviware closes. Review the in-app terms and, for Full and Items, the usage advisory before continuing.
### Account cleanup

If you have used the affected features, complete every step with Naviware fully closed:

1. Close Naviware completely.
2. For **each item** ever used with spoofed add-ons, equip that item with add-ons you own and save. Re-equipping perks alone does not clear the separate per-item add-on history.
3. Re-equip perks you own on each character and save.

This cannot undo anything the game publisher already logged. It only stops the spoofed state from remaining on the account.

---

## Video Tutorial

Watch the Naviware setup tutorial here:
https://www.youtube.com/watch?v=i0ogUBX5dTY

---

## 💻 System Requirements

* **Windows 10 or 11 (64-bit).**
* **Administrator rights** — Naviware needs to run as Administrator (Windows will prompt you).
* **An active internet connection.**
* **No extra installs** — everything Naviware needs is built into the app. You don't have to install .NET or any other software.

---

## ⚠️ First Run: Windows / Antivirus Warning (Important)

The **first** time you open `Naviware.exe`, Windows SmartScreen or your antivirus may show a warning — for example *"Windows protected your PC"*, or your antivirus may quarantine the file. **This is a false positive. Naviware is safe to run.**

Because Naviware is a new tool that connects to our service and prepares your game session while it runs, security software that hasn't seen it before sometimes flags it out of caution. Here's how to get past it:

* **Windows SmartScreen ("Windows protected your PC"):** click **More info → Run anyway**.
* **Antivirus blocked or deleted the file (Windows Defender, Avast, Bitdefender, etc.):** add Naviware — and the folder it lives in — to your antivirus **exclusions / allow-list**, then download it again if it was removed.
* Keep `Naviware.exe` in its **own folder**, and always run it **as Administrator** (click **Yes** on the Windows prompt).

> If your antivirus keeps deleting Naviware after you allow it, make sure you added the **whole folder** to exclusions before re-downloading.

---

## ⚙️ How to Use (Step-by-Step Setup)

Prefer a video walkthrough? Watch the tutorial here: https://www.youtube.com/watch?v=i0ogUBX5dTY

> **⚠️ IMPORTANT — order matters!** Game launchers cache system settings when they open. If **Epic Games** or the **Xbox / Microsoft Store** app is opened *before* Naviware, the game may ignore it. Always follow this exact order.

1. **Close your game launcher completely.** Make sure Epic Games or the Xbox app is fully closed — check your system tray (bottom-right) and exit it if it's still running.
2. **Run `Naviware.exe`.** Click **Yes** when Windows asks for Administrator permission.
3. **Activate your license.** Enter your License Key in the popup and click **ACTIVATE**.
4. **Choose your options** on the **Loadout** tab (Prestige, Items and Skins switches, Target Prestige, Prestige Logic, Inventory Mode, Game Launch). Anything not included in your plan will appear greyed out / marked **Locked**.
5. **Click START** on the Dashboard and wait for the console to say it's ready and waiting for the game.
6. **Open your launcher** (Epic Games / Microsoft Store) and start Dead by Daylight.

That's it — Naviware applies your settings automatically once the game connects.

---

## 🧭 Navigating the App

The sidebar on the left switches between five tabs:

* **🏠 Dashboard** — your home screen. Shows live status (System, last refresh, Target Prestige) and a quick summary of your current settings. The big **START** button lives here.
* **🎛️ Loadout** — where you configure everything (Prestige, Items and Skins switches, prestige, logic, inventory amounts, auto-launch).
* **💾 Presets** — save and load up to five configuration slots.
* **🖥️ Console** — live activity log, the optional crash report checkbox, plus the **REPAIR CONNECTION** button.
* **⚙️ Settings** — overlay hotkey, Ghost Mode info, and your license key.

Your active plan is shown next to the page title (e.g. **FULL PLAN**), and the status pill (top-right) shows whether Naviware is Idle, in a lobby, in queue, or in a match.

---

## 🎛️ Settings Explained

### Loadout tab
* **Prestige switch** — turns prestige on or off. When it is off, your real prestige shows in game. *(Full plan.)*
* **Target Prestige** — the prestige level you want shown for your characters. *(Full plan.)*
* **Prestige Logic:**
  * *Raise Lower Only (Keep Higher):* if your real prestige on a character is **higher** than your Target Prestige, Naviware keeps your real level so you never appear to downgrade.
  * *Set Target on All Characters:* applies the Target Prestige to **all** characters regardless of their real level.
* **Items switch** — turns items on or off. When it is off, add-ons, offerings and perks are off too, and you get DBD's real Bloodweb, where buying spends your real Bloodpoints. *(Full / Items plans.)*
* **Inventory Mode** — how item quantities are set: **200 Each (Default)**, **Same Amount for Every Item**, or **Random Amount per Item** (min/max). *Available on Full / Items plans.*
* **Skins switch** — turns all supported skins on or off. *(Full / Skins plans.)*
* **Game Launch** — launch manually, or let Naviware request Dead by Daylight through Epic after the secure session starts. Microsoft Store users should launch from the Xbox / Microsoft Store app after pressing **START**.

### Console tab
* **Crash report checkbox** — *If DBD crashes, save a report with game and PC info to my Desktop.* Off by default. When it is ticked and DBD crashes, Naviware saves the report as a .zip file on your own Desktop. It is never sent automatically; you decide whether to share it with support.

### Settings tab
* **Overlay Key** — the hotkey that toggles the in-game overlay. Default: **`Insert`**. Choose **Custom…** and press any key to rebind it.
* **Ghost Mode** — press **`HOME`** in-game to toggle the overlay's transparency.
* **License Key** — shows the key currently activated on this device.
* **Unlink This PC** — use this only when moving your license to another PC. It works from the currently linked PC and follows the reset cooldown/limit.

### Presets tab
* **SAVE** — stores your current Loadout settings, including the Prestige and Items switches, into that slot (an on-screen `✓ Saved` confirms it).
* **LOAD** — applies the settings stored in that slot (`✓ Loaded` confirms it).

---

## 🔘 Action Buttons

* 🟣 **START** *(Dashboard)* — starts Naviware, prepares the connection, and waits for the game. Becomes **STOP** while running.
* 🔴 **REPAIR CONNECTION** *(Console)* — if Naviware ever closes unexpectedly or you lose internet after using it, click this to reset your Windows connection settings and clear old Naviware setup data.

---

## 🔒 License Plans

Naviware adjusts what's available based on your plan. Anything outside your plan is clearly marked **Locked** in the app:

* **Full** — everything unlocked (prestige, item/inventory, and cosmetics).
* **Items** — item/inventory features (prestige and cosmetic features locked).
* **Skins** — cosmetic features (prestige and inventory features locked).

If something looks greyed out or says **Locked**, it simply isn't part of your current plan.

---

## 🛠️ Troubleshooting

If Naviware is running but your changes aren't showing up (status looks red, or the game won't connect), something on your PC is usually getting in the way. The most common causes:

### 1. Riot Vanguard (VALORANT)
Vanguard runs at all times and blocks third-party background utilities.
**Fix:** Right-click the Vanguard icon in your system tray and choose **Exit Vanguard**, then restart Naviware.

### 2. OEM "Network Booster" apps (pre-built / gaming PCs)
Many pre-built PCs ship with apps that reroute game traffic.
**Fix:** Turn off or uninstall things like:
* **ASUS:** *GameFirst* / Network Boost (Armoury Crate)
* **Lenovo:** *Lenovo Vantage* → turn off "Network Boost"
* **MSI / HP:** *Killer Intelligence Center* / *HP Omen Gaming Hub*
* **Other:** *cFosSpeed*

### 3. DNS / IPv6 interference
**Fix:** Set your Windows DNS to **Automatic (DHCP)**. If issues persist, open your network adapter properties and **uncheck** `Internet Protocol Version 6 (TCP/IPv6)`.

### 4. Run as Administrator
Always launch Naviware with Administrator rights (click **Yes** on the Windows prompt). If you previously denied a first-run setup prompt, close everything and relaunch, accepting the prompt this time.

---

## ⚕️ Still Stuck? Contact Support

If you've worked through the steps above and Naviware still isn't applying your changes:

1. Click **REPAIR CONNECTION** on the **Console** tab to reset your Windows connection settings and clear old Naviware setup data.
2. Restart your PC, then try the setup again in the correct order (launcher fully closed → run Naviware → **START** → open launcher).
3. If you are moving to another PC, use **Settings → Unlink This PC** inside Naviware. If you no longer have access to the linked PC, contact support.
4. Join our community via the **Buy License / Join Discord** link in the app and let us know:
   * which **plan** you're on,
   * what the **Console** log and the **status pill** (top-right) are showing,
   * which troubleshooting steps you've already tried.

Our team will take it from there.

---

*Need help or a license? Join our community via the **Buy License** / **Join Discord** links in the app.*
