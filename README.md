<p align="center">
  <a href="https://belgianwaves.com/glassmate/">
    <img src="assets/glassmate-preview.png" alt="GlassMate for Google Glass — Android 8.1 Oreo Firmware, Gemini Live &amp; HUD Apps for Explorer Edition (XE) and Enterprise Edition 2 (EE2)" width="100%" />
  </a>
</p>

<h1 align="center">GlassMate for Google Glass (XE &amp; EE2)</h1>

<p align="center">
  <strong>Turnkey Android 8.1 Oreo firmware, Gemini Live AI, Bluetooth A2DP audio &amp; 10 voice-driven phone-cast HUD apps for Google Glass Explorer Edition (XE / XE-C) and Enterprise Edition 2 (EE2).</strong>
</p>

<p align="center">
  <a href="https://belgianwaves.com/glassmate/"><strong>🌐 Official Website &amp; Docs</strong></a> ·
  <a href="https://belgianwaves.com/glassmate/#demo"><strong>▶ Watch 1-Min Live Hardware Demo</strong></a> ·
  <a href="https://belgianwaves.com/glassmate/#downloads"><strong>⬇ Download Flash Kits &amp; Companion APK</strong></a> ·
  <a href="https://belgianwaves.com/glassmate/#qa"><strong>❓ FAQ</strong></a> ·
  <a href="https://bsky.app/profile/belgianwaves.bsky.social"><strong>🦋 Bluesky</strong></a>
</p>

---

## Overview — *Your phone, on your glasses.*

**GlassMate** revives **Google Glass** (**Explorer Edition XE / XE-C** and **Enterprise Edition 2**) as lightweight, all-day, voice-driven AI and heads-up display (HUD) smart glasses.

As standalone wearables on a tiny battery, classic Google Glass hardware showed its age — especially after Google retired the Explorer Edition's Android 4.4 KitKat / MyGlass cloud infrastructure. As **thin display-and-voice peripherals**, however, the hardware remains remarkable: a crisp optical prism HUD, camera, microphone, temple speaker, and capacitive touchpad in a featherweight titanium frame.

**GlassMate** offloads all heavy compute — networking, OAuth logins, media decoding, speech/LLM inference, and app state — to your modern Android phone, keeping only a tiny generic HUD/voice/camera runtime on the glasses:

- **Tailored Android 8.1.0 Oreo Firmware Kits** for **both** Google Glass **Enterprise Edition 2 (`EE2`)** and **Explorer Edition (`XE` / `XE-C`)** — unifying both generations at a crisp `640×360` (`160 dpi`) HUD layout with Bluetooth `A2DP` headphone audio sink, `AVRCP` Now Playing album art, silent USB/Bluetooth onboarding, and automatic Wi-Fi + charger OTA updates baked in.
- **Gemini &amp; Gemini Live with POV Camera + App Tool Calling** — long-press from the clock dashboard for a continuous, low-latency voice conversation that can see through the Glass camera, look up places, read/schedule events, or launch YouTube, Spotify, radio, TV, and navigation hands-free.
- **10 Voice-Driven Phone-Cast HUD Apps** — **YouTube**, **Spotify** (with synced lyrics), **Bluesky** (with post &amp; full-article TTS read-aloud), **Weather &amp; Precipitation Radar**, **Voice-Tracked Teleprompter**, **Web &amp; Streaming Video Browser**, **Shazam**, **Live Radio**, **Live TV**, and **Rail Planner** — installed and updated over the air from **GlassMate Companion**.

---

## ▶ 1-Minute Live Hardware Capture

<p align="center">
  <a href="https://belgianwaves.com/glassmate/#demo">
    <img src="assets/demo-poster.jpg" alt="Watch the 1-minute live Google Glass hardware capture on belgianwaves.com/glassmate" width="88%" />
  </a>
</p>

