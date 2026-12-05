<div align="center">

  <img src="App/src/assets/font-wizard-icon.png" width="110" height="110" alt="Font Wizard icon" />

  <h1>Font Wizard</h1>

  <p><strong>Change the default Windows 10 &amp; 11 system font everywhere, as if Windows had an official setting for it.</strong></p>
  <br/>

  <p align="center">
    <a href="https://github.com/karnyadavdev/FontWizard/releases"><img src="https://shieldcn.dev/github/downloads/karnyadavdev/FontWizard.svg?mode=dark&radius=999&font=geist&split=true&height=28&fontSize=13&labelColor=1e1e2e&labelTextColor=ffffff&color=313244&valueColor=ffffff&logoColor=fab387" alt="Downloads" /></a>
    <a href="https://github.com/karnyadavdev/FontWizard/stargazers"><img src="https://shieldcn.dev/github/stars/karnyadavdev/FontWizard.svg?mode=dark&radius=999&font=geist&split=true&height=28&fontSize=13&labelColor=1e1e2e&labelTextColor=ffffff&color=313244&valueColor=ffffff&logoColor=f9e2af" alt="Stars" /></a>
    <a href="https://github.com/karnyadavdev/FontWizard/releases/latest"><img src="https://shieldcn.dev/github/release/karnyadavdev/FontWizard.svg?mode=dark&radius=999&font=geist&split=true&height=28&fontSize=13&labelColor=1e1e2e&labelTextColor=ffffff&color=313244&valueColor=ffffff&logoColor=cba6f7" alt="Release" /></a>
    <a href="#install"><img src="https://shieldcn.dev/badge/Windows-10%20%C2%B7%2011-313244.svg?mode=dark&radius=999&font=geist&split=true&height=28&fontSize=13&labelColor=1e1e2e&labelTextColor=ffffff&color=313244&valueColor=ffffff&logoColor=89b4fa" alt="Windows 10 and 11" /></a>
    <a href="./LICENSE"><img src="https://shieldcn.dev/badge/License-MIT-313244.svg?mode=dark&radius=999&font=geist&split=true&height=28&fontSize=13&labelColor=1e1e2e&labelTextColor=ffffff&color=313244&valueColor=ffffff&logoColor=a6e3a1" alt="MIT License" /></a>
  </p>

  <p>
    <a href="#why-font-wizard">Why Font Wizard?</a> &nbsp;·&nbsp;
    <a href="#install">Install</a> &nbsp;·&nbsp;
    <a href="#screenshots">Screenshots</a> &nbsp;·&nbsp;
    <a href="#faq">FAQ</a> &nbsp;·&nbsp;
    <a href="#community-fonts">Community Fonts</a> &nbsp;·&nbsp;
    <a href="#build-from-source">Build from Source</a>
  </p>

</div>



---
## Why Font Wizard?

Registry tweaks only touch legacy settings, so most of modern Windows stays on Segoe UI. Always-running mods (like Windhawk) inject into running apps, which means they miss apps they can't inject into and can conflict with games, anti-cheat, or security apps.

Font Wizard replaces the actual default Windows fonts once. Every app and website that uses the default system font picks it up automatically, while custom fonts stay untouched.

<br>

| | Font Wizard | Registry / Winaero | Background Mods (Windhawk) |
| :--- | :---: | :---: | :---: |
| Entire Windows UI (modern & classic) | ✅ | ❌ | ⚠️ Partial |
| All third-party & protected apps | ✅ | ⚠️ Partial | ❌ |
| Nothing running in the background | ✅ | ✅ | ❌ |
| Safe for games, anti-cheat & security apps | ✅ | ✅ | ❌ |
| One-click restore | ✅ | ❌ Manual | ⚠️ Disable mod |

## Install

**Winget (recommended, skips Windows SmartScreen):**

```powershell
winget install -e --id karnyadavdev.FontWizard
```

