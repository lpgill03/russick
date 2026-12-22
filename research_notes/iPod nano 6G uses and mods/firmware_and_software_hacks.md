# iPod nano 6G: firmware, flashing, theming and homebrew (state as of 22 December 2026)

## 1. ipod_theme: what it does and the exact nano 6G procedure

### Takeaway
The one practical, maintained mod for the 6G is re-theming Apple's own firmware 1.2 with nfzerox/ipod_theme (or a GUI built on it) and installing it with iTunes/Finder. It changes looks, text and sounds; it adds no apps or games, and the themed device reboots into disk mode and needs a button combo to get back to the Home screen.

### Cited Findings
Project and status
- Themes "iPod nano 7th and 6th generation with custom icons, wallpapers, clock faces, change or hide labels, apply custom font, and more"; based on ipod_sun, ipodhax, silverutil. Latest commit 2026-12-07 (timezone data update); Windows native support added 2026-02-01; repo HEAD fa5280e when checked. — [README](https://github.com/nfzerox/ipod_theme), [commits](https://github.com/nfzerox/ipod_theme/commits/master)
- Also customises sounds and localisation strings (merged from ipod_theme_max_features). The "untethered boot" added there is for the 7th gen only. — [README](https://github.com/nfzerox/ipod_theme)

Host OS and dependencies
- macOS, Linux, or native Windows. Windows: Python (3.11.x recommended), Rust (rustup), arm-none-eabi-gcc (AArch32 bare-metal MSI). macOS: Homebrew, `brew install arm-none-eabi-gcc`, Rust. Linux: `sudo apt update && sudo apt install xdg-utils unzip pkg-config libssl-dev python3-pip gcc-arm-none-eabi -y`, Rust. — [README](https://github.com/nfzerox/ipod_theme)
- Python packages: `pip3 install pyfatfs fonttools pillow` (macOS/Linux prefix it with `export PIP_BREAK_SYSTEM_PACKAGES=1 &&`). — [README](https://github.com/nfzerox/ipod_theme)
- WSL: the older fork totallynotnewbie420/ipod_theme tells Windows users to use WSL. That fork's latest commit is 2025-10-02 and it lacks the newer Windows .bat scripts; use upstream. — [fork](https://github.com/totallynotnewbie420/ipod_theme)

Procedure (nano 6G), quoted from the README
1. Download and enter the folder (macOS/Linux): `mkdir -p ~/Downloads && cd ~/Downloads && curl -L -o ipod_theme-master.zip "https://github.com/nfzerox/ipod_theme/archive/refs/heads/master.zip" && unzip -o ipod_theme-master.zip && cd ipod_theme-master`. Windows: unzip, then open cmd in that folder.
2. `./01_firmware_unpack_6g` (Windows `01_firmware_unpack_6g.bat`). It downloads the firmware automatically and extracts artwork and strings.
3. `python3 ./02_art_unpack.py` (Windows `python 02_art_unpack.py`), then edit PNGs in the `body` folder.
4. `python3 ./03_art_pack.py`
5. Optional text: `./04_optional_strings_unpack`, edit the `Str .yaml` files, `./05_optional_strings_pack` (.bat on Windows).
6. Optional font: put `Helvetica.ttf` and `HelveticaBold.ttf` in `Fonts`.
7. Optional sounds: in `Sounds`, add the `.new` extension to a replacement file of the same type.
8. `./06_firmware_pack_6g` (Windows `06_firmware_pack_6g.bat`). Output: `iPod_1.2_36B10147_repack.ipsw`.
9. Back up first (copy everything including the hidden `iPod_Control` folder). In Finder/iTunes select the iPod, hold Option (Mac) or Shift (Windows), click **Check for Update**, choose the repacked IPSW. Linux users flash from a Windows VM.
10. To show edited strings: Settings > General > Language > select the edited language > Save.
— all from [README](https://github.com/nfzerox/ipod_theme)

Artwork rules
- Replacements must match original resolution and colour format (suffix `_0004`, `_0008`, `_0064`, `_0065`, `_0565`, `_1888`). Too many non-`_1888` art replaced with `_1888` overflows the rsrc partition and the repack fails. Never delete art without a replacement. Replace the tapdown shape mask (artwork just before the first icon) after replacing icons. — [README](https://github.com/nfzerox/ipod_theme)
- Labels: app names are edited at the second instance of `Music` in the strings file; they can be changed or removed. The iTunes U label cannot be hidden. — [README](https://github.com/nfzerox/ipod_theme)
- "Not all fonts are compatible... If your iPod fails to boot after applying a custom font, try a different font". — [README](https://github.com/nfzerox/ipod_theme)

Stock firmware
- File: `iPod_1.2_36B10147.ipsw`, Apple-hosted: https://secure-appldnld.apple.com/iPod/SBML/osx/bundles/041-1920.20111004.CpeEw/iPod_1.2_36B10147.ipsw — [README](https://github.com/nfzerox/ipod_theme)
- 112,554,060 bytes; SHA-1 `14f204204ed0c2236fdd935ccfa2ee6204cb5feb`; SHA-256 `84b27d59f376eaf51270f2ee7ee67016e67fc992882d518f9b294ee21122297d`. iTunes on Windows may have it cached in `%APPDATA%\Apple Computer\iTunes\iPod Software Updates`. — [Nano 6 Theme Studio](https://github.com/sharphatman-ux/nano6-theme-studio)

After flashing: disk-mode quirk
- After a restart or flat battery the themed 6G shows "OK to disconnect" in black and white (expected, because OS and disk mode are swapped). "Press and hold both the volume down button and the power button until you see the Apple logo. Once you see the Apple logo, immediately release the power button. Then immediately press and hold both volume down and volume up buttons, until your see the Home Screen." — [README](https://github.com/nfzerox/ipod_theme)

Known issues
- 6G "may forget song ratings, playlist edits, or changed settings after reboot"; workaround: go to stock, make changes, reflash. — [README](https://github.com/nfzerox/ipod_theme)
- Purple/pink errors during packing = corrupted firmware, never flash it, even if it says the zip succeeded. `PyFATException: Not enough free space` = art/sounds too large. — [README](https://github.com/nfzerox/ipod_theme)

Restore and recovery
- Back to stock, keeping data: flash the stock IPSW the same way (Option/Shift + Check for Update). — [README](https://github.com/nfzerox/ipod_theme)
- If it won't boot or shows "Connect to iTunes": use iTunes on a Windows PC or a Mac on Mojave 10.14 or earlier (Windows VM works on Linux); DFU on 6G = hold volume down + power until iTunes detects it; click "Restore iPod". Erases data. — [README](https://github.com/nfzerox/ipod_theme)
- More detailed DFU steps: charge 10-15 min; rear USB port, Apple cable; hold Volume Down + Sleep/Wake through the Apple logo until the screen goes black, then 1-2 s more, release; screen stays black; Shift + Restore iPod and pick the stock IPSW. — [Theme Studio README](https://github.com/sharphatman-ux/nano6-theme-studio)
- Brick risk is real: "Some devices are not able to boot into DFU, this may be caused by a non-functional battery" and "Bad payloads, incorrectly packed firmware and many other causes CAN and HAVE caused permanent bricks." — [ipod_sun README](https://github.com/CUB3D/ipod_sun)

### Inferences
- For a 6G unused for about 10 years the battery is the main risk: charge it well and confirm it boots, syncs and restores stock normally before flashing anything, since a weak battery may block DFU recovery.
- Lowest-risk path: use a ready GUI (below), change only art, skip custom fonts and sounds on the first try.
- Theming needs a computer with iTunes, Finder or (likely) Apple Devices; a phone cannot do it. Apple Devices is named for flashing in the NanoApps (7G) README, not stated for the 6G in ipod_theme.

### Gaps
- Could not list ipod_theme issues (the fetched search returned none for "6th"; GitHub API not enabled for this session), so 6G user-reported failures are unverified.
- The stock Apple URL could not be tested from this session (host blocked by network settings).

## 2. GUI tools, theme packs and communities

### Takeaway
There are ready themes and graphical editors, including one Windows editor made only for the 6G, so no coding is needed to make a theme.

### Cited Findings
- **Nano 6 Theme Studio** (sharphatman-ux): Windows theme editor for the 6G only (firmware 1.2). Edits home icons, clock faces and hands, wallpapers, with 240x240 live preview, recolour tools, AI-prompt import, two sample themes. Exports `iPod_1.2_36B10147_themed.ipsw`; never writes to the iPod itself; install with iTunes Shift + Check for Update. Author states "home icons, clock faces and wallpapers were tested on a real nano 6G". Released 2026-10-24, latest commit 2026-10-31. — [repo](https://github.com/sharphatman-ux/nano6-theme-studio)
- It runs from source with `python -m venv .venv`, `pip install -r requirements.txt`, `PYTHONPATH=src python -m nano6studio`; the README describes building a Windows .exe. Whether a prebuilt .exe download exists: not stated in the README. — [repo](https://github.com/sharphatman-ux/nano6-theme-studio)
- **Asset Replacer** (web, by Zeehondie): browser GUI for themes. — [assetreplacer.zeehondie.net](https://assetreplacer.zeehondie.net/), described in [ipod_theme README](https://github.com/nfzerox/ipod_theme) (site not opened by this researcher)
- **NanoForge** (19JVJeffery): in-browser IPSW inspector/asset replacer for 6G and 7G; export PNGs to use with ipod_theme. Its direct IPSW rebuild is "Experimental" with an invalid signature. Latest commit 2026-03-30. — [repo](https://github.com/19JVJeffery/Custom-Firmware-iPod-nano-6-7)
- Ready themes: [NanoLib](http://nanolib.net) ("early alpha"), [NanoVault](https://github.com/g0lder/NanoVault) (6G and 7G themes from Discord; latest commit 2026-03-22; its README says files are moving to nanovault.burgerbat.uk because archiving "is against ToS"), [iPod nano 6/7 Themes Discord](https://discord.gg/SfWYYPUAEZ), [r/ipod](https://www.reddit.com/r/ipod/). — [ipod_theme README](https://github.com/nfzerox/ipod_theme), [NanoVault](https://github.com/g0lder/NanoVault)

### Inferences
- Downloading a prebuilt IPSW from a stranger is riskier than building your own from asset packs, and prebuilt IPSWs contain Apple firmware.

### Gaps
- No Reddit threads were retrieved; community experience reports for the 6G in 2026 are missing.

## 3. Code execution: ipod_sun, wInd3x, freemyipod

### Takeaway
The 6G is open at a developer level: firmware can be decrypted, the bootrom dumped and modified code run, both from the running OS (ipod_sun) and, since May 2026, from DFU (wInd3x, "Experimental"). Nothing from this gives an ordinary user new features yet.

### Cited Findings
- **ipod_sun** (CUB3D): code execution on nano 6G and 7G (mid-2015) using (1) swapped disk/osos sections so rsrc is not verified and (2) CVE-2010-1797 malformed font; result is a custom SCSI command to read/write memory and run code. Build/flash: `cargo r --release -- --device=nano7-refresh` then "Flash Firmware-repack.MSE over DFU" (example is for 7G; ipod_theme's 6G script uses `--device=nano6`). Latest commit 2026-05-19. — [repo](https://github.com/CUB3D/ipod_sun)
- ipod_sun documents bootrom dumping and firmware decryption (`tools/scsi_dumper`, `tools/scsi_decrypter`); example command shown is for n7g. — [repo](https://github.com/CUB3D/ipod_sun)
- **wInd3x** (freemyipod) status table: Nano 6G Haxed DFU YES, Decrypt/Dump YES, CFW YES, exploit "s5late -> wInd3x", "Experimental". 6G support added May 2026 (commits 2026-05-18 to 05-23); repo latest commit 2026-10-03. — [repo](https://github.com/freemyipod/wInd3x)
- "Haxed DFU" is temporary (until reboot) and "does not modify the device permanently". Build: `go build ./cmd/wInd3x` (Go + libusb). Commands: `wInd3x haxdfu`, `run`, `dump`, `decrypt`, `cfw run`. Only Linux is regularly tested. — [repo](https://github.com/freemyipod/wInd3x)
- The CFW command is self-described "Very new, very undocumented. Mostly useful for devs." — [cmd_cfw.go](https://github.com/freemyipod/wInd3x/blob/master/cmd/wInd3x/cmd_cfw.go)
- wInd3x has a `restore` command: "Restores an iPod to stock/factory firmware from DFU mode, downloading everything necessary along the way. You _will_ lose all data stored on the device." 6G firmware entries exist in its cache table (including 1.0). Not stated as tested on 6G. — [cmd_restore.go](https://github.com/freemyipod/wInd3x/blob/master/cmd/wInd3x/cmd_restore.go), [phobos.go](https://github.com/freemyipod/wInd3x/blob/master/pkg/cache/phobos.go)
- The DFU button combo in the wInd3x README (menu+select) is for click-wheel models, not the 6G. — [repo](https://github.com/freemyipod/wInd3x)
- The wInd3x README is internally inconsistent: a lower section says the original wInd3x flaw "does not appear to exist" on 6G/7G, while the table lists s5late chaining for them (the newer information). — [repo](https://github.com/freemyipod/wInd3x)
- A search summary of the freemyipod wiki says U-Boot and Linux boot are listed for nano 2G, 3G, 5G and 7G, not 6G; tethered S5Late code execution is listed for the 6G. — [freemyipod wiki](https://freemyipod.org/wiki/Main_Page) (seen only as a search summary; host blocked here)
- freemyipod has posted Linux running on the 7th gen nano (not 6G). — [freemyipod on X](https://x.com/freemyipod/status/2054897088421380187)

### Inferences
- No Linux, U-Boot port or custom OS for the 6G was found; the wInd3x foundation makes one possible, not existing.

### Gaps
- freemyipod.org could not be fetched (blocked by session network settings), so its Status/Linux/ipod_sun pages and their edit dates are unread.
- No dated public announcement of a 6G bootrom dump was found beyond the repo's table and commits.

## 4. Homebrew apps and games

### Takeaway
There is no installable homebrew for the 6G. NanoApps (apps, games, iOS) is 7th gen only; a third-party 6G port exists but is developer-only, tethered and not working as a user product.

### Cited Findings
- NanoApps (nfzerox): "Run homebrew apps or iOS on iPod nano 7th generation." Its README has no 6th-gen support. Latest commit 2026-12-19. — [repo](https://github.com/nfzerox/NanoApps)
- zevrochon-hash/Nano6gApps: 6G port work; "the full drag-and-drop 3-folder install flow is not yet complete on nano 6G"; no persistent boot-time loader, so copying folders is "currently inert"; repo description "Doesent work for now". Latest commit 2026-11-29. — [repo](https://github.com/zevrochon-hash/Nano6gApps), [AI_HANDOFF.md](https://github.com/zevrochon-hash/Nano6gApps/blob/main/AI_HANDOFF.md)
- Its tethered run guide: RAM-only, Linux host with `sg_raw`, reboot clears everything, "No flash install: do not attempt MSE/flash writes; flashing fails on this setup", touch calculator "experimental and may be unstable". — [docs/6g_how_to_run.md](https://github.com/zevrochon-hash/Nano6gApps/blob/main/docs/6g_how_to_run.md)
- Note the copied NanoApps install text in that fork points to 7G IPSWs (`NanoApps-2012-Model.ipsw` / `2015`). Do not flash these on a 6G. — [repo](https://github.com/zevrochon-hash/Nano6gApps)
- olievans123/nano7-untethered (Mario Kart 64 / Super Mario 64 ports) is for the 7G only. — [repo](https://github.com/olievans123/nano7-untethered) (seen as search summary)

### Inferences
- Videos or posts showing games on a "tiny iPod nano" in late 2026 are almost certainly the 7th gen (tall screen).

### Gaps
- No published plan from nfzerox for 6G support was found.

## 5. Rockbox and ModernPodOS

### Takeaway
Neither runs on the 6G.

### Cited Findings
- A freemyipod Rockbox bootloader page, updated 21 September 2026, lists A1366 (nano 6th gen) as "NOT supported". — [page](https://files.freemyipod.org/~user890104/bootloader-ipodnano.html) (seen as search summary)
- wInd3x README: "No Rockbox port is available for the supported platform(s) ... yet." — [repo](https://github.com/freemyipod/wInd3x)
- ModernPodOS (Rockbox fork) lists iPod Video 5G, Classic 6G, nano 3G, and an untested 4G colour port; not the nano 6G. — [repo](https://github.com/abrendan/ModernPodOS) (seen as search summary)
- A recent post reports work on cold-boot Rockbox for nano 5G, with the developer saying 6G "will likely work too" (unconfirmed, speculative). — [Substack](https://chrispirillo.substack.com/p/cpu-booting-rockbox-on-ipod-nano) (seen as search summary)

### Gaps
- rockbox.org target status, forums and gerrit were not fetched.

## 6. The late-2026 "iPod nano runs iOS" news

### Takeaway
It is 7th generation only and nothing in it installs on the 6G.

### Cited Findings
- Announced by New Frontier 0x (nfzerox) around 28 November 2026; MacRumors article dated 29 November 2026. — [MacRumors](https://www.macrumors.com/2026/11/29/ipod-nano-can-finally-run-ios/) (seen as search result; host blocked here)
- Repo nfzerox/iOSOniPodNano: "running iPhone OS 1 up to iOS 10, iPod nano 7th generation..."; installs through NanoApps plus `xnu_ios.bin` and an iOS image. — [repo](https://github.com/nfzerox/iOSOniPodNano)
- Its FAQ says earlier releases could leave some 7G (2012) units stuck on the Apple logo, fixed in the current release (`./start unbrick`, 7G only). Some press reported downloads paused after bricking reports; the current README offers downloads. — [repo](https://github.com/nfzerox/iOSOniPodNano), [Nacionale](https://www.nacionale.com/en/articles/can-ipod-nano-run-ios-7th-generation-unofficial-port-download-paused)

## 7. Older hacks and hidden features

### Takeaway
The 2010 hacks were proofs of concept with no practical use today; a hidden diagnostic menu exists, and no way to enable video was found.

### Cited Findings
- December 2010: James Whelton edited the SpringBoard plist to remove an app/insert a blank space, bypassing the cache check; no root access, no app installs. — [iLounge](https://www.ilounge.com/index.php/news/comments/basic-hack-developed-for-ipod-nano-6g), [Engadget](https://www.engadget.com/2010/12/27/ipod-nano-hack-nixes-an-app-cant-add-your-own-yet/), [MacRumors](https://macrumors.com/2010/12/28/first-steps-toward-hacking-the-new-ipod-nano) (seen as search summaries)
- Plists referenced movies, TV shows, games, apps, calendar events, passcode locks that were not exposed. — [MacStories](https://www.macstories.net/news/ipod-nano-hacked-will-soon-support-movies-and-icalendars/) (search summary)
- Diagnostic mode ("iTerm: iPod Display Console", device "N20 Snowfox"): reset with Sleep + Volume Down, then hold all three buttons; it is for hardware testing. Holding both volume buttons during reset gives Disk Mode. — [iClarified](https://www.iclarified.com/11730/secret-iterm-diagnostic-mode-discovered-for-ipod-nano-6g) (search summary; steps not verified against the page)

### Gaps
- No verified method to enable video playback on the 6G.

## 8. What does flashing give an ordinary adult beyond cosmetics?

### Takeaway
Very little: custom text, sounds and fonts and the ability to hide labels. No new apps, games, streaming, Bluetooth features or video, and there is a real if manageable risk plus a reboot annoyance.

### Cited Findings
- The full user-facing feature list of the 6G tool is icons, wallpapers, clock faces, labels/strings, fonts, sounds. — [ipod_theme](https://github.com/nfzerox/ipod_theme)
- Costs: disk-mode button combo after every restart/flat battery; possible loss of ratings, playlist edits and settings after reboot. — [ipod_theme](https://github.com/nfzerox/ipod_theme)

### Inferences
- Useful only as a personalisation project (e.g. own photos as wallpapers, custom clock face for wearing it as a watch, simplified or renamed labels) or as a learning/reverse-engineering hobby. For everyday utility (music, etc.) flashing adds nothing over stock firmware.
- For a young child, stock firmware avoids the disk-mode screen, which a child could not get out of unaided.
- Revisit in 6-12 months: 6G gained wInd3x support in May 2026 and a homebrew port was being attempted in November 2026.
