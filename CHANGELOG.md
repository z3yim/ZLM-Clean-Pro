# Changelog

## 3.5.0 — 2026-12-16 (Halo Edition: new design and icon)

Update of ZLM Clean Pro 3.4.0: same Store product and package identity (ZLMSoftware.ZLMDeepCleaner, 9NCBGRSZ7VW2); settings and history are kept. The display name stays "ZLM Clean Pro"; "Halo Edition" names this release only.

### Design
- **Halo:** a near-black navy stage in dark mode and cool light surfaces in light mode. Violet-to-cyan light marks only what is live: selection, focus, primary actions, progress and the scan dial. Green, amber and red stay for status, blue for administrator items. All text colours meet WCAG AA (tested).
- **Cleaner:** the scan is a dial, with one coloured segment per selected category, a progress ring while a step runs and the space you can free in its centre, beside the category list. Each category has its colour, a size bar and its details as before.
- **Navigation:** an icon rail on the side (Cleaner, History, Settings) and a top bar with the page title and the browser-protection indicator.
- **History:** a timeline of the latest scans and cleanups and the total space freed by cleanups.
- **Settings:** section tabs; segmented choices for language and theme.
- **Dialogs:** centred, with a ring icon and a frame in the dialog's tone.
- **Motion:** a 200 ms crossfade between pages and Settings sections, the progress light on the dial while a step runs, and a soft light under the pointer on the hovered control. All of it follows the Windows "Animation effects" setting, and nothing redraws while the window is idle. Every frame is composed off screen and shown in one step (no flicker).
- **New app icon (Halo):** app, Start menu, taskbar, title bar and Store tiles. The previous icon kit is kept unchanged in the project.

### Unchanged
- The cleanup engine and every rule (source byte-identical to 3.4.0), browser-data protection, every feature, page and dialog, the package identity, the Store ID and the terms (version 1.2: consent is not asked again).

## 3.4.0 — 2026-12-16 (comprehensive Windows cleanup, new layout)

Update of ZLM Clean Pro 3.3.0: same Store product and package identity (ZLMSoftware.ZLMDeepCleaner, 9NCBGRSZ7VW2); settings and history are kept.

### Cleanup engine
- **Temp folder, item by item:** each top-level file or folder of `%LOCALAPPDATA%\Temp` is one item. It is cleaned when nothing in it was created or changed for 24 hours, no program has a file of it open or loaded, and Windows does not need it after a restart (RunOnce, Run, PendingFileRenameOperations). All file types may go except the protected ones (photos, videos, audio, documents, projects, models, fonts, licences, settings), which stay with their folder. 3.3.0 took only `.log`/`.etl` files older than 7 days.
- **In-use detection** with two share-mode probes per file (open by another program; loaded as an image), and the program names for the first items. Each item is checked again just before deletion. No program or service is ever closed.
- **New categories:** leftovers of PyInstaller programs (`_MEI` folders); AMD and Intel GPU shader caches (Local and LocalLow) with the NVIDIA ones; developer caches of pip, npm, Go and NuGet (off by default). Crash dumps after 1 day instead of 7. DirectX shader cache: every cache file.
- **Transparent results:** every scan records what was kept and why — in use, changed recently, needed after a restart, protected, browser data, unknown, no permission, could not be verified — per category, with file counts and sizes.
- **Scale:** 200,000 files in 2,000 Temp items scanned in 19.6 s with a 138 MB peak heap and cleaned in 64 s (Windows Sandbox); cancelling a scan returns in 0.3 s, a cleanup in 1 s.
- Browser protection unchanged and not weakened: names made only of hexadecimal digits (for example pip cache folders) are no longer mistaken for browser component names; exact browser names and signatures still apply.

### Interface
- **Three sections:** Cleaner, History and Settings. The browser-protection indicator stays in the top bar and opens Settings > Protection.
- **Cleaner:** the space you can free now, a bar and legend of what is freeable, in use, changed recently, protected or not targeted, Smart Scan and Clean now, and the categories. Each category opens to show what can be freed, why the rest was kept, items in use with their programs, the largest files, its rule and "Show all files". Adobe shows the installed applications; the Windows tools row holds Windows Update cleanup (opens Windows Storage settings) and what is not cleaned by design.
- **Settings:** General (language, theme, data), Protection, About and Legal (Terms, Privacy, Disclaimer, Third-party licences, Credits, Font licences).
- Dashboard, System Cleanup, Storage, Protection and About pages are merged into these sections; no function was removed.

