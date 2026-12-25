# ReefPing

![Three ReefPing panels on desk stands, showing the same live readings: 4.3-inch, 7-inch and 4-inch](docs/images/marketing/hero-panels.jpg)

**Your reef at a glance. Your Apex at your fingertips.**

ReefPing is a dedicated touchscreen dashboard for your Neptune Apex aquarium controller, available for 4-inch, 4.3-inch and 7-inch displays, including a higher-resolution 7-inch (ESP32-P4, 1024×600). See live water parameters, equipment status and ReefPing's own warnings at a glance—without opening your phone.

Apex names and raw OPEN/CLOSED switch states can be difficult to interpret. ReefPing lets you give outlets, switches and feeds meaningful names and define what *normal* means for each switch: **green is OK, red needs attention**, whether normal is open or closed. It displays your Apex data without renaming devices or changing their programming.

Place ReefPing beside your tank or anywhere else you want an aquarium dashboard. You can also **share room stats (temp, CO₂, RH)** from a sensor-equipped panel in the fish room to other ReefPing displays on your local network, without installing sensors in rooms that don't affect the tank. No cloud account, subscription or separate app required.

![ReefPing home page in the Modern dials style: temperature and pH dials above salinity, alkalinity and calcium dials, with room temperature, CO₂ and humidity along the bottom](docs/images/marketing/7in/home.png)


## Why ReefPing

- **Names that make sense.** Replace cryptic Apex labels on your ReefPing screens with descriptive names for outlets, switches and feeds—without changing the Apex configuration.
- **Instantly meaningful switch status.** Define each switch's normal OPEN or CLOSED state. Green means normal; red flags a condition that needs attention.
- **Your aquarium at a glance.** Live probes, switches and outlets refresh every 10 seconds across customizable pages, with historical trends for supported readings.
- **Water changes without surprises.** Prominent maintenance controls, deliberate activation and a full-screen reminder while maintenance is running.
- **See and hear what needs attention.** Local visual alerts and optional warning, alarm and notification sounds. ReefPing derives probe warnings from Apex-configured ranges or user-entered ranges in the ReefPing web interface, and switch warnings from each switch's expected normal state configured in ReefPing. It cannot directly read or display Apex Fusion generated alerts (but can show your Apex programmed alarm outlets).
- **Share room stats (temp, CO₂, RH).** Monitor the fish room from other ReefPing displays without adding sensor hardware to each one.
- **Configure and control confidently.** Edit on the touchscreen or via the local browser interface; feed and outlet commands require confirmation. Export/import settings and update the firmware over Wi-Fi.

## Meaningful names without changing your Apex

Apex device names can be short and hard to remember. ReefPing lets you give **outlets, switches and feed modes** clear, descriptive labels on the dashboard while leaving their original Apex names and programming intact. That means a label such as `LSmp-C` can become **Sump Level**, `RtnPmpW` can become **Return Pump**, and **Feed A** can become **Coral Feeding**.

| Apex name | Name displayed on ReefPing |
|---|---|
| `LSmp-C` | **Sump Level** |
| `RtnPmpW` | **Return Pump** |
| `FeedA` | **Coral Feeding** |

| Original Apex outlet name | Descriptive ReefPing name |
|:---:|:---:|
| ![Edit name screen showing RtnPmpW](docs/images/marketing/7in/rename-before.png) | ![Edit name screen showing Return Pump](docs/images/marketing/7in/rename-after.png) |

Names can be changed on the panel or from the browser-based configuration page. You can also designate a feed or outlet as **Water Change** or **Maintenance**, giving it the dedicated protected controls described below.

## Switch status you can understand instantly

An Apex switch reports **OPEN** or **CLOSED**, but neither state automatically means something is wrong. A sump-level switch may be *normally closed*, while a floor-leak switch may be *normally open*.

Tell ReefPing the normal state for each switch and it translates the raw reading into a simple visual indication: **green for normal, red for attention required**, regardless of whether the physical switch is open or closed. Give it a descriptive label such as **Sump Level**, **Skimmer Cup Full** or **Floor Leak**, and the dashboard becomes understandable at a glance.

![Apex Dashboard versus ReefPing switch-status comparison: raw OPEN/CLOSED indicators versus meaningful names and green normal/red abnormal states](docs/images/marketing/switches-comparison.webp)

You can also configure a switch-specific warning or alarm sound—for example, a gentle alert when the skimmer cup fills or a more urgent alarm for a leak. A switch must have an expected normal state configured before it can trigger a state-based alarm.

### Audible warnings and notifications