**Or use the installer: [`Font_Wizard_6.exe`](https://github.com/karnyadavdev/FontWizard/releases/latest) from the latest release.**

<br>

---

## Screenshots

<table>
  <tr>
    <td width="50%">
      <img src="App/src/assets/screenshots/system-wide2.png" alt="System-wide custom font across Windows apps and Windows Security" width="100%" />
      <p align="center"><sub>System-wide font across Windows apps &amp; Windows Security</sub></p>
    </td>
    <td width="50%">
      <img src="App/src/assets/screenshots/screenshot%20(2).png" alt="Start Menu, Quick Settings, and Taskbar with custom font" width="100%" />
      <p align="center"><sub>Start Menu, Quick Settings &amp; Taskbar (icons untouched)</sub></p>
    </td>
  </tr>
  <tr>
    <td width="50%">
      <img src="App/src/assets/screenshots/app-variants2.png" alt="Built-in font browser with live previews" width="100%" />
      <p align="center"><sub>Built-in font browser with live previews</sub></p>
    </td>
    <td width="50%">
      <img src="App/src/assets/screenshots/app-variants.png" alt="Individual control over every font weight" width="100%" />
      <p align="center"><sub>Control every font weight individually</sub></p>
    </td>
  </tr>
</table>



<br>

## FAQ

**Q: Is this safe? Can it break Windows?**

A: Yes, it's safe. Font Wizard checks your font files first, backs up your original Windows fonts before touching anything, and uses Windows' own restart replacement so locked files are swapped cleanly. Click **Restore Original Fonts** anytime to go back.

**Q: Windows says it protected my PC when I run the `.exe`**

A: The installer isn't signed with a paid certificate (those cost hundreds of dollars a year). Install with `winget install -e --id karnyadavdev.FontWizard` to skip this completely, or click **More info** -> **Run anyway**. You can also read the full code in [`App/src/`](./App/src/) or build it yourself.

**Q: Does it run in the background or mess with games / anti-cheat?**

A: Nope. Once you restart after applying a font, nothing runs in the background and nothing injects into other apps. Games, anti-cheat, and security software won't even notice it.

**Q: Will this break icons, emojis, or other languages?**

A: No. System icons, emojis, and non-English languages stay completely untouched.

**Q: Where are my backups stored? What if I uninstall before restoring?**

A: All locally on your PC in `%PROGRAMDATA%\Font Wizard\backup`, and nothing is sent anywhere. They stay there even if you uninstall the app, so you can reinstall Font Wizard and click **Restore Original Fonts** anytime. Even if someone manually deleted the backups, running `sfc /scannow` lets Windows restore Segoe UI cleanly.

**Q: What happens after a Windows update?**

A: Normal updates rarely touch fonts. If a big Windows update ever resets Segoe UI back to default, just open Font Wizard and apply your font again.

**Q: Can I use any font I download?**

A: Any `.ttf` font works (convert `.otf` to `.ttf` first). Curated packs in **Fetch Fonts** already cover every weight, and with **Local Fonts** you can set every weight yourself. If a font is missing a weight like Black or Black Italic, Font Wizard fills that slot with the closest available weight automatically.

**Q: How do I uninstall it?**

A: If you want Segoe UI back first, click **Restore Original Fonts** and restart. Then uninstall normally from Windows Settings or run `winget uninstall karnyadavdev.FontWizard`.

<br>

## Community Fonts

The fonts inside **Fetch Fonts** (`SF Pro`, `Inter`, `Geist`, `IBM Plex`, and more) come directly from [karnyadavdev/Fonts](https://github.com/karnyadavdev/Fonts), so new fonts can be added anytime without updating the app. Have a font that looks great on Windows? Open a PR or issue there to share it.

<br>

## Build from Source

```powershell
git clone https://github.com/karnyadavdev/FontWizard.git
cd FontWizard
.\App\build.bat
```

Build output goes to `App\dist\`.

<br>

## License

MIT License. See [LICENSE](./LICENSE) and [third-party-notices.txt](./third-party-notices.txt).

If Font Wizard helped you finally get a clean system font on Windows, leaving a star helps other people find it too.