### Legal
- Terms version 1.2 (wording; consent is not asked again): the new scope, the Temp item rule, and the registry entries read to keep items needed after a restart. Privacy Policy: the app reads which programs have temporary files open, locally only.

## 3.3.0 — 2026-12-15 (new design)

Update of ZLM Clean Pro 3.2.2: same Store product and package identity (ZLMSoftware.ZLMDeepCleaner, 9NCBGRSZ7VW2); settings and history are kept.

- **ZLM Software design:** charcoal surfaces (dark) and cool paper (light) with violet only for what is active: sidebar selection, focus, primary buttons, check boxes and progress. It matches ZLM Photo AI and ZLM Audio Studio AI. All text colours meet WCAG AA (tested).
- **One set of shapes:** buttons 8 px, cards 12 px, dialogs 14 px corner radius. Hover is a violet tint in both themes. The dialog backdrop is charcoal.
- **Administrator items** use their own blue tone in both themes, apart from the violet accent.
- **Legal texts in the app:** Terms of Use, Privacy Policy, Disclaimer and Third-Party Licenses in English and Arabic under About > Legal, read offline. On the first start the app asks once to agree. Declining closes the app without changing anything; agreeing stores only the terms version and time in the local settings.
- **Progress motion:** a light segment moves across the progress bar during scan and cleanup. It is drawn only while a step runs and is off when Windows animation effects are off.
- Unchanged: cleanup engine and rules, browser-data protection, all pages and functions, fonts (Tajawal / Segoe UI Variable), icon, package identity, Store ID, free with no ads or tracking.
## 3.2.2 — 2026-12-15 (security update)

Update of ZLM Clean Pro 3.2.1: same Store product and package identity (ZLMSoftware.ZLMDeepCleaner, 9NCBGRSZ7VW2); settings and history are kept. No new features and no interface change.

- **Recycle Bin protection:** the optional Recycle Bin cleanup never removes presentations (.ppt/.pptx/…), OpenDocument files (.odt/.ods/.odp), password vaults (.kdbx), mail archives (.pst/.ost/.eml/.msg), databases, archives and disk images (.iso/.vhdx/.vmdk), in addition to the types protected before.
- **Administrator step:** powershell.exe is located through the Windows API (GetSystemDirectoryW) instead of the %SystemRoot% variable, which another program of the same user could change.
## 3.2.1 — 2026-12-12

Update of ZLM Clean Pro 3.2.0: same Store product and package identity (ZLMSoftware.ZLMDeepCleaner, 9NCBGRSZ7VW2); settings and history are kept.

### Photoshop font cache removed
- The "Photoshop font cache" category is gone from the cleanup engine, the scan, the preview, the interface, the warnings and the translations. Adobe asks for Photoshop and the Creative Cloud desktop app to be closed before that cache is deleted, and ZLM never closes applications. Its folder is no longer scanned at all.
- Photoshop is no longer listed among the supported creative apps, since no cleanup for it remains. The shared Adobe media cache (Premiere Pro, After Effects, Media Encoder, Audition) is unchanged.

### Simpler sidebar
- Sidebar: Dashboard, System Cleanup, Storage, Protection, History, Settings, About. The Video Editing and Photo & Design pages were removed; every cleanup category stays on the Dashboard and the System Cleanup page, and "Supported creative apps" stays on the Dashboard, with detection of installed apps, versions and cache folders.

### Confirmations inside the app
- All confirmations, warnings and messages are now shown inside the app window instead of classic Windows message boxes, in the app's colours, fonts, light/dark/high-contrast themes, right-to-left Arabic and any display scaling.
- Before deleting: every selected category with its file count and size, the total, the files in use that are left out, and what cannot be undone. Cancel is focused first; Esc cancels; Enter presses the focused button; the arrow keys move between buttons; screen readers read the whole text.
- The Windows administrator prompt (User Account Control) is unchanged and still shown by Windows itself, only for the optional Delivery Optimization tool.

