# Installation & Verification Guide (Windows & macOS — v1.0.0)

Official installers are available exclusively in your authenticated account portal at **[ramblinravenrecords.com/account](https://ramblinravenrecords.com/account)** (see full FAQ at [ramblinravenrecords.com/support](https://ramblinravenrecords.com/support)).

---

## Standard Plugin Install Paths

### Windows 10 / 11 (64-bit)
- **VST3:** `C:\Program Files\Common Files\VST3\`
- **Standalone:** `C:\Program Files\Ramblin Raven Records\` (or run directly from the extracted `Windows\Standalone\` folder)
- **Automated Helper:** Included plain-text `Install_Windows.bat` / `Install_Windows.ps1` copies the `.vst3` bundle and Standalone `.exe` into place—you can open both scripts in Notepad to audit every line before running.
- **Manual Drag-and-Drop (No SmartScreen Prompt):** Copy the `.vst3` folder directly from `Windows\VST3\` into `C:\Program Files\Common Files\VST3\`, then restart/rescan your DAW.

### macOS 12+ (Universal — Native Apple Silicon M-Series & Intel)
- **VST3:** `~/Library/Audio/Plug-Ins/VST3/`
- **Audio Unit (AU for Logic Pro & GarageBand):** `~/Library/Audio/Plug-Ins/Components/`
- **Standalone:** `~/Applications/` (or `/Applications/`)
- **Automated Helper:** Included plain-text `macOS/Install_macOS.command` installs into your user `~/Library/Audio/Plug-Ins/` folders with no admin password required and clears the macOS Gatekeeper quarantine flag on the installed bundles.

---

## Why Does Windows or macOS Show an "Unidentified Developer" Warning on v1.0.0?

To keep our independent v1.0.0 plugins affordable, DRM-free, and subscription-free during launch, our initial builds are unsigned on Windows and ad-hoc signed on macOS.

- **Windows:** Dragging the `.vst3` folder manually into `C:\Program Files\Common Files\VST3` avoids SmartScreen completely. If running `Install_Windows.bat`, click **More info → Run anyway**.
- **macOS:** If macOS Gatekeeper flags an extracted bundle, run the included `macOS/Install_macOS.command` in Terminal or clear quarantine manually on the installed plugin bundles:
  ```bash
  xattr -dr com.apple.quarantine ~/Library/Audio/Plug-Ins/VST3/Figment.vst3
  xattr -dr com.apple.quarantine ~/Library/Audio/Plug-Ins/Components/Figment.component
  ```
  *(Replace `Figment` with `Daze` or `OE-73` as needed, then restart Logic Pro / Ableton Live / Reaper and rescan plugins.)*

---

## Licensing & Offline `.rrrlic` Certificates

- **v1.0.0 plugins are DRM-free:** Zero internet calls and zero serial-entry popups inside your DAW.
- Your personal serial key (`RRRN-XXXX-...`) and Ed25519-signed `.rrrlic` certificate live permanently in **[ramblinravenrecords.com/account](https://ramblinravenrecords.com/account)** as your proof of ownership, support ID, and key to re-downloading updates (licensed for up to 3 computers you own).