> **[Watch the full 1-minute live hardware capture (with Gemini Live &amp; YouTube tool-call audio) on belgianwaves.com/glassmate →](https://belgianwaves.com/glassmate/#demo)**

---

## Supported Google Glass Hardware

| Generation | SoC &amp; Specs | Base Requirement | GlassMate Android 8.1 Oreo Highlights |
| :--- | :--- | :--- | :--- |
| **Google Glass Enterprise Edition 2 (`EE2`)** | Qualcomm Snapdragon XR1 quad-core, 3 GB RAM, USB-C, 5 GHz `802.11ac` Wi-Fi, 8 MP camera | Official [`OPM1.221111.001`](https://developers.google.com/glass-enterprise/downloads/system-images) | 60 FPS H.264 HUD casting, Bluetooth `A2DP` media + `HFP 1.6` hands-free phone calls, `AVRCP` album art, 8 MP instant-shutter camera sync, ~1.6%/hr deep XR1 standby |
| **Google Glass Explorer Edition (`XE` / `XE-C`)** | TI OMAP4430 dual-core (1.008 GHz burst), PowerVR SGX 540 GPU, Micro-USB, 2.4 GHz Wi-Fi, 5 MP camera | Official [`XE24`](https://developers.google.com/glass/tools-downloads/system) with unlocked bootloader | Custom **Android 8.1.0 Oreo** upgrade from retired Android 4.4 KitKat/GDK, SGX 540 hardware GPU acceleration, Bluetooth `A2DP` temple audio, adaptive 2.4 GHz BT/Wi-Fi coexistence, 5 MP Ducati instant-shutter stills &amp; H.264 video, Eco Wi-Fi sleep |

---

## Downloads &amp; 4-Step Quick Start

All turnkey firmware flash kits (including macOS, Linux, and Windows flash scripts) and the phone companion APK are hosted directly on **[belgianwaves.com/glassmate](https://belgianwaves.com/glassmate/#downloads)**:

| Package | Target | Direct Link |
| :--- | :--- | :--- |
| **Glass EE2 Flash Kit** (`~615 MB`) | Google Glass Enterprise Edition 2 | [**Download `glass-ee2-flashkit.zip`**](https://belgianwaves.com/645429a5-d519-4e5e-adfb-deb2e11bef87/glassmate/glass-ee2-flashkit.zip) |
| **Glass XE Oreo Flash Kit** (`~305 MB`) | Google Glass Explorer Edition (XE / XE-C) | [**Download `glass-xe-oreo-flashkit.zip`**](https://belgianwaves.com/645429a5-d519-4e5e-adfb-deb2e11bef87/glassmate/glass-xe-oreo-flashkit.zip) |
| **GlassMate Companion** (`~97 MB`) | Android Phone (`Android 10+`) | [**Download `glassmate_companion.apk`**](https://belgianwaves.com/645429a5-d519-4e5e-adfb-deb2e11bef87/glassmate/glassmate_companion.apk) |

### Setup in 4 Steps
1. **Flash the tailored Glass image once from a computer:** Ensure your headset is on Google's final official firmware (`OPM1.221111.001` on EE2, or unlocked `XE24` on XE), extract the Flash Kit, and run `./flash-ee2.sh` / `./flash-xe.sh` (macOS &amp; Linux) or `flash-ee2.bat` / `flash-xe.bat` (Windows). Your glasses boot straight into **GlassLauncher** with all on-glass apps, permissions, Bluetooth A2DP sink, and wireless OTA self-updates pre-configured.
2. **Install GlassMate Companion** on your Android phone.
3. **Run the USB Onboarding Wizard:** Connect your glasses to your phone with a USB-C / OTG cable. Because ADB and privileged pairing are pre-configured in the firmware image, Bluetooth bonding completes silently with zero headset confirmation prompts alongside your Gemini API key, language preferences, and Wi-Fi credentials.
4. **Install cast-ready phone apps:** Open the **Apps** tab inside **GlassMate Companion** to install or update any of the phone apps below over the air.

---

## Adaptive 3-Tier Backbone (`USB` &gt; `Wi-Fi` &gt; `Bluetooth`)

Underneath every voice command and HUD stream sits an automatic link between phone and glasses that shifts seamlessly across three transports without dropping your session:

- **Always-on Bluetooth (`BT`):** Outdoors or on the move with zero Wi-Fi or hotspot required — voice commands, Gemini answers, phone notifications, turn-by-turn navigation cards, live speech translation subtitles, and lightweight HUDs run all day on minimal battery.
- **Automatic Wi-Fi Promotion (`TCP`):** Whenever phone and glasses share a Wi-Fi network (or mobile hotspot), the link promotes automatically to local `TCP` — unlocking high-frame-rate `640×360` H.264 video casting, 640×360 head-tracked live moving-map navigation, and fast photo/video gallery sync.
- **Wired USB Tether (`USB`):** Plug into your phone over USB-C / OTG for zero-interference wired loopback while powering the glasses on flights or long trips.
- **Eco Wi-Fi Sleep &amp; Smart Audio Routing:** When the prism rests off-charger, Wi-Fi powers down to idle on low-power Bluetooth and wakes automatically on cast summon. Audio routes automatically to your phone's Bluetooth earbuds when connected, or to the Glass temple speaker otherwise.

---

## Platform Features &amp; Cast-Ready App Suite

### Built-In Companion Services
- **Gemini Live &amp; Voice Assistant** — Continuous two-way voice + POV camera vision + tool calls into installed apps.
- **Dual-Mode Navigation** — Turn-by-turn maneuver cards over Bluetooth anywhere, plus a compass head-tracked `640×360` live moving map over Wi-Fi/USB.
- **Live Speech &amp; Camera Translation** — Real-time translated subtitles streamed to your prism (EN, FR, DE, ES, IT, NL, JA, ZH, RU) plus instant menu/sign camera translation.
- **Dual-Pane `GlassLauncher` Dashboard** — Live link badge (`BT` / `TCP` / `USB`), phone notification cards, Bluetooth `AVRCP` Now Playing cover art, LiveCards, and recents-ordered voice/tap app drawer.
- **Instant-Shutter Camera Sync** — Hardware shutter button snaps 8 MP (EE2) / 5 MP (XE) stills or H.264 video with verified automatic sync to your phone's gallery.

### The 10 Phone-Cast HUD Apps
| App | Description | Example Voice Summon | In-Cast Voice / Touchpad Controls |
| :--- | :--- | :--- | :--- |
| **MyTube** | YouTube search, subscriptions &amp; 640×360 video HUD | `"search on youtube (…)"` | `next video`, `previous video`, `pause video`, `play video`, `close session` |
| **MirageSpotify** | Spotify tracks, albums, artists, Liked Songs &amp; real-time synced lyrics | `"search on spotify (…)"`, `"play liked songs on spotify"`, `"connect to spotify"` | `play`, `pause`, `next song`, `previous song`, `enable lyrics`, `disable lyrics`, `close session` |
| **Tenebres** | Bluesky timeline &amp; feeds on your HUD with TTS post + full-article readout | `"show timeline"`, `"cast feed"` | `next post`, `previous post`, `next feed`, `read post`, `stop reading`, `close session` |
| **MirageWeather** | Swipeable multi-day forecast &amp; animated precipitation rain radar | `"show weather"`, `"will it rain"`, `"show radar"` | `next day`, `previous day`, `close session` |
| **MiragePrompt** | Offline Vosk voice-tracked teleprompter that auto-scrolls as you speak | `"open teleprompter"`, `"start prompt (…)"` | `pause`, `resume`, `restart`, `next prompt`, `close session` |
| **Mirage Browser** | Full phone web browser mirroring active tabs &amp; streaming video + article reader | Cast toggle in browser toolbar | Touchpad scroll/tap, `close session` |
| **MirageShazam** | Identifies music playing around you and pushes title, artist &amp; cover art to Glass | `"identify song"`, `"what's this song"` | `close session` |
| **Belgian Waves** | Live Belgian radio streaming with real-time album cover art &amp; track metadata | `"tune in to the radio"`, `"play radio"` | `play`, `pause`, `close session` |
| **Vrt Nu** | Live VRT television channels &amp; VOD program search on the Glass HUD | `"show live tv"`, `"find on tv (…)"` | `next channel`, `previous channel`, `pause video`, `play video`, `close session` |
| **MirageRails** | Live Belgian NMBS rail departures &amp; connections from your nearest station | `"find a train to (…)"` | `next train`, `previous train`, `close session` |

*(During any cast, **swipe up** on the temple touchpad to toggle offline on-glass `Vosk` voice commands on/off, or **swipe down** to close the session.)*

---

## Feedback, Bug Reports &amp; App Ideas

This repository serves as the public documentation, release tracker, and community issue tracker for **GlassMate for Google Glass**:

- **Full documentation, Q&amp;A &amp; downloads:** [**https://belgianwaves.com/glassmate/**](https://belgianwaves.com/glassmate/)
- **Found a bug or flashing quirk on XE or EE2?** Open an [**Issue**](../../issues) with your Glass model (`XE` or `EE2`) and Android phone model.
- **Have an idea for a new Glass HUD app?** Open a [**Feature / App Request**](../../issues) or reach out via [**belgianwaves@gmail.com**](mailto:belgianwaves@gmail.com) / [**@belgianwaves.bsky.social**](https://bsky.app/profile/belgianwaves.bsky.social).