### Clearer results
- Files that another program holds open at scan time are listed apart and are never counted as recoverable space.
- After cleanup: files deleted, space freed (the sizes of the deleted files), files left in place, and a reason for each — locked, in use by a running application, protected, no longer exists, changed after the scan, access denied, and others — with a short explanation. The report also lists the result per category.
- A cleanup that deleted nothing is never reported as a success, neither in the result, the status line nor the history.
- Unchanged: every file is re-checked just before deletion; locked files are never forced; applications and Windows services are never closed.
## 3.2.0 — 2026-12-12 (ZLM Clean Pro)

Same Store product and package identity as ZLM Deep Cleaner 3.1.2 (ZLMSoftware.ZLMDeepCleaner, 9NCBGRSZ7VW2); existing users receive it as an update and keep their settings.

### Name and typography
- New name: ZLM Clean Pro ("ZLM Clean PRO" in the interface, with PRO in the accent colour); tagline "Smart Cleaning. Total Protection." The icon, package identity, publisher and Store ID are unchanged, and the app stays free.
- Arabic text uses the Tajawal font (Regular, Medium, Bold), embedded in the app and loaded only for the app itself — nothing is installed on Windows. Licence: SIL Open Font License 1.1, shown under About > Font licences and included in `Licenses\`.
- English text uses Segoe UI Variable (Text and Display), with Segoe UI as fallback on systems without it.
- Larger type scale: body text 15–16 px, sidebar 16 px, headings 20–24 px, main figures 34–36 px with the unit set smaller on the same baseline; more space between lines and rows. Long translations step down slightly instead of being cut.

### Windows Update cleanup removed
- The DISM analysis and Windows Update cleanup were removed: the analysis could leave the app waiting with no working Cancel. The category, the Analyze button, the DISM commands and their administrator step are gone; a button opens Windows Storage settings instead, without running anything.
- Cancel now always ends the wait for an elevated Windows tool (Delivery Optimization) at once, and the wait has a 10-minute limit.

### New interface
- Dashboard: recoverable space, system drive, supported apps, last scan and protected items; cleanup categories with sizes; supported creative apps with their real icons; protection summary; recent results.
- Pages: System Cleanup, Video Editing, Photo & Design, Storage (all fixed drives, size by category, Recycle Bin), Protection, History, Settings and About (Privacy, Support).
- Smart Scan, Clean selected, Preview, Select all / Deselect all, a real progress bar and Cancel.
- Report of deleted and skipped files with the reason; file sizes are shown apart from the free space measured on the drives.
- Local history (last 200 results), clearable.
- Resizable and maximizable window; sharp at 100–300 % scaling (Per-Monitor V2); Arabic right-to-left and English; System / Light / Dark themes; high contrast.

### New cleanup categories
- Windows (current user, no administrator rights): old Temp logs, thumbnail cache, DirectX shader cache, NVIDIA shader cache, old error reports, old crash dumps.
- Optional, off by default, each with its own confirmation: Recycle Bin (item by item, protected items stay), Delivery Optimization cache (official cmdlet). Windows asks for administrator permission only for this Windows tool, only when chosen.
- Windows Update cleanup is not done by ZLM. The System Cleanup page has a button that opens Windows Storage settings (`ms-settings:storagesense`) and runs nothing.

### Safety
- Browser data of every browser, WebView2, CEF and embedded Chromium is always protected, with no option to turn it off; detected browsers are listed on the Protection page.
- Projects, media, exports, proxies, effects, plug-ins, LUTs, templates, fonts, AI models, licences, settings, streaming scenes and recordings are never deleted.
- Each file is opened exclusively and checked by identity, size, time, attributes, link count and final path immediately before deletion; links are never followed.
- Cleanup is refused while a related application is running.
- Applications whose cache rules could not be verified are not listed and not cleaned.

### Under the hood
- New immediate-mode renderer (GDI+ anti-aliasing, gradients, Segoe Fluent icons) on the same Win32 engine; every control is a real, keyboard-accessible window.
- Reproducible build from source (Go 1.27.5, standard library only).
- Fixed: a rare crash during a scan while the window was being redrawn. Windows API output buffers could be left on a movable goroutine stack; they are now always kept on the heap, and the build checks this.
- Fixed: Recycle Bin items were all kept when the Windows account name contained a protected word (for example "account" or "media"). Protection is now checked only on the part of the path below the user profile.
- An internal error is written to a local file (`last_error.txt` in the app data folder: the error message and the program stack trace only), so it can be checked on request. Nothing is sent.

## 3.1.2 — ZLM Deep Cleaner
Previous Store release.
