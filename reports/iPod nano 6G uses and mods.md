# Keep your nano 6G stock, then load it

**Verdict: use it as a phone-free audio player, radio and clock, and don't flash it.** Flashing can change how it looks and sounds, but it adds no apps, games, video, streaming or Bluetooth ([ipod_theme](https://github.com/nfzerox/ipod_theme)). It suits an adult who likes wired headphones, and it suits a 6-year-old as a stories-and-music player. It is poor value for anyone who lives on streaming or wireless earbuds. The first job is finding a cable and checking that the old battery is safe.

**How sure:** nothing here was tested on a device. **†** means the finding rests only on a search-result summary (page not opened).

## For an adult, it is worth a cable and little else

| Use | What you get | Need |
|---|---|---|
| Gym, walks, runs † | Clip-on music; step counting ([MacRumors](https://www.macrumors.com/2011/10/04/apple-updates-2010-ipod-nano-with-new-interface)) | Wired headphones |
| FM radio † | Pause and rewind up to 15 min ([manual](https://www.manualsdir.com/manuals/548513/apple-ipod-nano-6th-generation.html?page=29)) | Wired headphones (they are the antenna) |
| Audiobooks, podcasts, sleep timer † | Offline listening without a phone ([user guide](https://cdsassets.apple.com/live/6GJYWVAV/user/ma1551_ipod_nano_6thgen_user_guide.pdf)) | A computer to load it |
| Voice memos † | Quick recordings ([user guide](https://cdsassets.apple.com/live/6GJYWVAV/user/ma1551_ipod_nano_6thgen_user_guide.pdf)) | Headset with mic |
| Watch or bedside clock † | 18 clock faces, stopwatch, timer ([Macworld](https://www.macworld.com/article/214729/hands_on_with_the_new_ipod_nano_software.html)) | Generic strap, about $9 ([eBay](https://www.ebay.com/itm/143614569424)) |
| Car † | Plays through the headphone jack | 3.5 mm aux cable |

- **Not possible:** Apple Music sync † ([Apple](https://support.apple.com/guide/itunes/intro-to-syncing-itnsa874d59/windows)), video † ([Apple specs](https://support.apple.com/en-ca/112432)), apps, Wi-Fi.
- **Capacity:** 8 or 16 GB † ([EveryMac](https://everymac.com/systems/apple/ipod/specs/ipod-6th-generation-6g-multitouch-nano-specs.html)).
- **Resale:** about $44 to $72 working † ([price guide](https://flippertools.com/price-guide/retro-tech/apple-ipod-nano-6th-generation)).

### First power-on

1. Find a 30-pin USB cable. Apple's is discontinued † ([retailer](https://store.jigsaw24.com/products/apple-30-pin-connector-to-usb-2-0-ma591ga)), so expect third-party or used.
2. Charge from a wall adapter for at least 30 minutes † ([Apple](https://support.apple.com/HT203165)). Stay nearby.
3. If nothing happens, hold **Sleep/Wake + Volume Down** for 8 seconds or more † ([Apple](https://support.apple.com/en-us/102293)).
4. **Stop if the screen or back is lifting or it gets hot.** Don't press on it; take it to battery recycling ([swollen battery advice †](https://9to5mac.com/2019/09/05/swollen-battery-iphone-mac-apple-watch/)).

## Flashing only changes looks, text and sounds

### What works on the 6th generation

| Project | What you actually get | Verdict |
|---|---|---|
| [ipod_theme](https://github.com/nfzerox/ipod_theme) | Icons, wallpapers, clock faces, labels, fonts, sounds. Mac, Windows, Linux | **The one to use**; last commit Dec 2026 |
| [Nano 6 Theme Studio](https://github.com/sharphatman-ux/nano6-theme-studio) | Windows visual editor, 6G only. Icons, clock faces, wallpapers; author says tested on a real 6G | Easiest editing; new (Oct 2026) |
| [Asset Replacer](https://assetreplacer.zeehondie.net/) | Browser theme editor | Site not opened |
| [NanoForge](https://github.com/19JVJeffery/Custom-Firmware-iPod-nano-6-7) | Browser asset editor; export to ipod_theme | Don't use its own firmware rebuild (experimental, invalid signature) |
| [NanoLib](http://nanolib.net), [NanoVault](https://github.com/g0lder/NanoVault), [Discord](https://discord.gg/SfWYYPUAEZ) | Ready-made themes | Build from theme files; avoid strangers' ready-built firmware |
| [ipod_sun](https://github.com/CUB3D/ipod_sun) | Runs developer code on the device | Developers only |
| [wInd3x](https://github.com/freemyipod/wInd3x) | Temporary code execution, firmware dump, restore. 6G support is "Experimental" (May 2026) | Developers only; Linux is what gets tested |
| [Nano6gApps](https://github.com/zevrochon-hash/Nano6gApps) | Attempted port of homebrew apps | **Doesn't work for users**; its own description says so |
| [Old ipod_theme fork](https://github.com/totallynotnewbie420/ipod_theme) | Outdated copy (Oct 2025) | Skip |
| 2010 icon hack † ([iLounge](https://www.ilounge.com/index.php/news/comments/basic-hack-developed-for-ipod-nano-6g)) | Removed an icon or left a blank space | History only |

### Not for your model

| Project or news | Reality |
|---|---|
| [NanoApps](https://github.com/nfzerox/NanoApps) (homebrew apps and games) | **7th gen only** |
| [iOSOniPodNano](https://github.com/nfzerox/iOSOniPodNano) (the late-2026 "nano runs iOS" news) | **7th gen only** |
| [nano7-untethered](https://github.com/olievans123/nano7-untethered) (Mario ports) † | **7th gen only** |
| Linux on a nano ([freemyipod post](https://x.com/freemyipod/status/2054897088421380187)) | **7th gen**; no 6G Linux found |
| Rockbox † ([freemyipod](https://files.freemyipod.org/~user890104/bootloader-ipodnano.html)) | 6G **not supported** |
| [ModernPodOS](https://github.com/abrendan/ModernPodOS) † | Other iPods, not 6G |

**Never install 7th-gen firmware files on your 6G.** A newly reported 5th-gen bypass might reach the 6G, but that is unconfirmed † ([developer blog](https://viktorkrapivin.com/blog/nano5g-priv-prvd)).

## If you theme it anyway, secure the way back first

### Risks

- **Permanent bricking has happened** with bad or badly packed firmware; a dead battery can also block recovery mode ([ipod_sun](https://github.com/CUB3D/ipod_sun)).
- **Every restart or flat battery** leaves a themed 6G on "OK to disconnect" until you do a button sequence ([ipod_theme](https://github.com/nfzerox/ipod_theme)).
- It **can forget ratings, playlist edits and settings** after a reboot (same source).
- **Recovery needs iTunes** on Windows, or a Mac running macOS 10.14 or older (same source). Line that up first.
- Don't flash if the Sleep/Wake button is faulty: recovery depends on it (our judgement).

### Before you flash

1. Check it charges, restarts and syncs normally.
2. Copy its contents, including the hidden `iPod_Control` folder.
3. Download the [stock firmware 1.2](https://secure-appldnld.apple.com/iPod/SBML/osx/bundles/041-1920.20111004.CpeEw/iPod_1.2_36B10147.ipsw) (link not tested). Its SHA-256 should be `84b27d59f376eaf51270f2ee7ee67016e67fc992882d518f9b294ee21122297d` ([source](https://github.com/sharphatman-ux/nano6-theme-studio)).

### Procedure ([full README](https://github.com/nfzerox/ipod_theme))

| Step | Mac / Linux | Windows |
|---|---|---|
| 1. Install tools | `arm-none-eabi-gcc`, Rust, Python packages `pyfatfs fonttools pillow` | Same, Python 3.11 recommended |
| 2. Download the repo and unzip | [ZIP](https://github.com/nfzerox/ipod_theme/archive/refs/heads/master.zip) | Same |
| 3. Unpack firmware | `./01_firmware_unpack_6g` | `01_firmware_unpack_6g.bat` |
| 4. Unpack artwork | `python3 ./02_art_unpack.py` | `python 02_art_unpack.py` |
| 5. Edit images in `body` | Keep the same size and colour format; delete nothing | Same |
| 6. Repack artwork | `python3 ./03_art_pack.py` | `python 03_art_pack.py` |
| 7. Build firmware | `./06_firmware_pack_6g` | `06_firmware_pack_6g.bat` |
| 8. Install `iPod_1.2_36B10147_repack.ipsw` | Mac: in Finder/iTunes, **Option** + Check for Update. Linux: use a Windows VM | In iTunes, **Shift** + Check for Update |

- First try: change images only; skip custom fonts and sounds.
- **If packing shows purple or pink errors, do not flash the file.**

### Getting out, getting back

| Situation | Do this ([ipod_theme](https://github.com/nfzerox/ipod_theme)) |
|---|---|
| "OK to disconnect" after restart | Hold Volume Down + Power until the Apple logo; release Power; at once hold both volume buttons until the Home screen |
| Return to stock, keep data | Install the stock file the same way (Option/Shift + Check for Update) |
| Won't boot | Hold Volume Down + Power until the screen goes black and iTunes detects it, then Restore with the stock file. **Erases everything** |

## Load it from a computer; phones can't

Sync findings in this section are all **†**, and none confirms trouble-free 6G syncing on current macOS or Windows 11.

| Computer | Try first | Watch out |
|---|---|---|
| Mac | Finder | Put podcasts in the Music app, as Finder misses the Podcasts app ([users](https://forums.macrumors.com/threads/ipod-help-in-golden-gate.2490796/)). One Tahoe user [couldn't add new music](https://discussions.apple.com/thread/256154568) |
| Windows | [Apple Devices](https://support.apple.com/guide/devices-windows/syncing-overview-mchl923c1147/windows), else [iTunes](https://support.apple.com/guide/itunes/intro-to-syncing-itnsa874d59/windows) | Apple Devices support for the 6G is unconfirmed |
| Linux | [iOpenPod](https://github.com/TheRealSavi/iOpenPod) (also Mac and Windows) | No independent 6G user report found. Older apps need [libhashab](https://github.com/Amoystyle/libhashab), or songs don't appear ([ArchWiki](https://wiki.archlinux.org/title/IPod)) |

- **Other tools, untested:** [Seashell](https://getseashell.app/) (Mac, 6G experimental), [PodBox](https://github.com/MilanMarocchi/podbox) (Mac), [iPod-Nano6-Manager](https://github.com/Lijx-Repo/iPod-Nano6-Manager/releases/tag/v1.1.1), [foo_dop](https://wiki.yuo.be/dop:start) (foobar2000).
- **Plays:** MP3, AAC, Apple Lossless, WAV, AIFF ([Apple specs](https://support.apple.com/en-ca/112432)). Convert FLAC or OGG first.
- **Audiobooks:** set Media Kind to Audiobook and "Remember position" ([2012 guide](http://fsplbooks.blogspot.com/2012/02/manage-mp3-audiobooks-on-ipod.html)); newer Mac apps may not allow it ([users](https://discussions.apple.com/thread/250822067)).
- **Libby** no longer exports MP3s ([library FAQ](https://wpl.libanswers.com/faq/208375)). Audible compatibility is unclear.

## Hardware fixes are possible but fiddly

All prices and repair details here are **†**.

| Item | What to know |
|---|---|
| Battery | Part about $8 to $23, but **soldered** ([iFixit guide](https://www.ifixit.com/Guide/iPod+Nano+6th+Generation+Battery+Replacement/158442), [$14.99 part](https://www.ifixit.com/products/ipod-nano-6th-gen-replacement-battery)). Worth it only if you solder |
| Sleep/Wake button | Best-known fault: sticks or fails ([users](https://discussions.apple.com/thread/5280828)) |
| Screen | Glass and display replace as one part, about $5 to $52 ([parts](https://eoe.works/collections/apple-ipod-nano-6th-generation-parts)) |
| Headphone jack / volume cable | Third-party part available ([parts](https://imods.com/collections/replacement-parts-for-6th-generation-ipod-nano)) |
| Apple repair | None ([MacRumors](https://www.macrumors.com/2017/09/03/ipod-nano-sixth-gen-now-obsolete/)) |
| Storage, internal Bluetooth | No upgrade or mod found |
| Wireless headphones | Add a transmitter: [AirFly](https://www.twelvesouth.com/products/airfly) from about $30 on the headphone jack (untested with the nano), or [KOKKIA i10s](https://www.amazon.com/KOKKIA-i10s-Luxurious-White-Transmitter/dp/B003BWERF8) on the 30-pin port (mixed reviews) |
| Branded watch straps | Mostly discontinued; buy generic |

## For a 6-year-old: stories, songs and a clock

**Good fit:** no browser, ads or store. **Limits:** no games or lessons built in, and the screen is tiny.

| Activity | How |
|---|---|
| Story time | [LibriVox](https://www.techsupportalert.com/free-audio-books-children) classics †; [Storynory](https://kidsinthecity.pl/free-audiobooks-and-podcasts-for-children/) † (much of it aimed at about 7 to 11) |
| Phonics and ABC songs | [Dream English](https://www.dreamenglish.com/abcphonics) free MP3s † (check its terms) |
| Learning to tell time (idea) | Pick an analog clock face |
| Reading aloud (idea) | Child records with a mic headset and plays it back |
| Flashcards (idea, untested) | Make picture cards and sync them as photos |
| Moving around (idea) | Step-count challenge |

### Set it up safely

- [ ] **Keep stock firmware.** A child can't get out of the themed restart screen alone.
- [ ] Set **Volume Limit with a passcode** † ([user guide](https://cdsassets.apple.com/live/6GJYWVAV/user/ma1551_ipod_nano_6thgen_user_guide.pdf)). The slider isn't measured in decibels.
- [ ] Use volume-limited over-ear headphones and check loudness yourself. WHO's child level is **75 dB for up to 40 hours a week** † ([WHO](https://cdn.who.int/media/docs/default-source/documents/health-topics/deafness-and-hearing-loss/standard-summary-make-listening-safe.pdf?sfvrsn=fc114686_14)). About 60% volume is a rough parent rule † ([ATA](https://www.ata.org/protecting-young-people-from-noise-induced-hearing-loss/)).
- [ ] Don't rely on the limit through 30-pin accessories † ([user guide](https://9to5mac.com/wp-content/uploads/sites/6/2010/09/ipod_nano_6thgen_user_guide.pdf)).
- [ ] You choose the content: there is no content filter, and FM radio plays whatever is on air.
- [ ] Turn off Shake to Shuffle for audiobooks.
- [ ] Charge it yourself, never in bed. Supervise cords and the small clip.

## What to do now

1. Charge it and check the battery.
2. Load a few audiobooks and songs, keeping stock firmware.
3. Try it yourself for a week, then set the volume lock and hand it over.

**Still unknown:** whether your unit's battery survived, how well today's computers sync it, and what problems 6G owners hit with theming (no 2026 user reports were found). Several sites, including ifixit.com, support.apple.com, freemyipod.org and macrumors.com, could not be opened.