ReefPing provides configurable local sounds for alarms, warnings and other notifications, including quiet/mute schedules. You can use Apex's native Alarm outlets that you have programmed (eg. EmailAlm, SndAlm, SndWrn, FMM-Alarm) to trigger sounds and alerts on ReefPing - these get special alarm icons and warning tiles. Note: ReefPing cannot read or display Fusion alarms, does not send phone notifications, and does not replace Apex failsafes.

## Configure it on the device

Set up ReefPing on the panel: join Wi-Fi, discover your Apex and log in. Arrange your tiles, rename switches, outlets and feeds, and configure pages directly from the touchscreen—no computer required.

![First setup step 2 on the panel: searching the network, with the Apex named Reef Tank found](docs/images/marketing/7in/apex-scan.png)

![The Panel Editor showing the home page with live tiles and buttons for Cancel, Page overview, Feeds & outlets, and Save & restart](docs/images/marketing/7in/edit-page.png)

| Tap a tile to change it | Pick from what your Apex has |
|:---:|:---:|
| ![Tile options: Edit name, Replace item, Move tile, Remove from page](docs/images/marketing/7in/edit-tile.png) | ![A scrolling list of probes with their current readings](docs/images/marketing/7in/edit-picker.png) |

### Use your own units

Change the unit shown beside a probe's reading, such as `dKH` on a pH-type probe that you use for alkalinity. Set **Units label** on the setup page, up to 6 characters. It changes the label only; the number is not converted.

### Arrange your pages

![Thumbnails of three status pages with move and delete buttons](docs/images/marketing/7in/edit-overview.png)

- Add up to 10 status pages, reorder them and remove the ones you don't want.
- Build your Feeds & outlets screen: move feed buttons, order outlets and name each list. Name your feeds something memorable.
- Choose each switch's normal state while seeing whether it's open or closed right now.
- Nothing changes until **Save & restart**. **Cancel** throws the draft away.

![The editor's Feeds & outlets screen with four feed buttons and an ordered list of outlets](docs/images/marketing/7in/edit-feeds.png)

Prefer a bigger work space? A PIN-protected setup page does the same from a phone or computer browser, with drag and drop. Scan the QR code on the panel to open it.

![The panel's Settings screen with the setup page address and its QR code](docs/images/marketing/7in/setup-qr.png)

<p align="center">
  <img src="docs/images/marketing/web-config.png" width="70%" alt="Browser setup page: the Pages section with the panel's status pages, and the Feeds &amp; controls section">
</p>

### Back up, restore and update over Wi-Fi

Export your ReefPing settings to a file for safekeeping or to make moving a configuration easier. Import a saved settings file from the setup interface instead of rebuilding your layout and preferences from scratch. From the panel or the setup page, **Check for update** finds the latest release here and, after you answer Yes on the panel, downloads and installs it. You can also upload a firmware file yourself over your local network. No USB cable is needed for routine updates. 

## Live probes

Large tiles for the readings you watch most, smaller ones for the rest. Each shows its alarm range, which way it's heading and a graphical 24-hour trend. Shown here as Modern dials; LED, bar and rail gauges, and Technical and Classic styles, are available too (see [Make it yours](#make-it-yours)).

Tap any probe for its history, 12 hours to 7 days, with the low, the high and the average.

![pH detail panel with a 7-day graph between its minimum and maximum lines, and the low, high and average](docs/images/marketing/7in/detail-ph-week.png)

## Live outlets

Put any outlet on a status page. A filled circle is on, a hollow one is off so you can see at a glance if your skimmer is on, and the text says whether the Apex is running it (**auto**) or someone has forced it (**manual**). A forced outlet gets a yellow outline, so a heater left on by hand stands out.

![Equipment page in Modern dials: outlet status tiles for the refill pump and fuge light, calcium dosing, Kalk pH dial and the leak and ATO switches](docs/images/marketing/7in/equipment.png)

Outlets can be set for display only, or have a hidden hold-to-control popup for manual override.

**Outlet alarms.** Tick **Use as alarm/warning** on an outlet tile to be told when it is ON or OFF, with a warning or alarm sound, a bell and a red tile. The Apex's own alarm outputs are set up this way automatically. It is a convenience, not an aquarium failsafe.

![Equipment page with the Apex Alarm outlet tile in red with a ringing bell icon, and an Apex Alarm is ON banner across the top](docs/images/marketing/7in/outlet-alarm.png)

![OFF, AUTO and ON choices for the Tank Heater, with Cancel](docs/images/marketing/7in/outlet-hold.png)

## Feeds and controls

Apex Feeds A-D are easily available and can be renamed something useful rather than just FeedA. The panel shows a live countdown and can make an optional notification sound when the feed is complete.

Feeds and outlets are separate half-screen popups, opened from the fish and outlet icons at the lower right of any page. The page behind stays visible.

![Feed popup over the home page with four named feed buttons: Fish, Coral, Pellets and Auto Feed](docs/images/marketing/7in/feed-sheet.png)

![Outlets popup with Return Pump, Skimmer, Tank Heater, Cooling Fan and Refill Pump, each with Off, Auto and On controls and a colour-coded state](docs/images/marketing/7in/outlets-sheet.png)

While a feed runs, the Fish button counts it down and a **Cancel feed** button appears. A strip across the top also counts it down on whichever page you're on: **Active Feed: Fish 04:57**. If there's an alarm too, the strip stays red and takes turns between the alarm and the feed.

![Feed popup during a feed: the Fish button shows its countdown and a Cancel feed button sits beside Done](docs/images/marketing/7in/feed-running.png)

Every command asks **Yes or No** first, and the question closes itself if you walk away.

![Confirmation asking Start Fish? with No and Yes buttons](docs/images/marketing/7in/confirm.png)

## Water changes and maintenance made safer

**A dedicated maintenance mode that helps prevent accidental activation—and makes it hard to forget when you're finished.**

If you've configured an Apex Feed mode or virtual outlet to manage water changes or aquarium maintenance, ReefPing can turn it into a dedicated **Water Change** or **Maintenance** control.

**Prevent accidental starts.** Name a feed or outlet "Water Change" or "Maintenance", or select it in ReefPing's configuration. ReefPing gives it a distinctive red control that requires a two-second press and confirmation before starting.

**Know when maintenance is running.** Once activated, ReefPing switches to a prominent, full-screen red maintenance display:

- **Feed mode:** A countdown shows how much time remains in the Apex feed cycle.
- **Virtual outlet:** A count-up timer shows how long maintenance has been active.

**Don't forget to turn things back on.** For virtual-outlet maintenance, configure an audible reminder if the mode has been left active beyond your chosen time. When finished, use **Hold to end** and confirm to stop the feed or return the outlet to AUTO.

**Additional safeguards.** ReefPing checks available Apex outlet programming and avoids automatically selecting outlets whose recognized program rules can turn them on independently. This reduces the risk of unintended maintenance activation, although it cannot detect every possible programming scenario. Your Apex remains responsible for equipment operation and safety.

![Full-screen red Water Change display with a count-up timer and a Hold to end button](docs/images/marketing/7in/water-change.png)

## Dosing and equipment

- **DOS:** today's volume on the tile with an hourly bar graph, and history for 12 hours to 7 days.
- **Trident:** alkalinity, calcium and magnesium.
- **EB832:** watts, amps and volts, down to each outlet.
- **WAV pumps:** speed, temperature and status.

![Alk Dosing detail popup: 13.5 mL today, 24 hourly dose bars, and today, yesterday and average-day totals](docs/images/marketing/7in/detail-dose.png)

## Share room stats (temp, CO₂, RH) across displays

**See the fish room's environment wherever you check your reef.** The temperature, CO₂ and relative humidity in the room housing your aquarium can matter more than the air surrounding a display in another part of your home.

Connect an optional Sensirion SCD41 sensor to one ReefPing in the fish room and enable **Share this panel's sensor**. Other ReefPing devices on your local network can then show the same **room stats (temp, CO₂, RH)**, without extra sensors or wiring in rooms that do not affect your aquarium. This gives you the relevant readings wherever you have a ReefPing and avoids unnecessary hardware costs.

Receiving panels can discover the sharing panel or connect to its address. Sharing stays on the local network and can be turned off.

CO₂ readings change colour as levels rise. A temperature offset helps account for warmth from nearby electronics. 

![Home page with a round callout enlarging the room CO₂ reading, 1246 ppm, shown in the warning colour](docs/images/marketing/7in/co2-callout.png)


## Make it yours

Pick a **screen style** (Modern, Technical or Classic), a **gauge style** (dials, LED, bars or rail) and one of five **colour themes** (Sunset, Ocean, Kelp, Coralline and Mono). Show or hide the 24h graph. Pages can rotate on their own, and the screen can dim when idle or on a schedule, including off overnight.

![Six looks: Technical dials (Ocean), Modern LED (Kelp), Classic bars (Coralline), Modern rail (Mono), Classic dials (Sunset) and a 4-inch Modern LED screen](docs/images/marketing/7in/themes.png)

Top row: Technical dial, Modern LED, Classic bar. Bottom row: Modern rail, Classic dial in the orange Sunset theme, and the 4-inch screen with Modern LED.

## Choose your screen

ReefPing's touchscreen experience spans three sizes, with layouts tailored to the available space:

| Panel | Display | Firmware and hardware |
|---|---|---|
| **4-inch square** — Waveshare ESP32-S3-Touch-LCD-4B | 480×480 | Dedicated 4-inch layout, built-in speaker. [4-inch firmware](https://github.com/SteveW25561/reefping/releases) (`Reefping-4in-*.bin`) |
| **4.3-inch wide** — Waveshare ESP32-S3-Touch-LCD-4.3 | 800×480 | Same firmware and UI as the 7-inch screen, with CO₂ sensor and buzzer. [Shared 4.3-/7-inch firmware](https://github.com/SteveW25561/reefping/releases) (`Reefping-7in-*.bin`) |
| **7-inch wide** — Waveshare ESP32-S3-Touch-LCD-7 | 800×480 | Full-size wide layout, with CO₂ sensor and buzzer. [Shared 4.3-/7-inch firmware](https://github.com/SteveW25561/reefping/releases) (`Reefping-7in-*.bin`) |
| **7-inch P4** — Waveshare ESP32-P4-WIFI6-Touch-LCD-7B ([amazon.com](https://www.amazon.com/dp/B0HND1VRKR) · [amazon.ca](https://www.amazon.ca/dp/B0HND1VRKR)) | 1024×600 | The wide layout drawn sharper, with sound through an add-on [speaker](bom/BOM.md#7-inch-p4-1024600) and an optional CO₂ sensor. [Its own firmware](https://github.com/SteveW25561/reefping/releases) (`Reefping-7b-*.bin`) |

The 4.3-inch and 7-inch displays use **identical firmware and code**: both are 800×480, and the difference is physical screen size. Both have been validated on real hardware. The 4-inch has its own square-screen layout and firmware, also running on a validated physical board. The 7-inch P4 is a different board from the other 7-inch one, with its own firmware; it has been run on one real board and is newer and less proven than the others. Check the model name on your board.

<p align="center">
  <img src="docs/images/marketing/7in/home.png" width="61%" alt="Home page on the 7-inch 800×480 display">
  <img src="docs/images/marketing/4in/home.png" width="36.6%" alt="Home page on the 4-inch 480×480 display, with room stats along the top">
</p>

<p align="center">
  <img src="docs/images/marketing/4in/grid.png" width="36.6%" alt="4-inch equipment page with wave pump dials, energy, the tank heater, alk dosing, Kalk pH and switches">
  <img src="docs/images/marketing/4in/detail-dose.png" width="36.6%" alt="4-inch Alk Dosing detail with 24 hourly dose bars and daily totals">
</p>

## Enclosures and desk stands

ReefPing includes **3D-printable enclosures** for wall mounting or desktop placement, designed for an aquarium environment where splashes and humidity are practical concerns.

- **Splash-conscious construction.** Front frames, internal splash guards/baffles, sheltered openings and purpose-designed vents help reduce the chance of incidental water reaching the electronics.
- **Airflow and sound where needed.** A CO₂ sensor must sample room air and a buzzer must let sound out, so the designs deliberately include vents and openings. Baffles and indirect vent paths help shield them, but cannot seal them.
- **Printed and fit-checked** against real 4-inch, 4.3-inch and 7-inch boards, with the CO₂ sensor and buzzer fitted on the 4.3-inch and 7-inch builds. The **7-inch P4 case and stand are new: designed in CAD, not yet printed or fit-checked.** Files are in [`3d-prints/`](3d-prints/README.md), with editable CAD alongside.

**These enclosures are splash-risk-reduction designs, not waterproof or water-resistant-rated housings.** They cannot eliminate the risk of water ingress. Position the display away from direct sprays, leaks, salt creep and condensation, and follow appropriate electrical precautions.

## Setup ReefPing

### First boot

1. **Flash the board** for your screen size: [flashing guide](docs/flashing.md) (or use the [web installer](https://steveW25561.github.io/reefping/)).
2. On first boot ReefPing asks for a Wi-Fi network. Pick the **same network your Apex is on**. ReefPing uses **2.4 GHz networks only**.
3. Once joined, it searches your network for your Apex. If it finds it, select it.
   - If it isn't found, enter your Apex's IP address manually.
4. Enter your Apex login details.
   - If you skip login, ReefPing shows only temperature, pH, salinity and Trident values (if you have a Trident). There are no controls or feeds until you log in.
5. The unit saves, restarts, and reconnects to Wi-Fi and your Apex automatically.

### Settings

Press the **settings icon** in the lower left corner.

- **Configure Panels** lets you choose the probes, outlets and switches shown on the ReefPing screen.
- For advanced settings and a larger workspace, open the ReefPing local configuration webpage, or scan the URL shown on the panel. You set a **PIN code** to access the configuration settings.
- To log in again, or connect to a different Wi-Fi network or Apex, use the **Wi-Fi and Apex connection** button.
- A **Factory Reset** deletes your login, settings and Apex credentials. Do this before passing your ReefPing to another person.

### Explore the options

Explore the preferences, themes, colours and widget styles on the panel or the webpage. Most settings can be changed from the panel itself. The webpage adds settings backup and restore, firmware upgrade, advanced probe settings, and detailed alarm and screen-dimming options.

## Good to know — important limitations

- **Your Apex programming and names stay untouched.** ReefPing cannot change Apex programs or device names. The descriptive names you choose exist only in ReefPing. Its optional, confirmation-protected controls can start or stop Apex feed modes and change supported outlet operating states, but do not edit Apex programming.
- **ReefPing cannot read or display Apex alerts or alarms.** Its warnings are **independently derived** from the live data it receives, not copied from Apex or Apex Fusion alarm notifications:
  - **Probes (such as temperature and pH):** ReefPing compares readings against ranges configured in Apex or user-entered ranges set in the **ReefPing web interface**.
  - **Switches:** ReefPing compares OPEN/CLOSED readings against the **normal state you define in ReefPing**. Switch warnings are not based on Apex switch programming.
- **Not a safety device.** ReefPing's independently derived warnings do not replace Apex alarms, notifications, programming or failsafes.
- **Alerts are local.** Visual warnings and optional sounds appear on the panel, not on phones. The 4-inch has a speaker, the 7-inch P4 takes an add-on speaker, and the 4.3- and 7-inch S3 boards use an [add-on buzzer](docs/wiring.md#buzzer-43-inch-and-7-inch).
- **Apex login:** live readings work without it. Controls, dosing history, Apex alarm ranges and module names need it.
- **Your network:** setup and room-stats sharing use the local network; the setup page uses plain HTTP, and Wi-Fi and Apex passwords are stored unencrypted on the panel. Shared room stats are accessible to devices on that network when sharing is enabled. Use a network you trust, and factory reset before passing the panel on.
- **Coverage:** features depend on your Apex model, firmware and modules. It has been tried on one real Apex; COR pumps and Trident NP are untested.
- **Downloads and updates:** firmware files are on the [Releases](../../releases) page. A panel can check for and install the latest release itself (only when you ask; it is new and still being tested), or you can upload the correct file yourself. The validated 4.3-inch and 7-inch boards use the same firmware image.

## Disclaimer

**Use at your own risk.** ReefPing connects to your Neptune Apex and can control live aquarium equipment (feeds and outlets). It is **your responsibility** to make sure it is set up, used and monitored properly. ReefPing is not a safety device and does not replace your Apex's alarms, notifications, programming or failsafes, or your own monitoring of your aquarium.

ReefPing is an independent project and is **not affiliated with or endorsed by Neptune Systems**. Apex is a trademark of Neptune Systems.

See the full disclaimer in the [LICENSE](LICENSE).

## Build and flash it

1. [**Bill of materials**](bom/BOM.md) · Amazon shopping lists: [amazon.com](https://www.amazon.com/hz/wishlist/ls/3KUSQ8Q1TW0B7?ref_=wl_share) · [amazon.ca](https://www.amazon.ca/hz/wishlist/ls/1MACTUAEADW4U?ref_=wl_share)
2. [**3D prints**](3d-prints/README.md)
3. [**Build and wiring guide**](docs/build.md) · [wiring details](docs/wiring.md)
4. [**Flashing guide**](docs/flashing.md): firmware files are on the [Releases](https://github.com/SteveW25561/reefping/releases) page.

## Bugs and feedback

Open an [issue](../../issues) with your screen size, firmware version and Apex setup.

## License

ReefPing is free for **personal, non-commercial use only**. You may remix and share the 3D print files non-commercially with credit. Commercial use, redistributing the firmware or docs, and using the ReefPing logo outside your own ReefPing device are not permitted. See [LICENSE](LICENSE).
