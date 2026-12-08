---
layout: page
lang: en
ref: support
permalink: /support/
title: "Support"
description: "How to use Caster Show: getting started, playing on Apple TV, AirPlay and Chromecast, linking your Apple TV, troubleshooting, the ad blocker and contact."
lead: "How to get a web video onto your TV, and what to do when it doesn't work."
---

<nav class="toc" aria-label="On this page" markdown="1">
- [Getting started](#start)
- [Play on an Apple TV](#apple-tv)
- [Play on an AirPlay TV](#airplay)
- [Play on a Chromecast or Google TV](#chromecast)
- [The TV isn't found](#not-found)
- [A video won't play](#wont-play)
- [The ad blocker](#blocker)
- [Privacy in short](#privacy)
- [Contact](#contact)
</nav>

## Getting started {#start}

1. Open Caster Show and go to a page with a video. Type the address, or tap **Paste** to open a link you copied.
2. Tap the blue videos button in the bottom bar. It lists every video on the page; the most likely one is on top.
3. Tap a video to open the player, then choose where it plays under **Play on**: This iPhone, Apple TV, AirPlay or Chromecast.

The first time, iOS asks whether Caster Show may find devices on your local network. Tap **Allow**: without it the app can't find your TV.

Your iPhone or iPad and the TV must be on the same Wi-Fi.

## Play on an Apple TV {#apple-tv}

This is the best way. The Apple TV plays most videos by itself, so you can leave the app, lock the iPhone or take a call. You need an Apple TV with tvOS 17 or later.

### Get the app on the Apple TV

On the Apple TV, open the **App Store**, search for **Caster Show**, download it and open it. It's free.

### Link your iPhone, once

With Caster Show open on the Apple TV, do one of these on the iPhone:

- **With the code.** In the player, tap **Apple TV**, then your TV under **Add Apple TV**. The TV shows a four-digit code. Type it on the iPhone.
- **With the QR code.** In the player, tap **Apple TV**, then **Scan QR code or type address**, then **Scan the QR Code on the TV**, and point the camera at the code on the TV's screen. Only scan the code shown on your own TV.
- **With the address.** On the Apple TV, choose **Can't find this TV?** to see its address. On the iPhone, type it under **By address**.

You can also link without a video open: **Settings → Apple TVs**, or **Connect a TV** on an empty start page.

After that the iPhone connects by itself. When a page has a video and your Apple TV is on, a **Play on** card with the TV's name appears at the bottom of the page: one tap and it plays.

## Play on an AirPlay TV {#airplay}

Many smart TVs (Samsung, LG, Sony and others) and every Apple TV have AirPlay. In the player, tap the **AirPlay** button and choose your TV.

- If the TV isn't in the list, check that AirPlay is turned on in the TV's settings.
- Some videos reach the TV through the iPhone (see [the relay](#relay)). For those, keep Caster Show open and the iPhone on the Wi-Fi.
- AirPlay can't play DASH or WebM videos. Use a Chromecast for those.

## Play on a Chromecast or Google TV {#chromecast}

In the player, tap the **Cast** button and choose your device. Once it connects, the video starts there. The iPhone's volume buttons change the TV's volume.

If your Chromecast isn't listed, see [The TV isn't found](#not-found).

## The TV isn't found {#not-found}

- **Same Wi-Fi.** The iPhone and the TV must be on the same network. A guest network usually keeps devices apart: use the main network for both. A VPN on the iPhone can also hide the TV; turn it off and try again.
- **Local network permission.** On the iPhone, open **Settings → Privacy & Security → Local Network** and turn on Caster Show. On the Apple TV, allow it too when asked.
- **Apple TV.** Open Caster Show on the Apple TV: the iPhone finds it only while the app is open there. If it still isn't listed, link with the QR code or type the address under **By address**. This works on networks where devices can't see each other by themselves.
- **Chromecast.** Some networks (hotels, offices, student housing, some mesh and guest networks) block the way Chromecasts are found. If Google Home on the same iPhone can't see the Chromecast either, the network is blocking it. Use your own router or a hotspot, or another way to play.
- **Still nothing.** Restart the TV and the router, then open Caster Show again.

## A video won't play {#wont-play}

The player says what happened and what you can do. The common cases:

- **DRM.** Videos protected by DRM, as paid streaming services use, can't be played or sent to a TV by Caster Show.
- **The site refuses.** Some sites give their video only to the browser that opened the page. Caster Show then sends it through the iPhone. If the TV still can't play it, play it on the iPhone.
- **The wrong video.** A page often holds several videos, among them ads. Open the videos list and choose another one.
- **No video found.** Start the video on the page first; some sites load it only then. If the list stays empty, try **Request Desktop Website** in the page menu (the three dots).
- **The link has expired.** A video opened from History may no longer exist at its old address. Caster Show opens the page again so you can start it from there.
- **The format.** AirPlay and the Apple TV play HLS and MP4. DASH and WebM play on a Chromecast only.

### Through the iPhone (the relay) {#relay}

Some videos need details that only the browser has, such as the site's cookies. For these, the iPhone fetches the video and passes it to the TV over your Wi-Fi. The player says **through this iPhone** when it does. Keep Caster Show open and the iPhone on the same Wi-Fi as the TV while it plays. On an Apple TV you can also choose **Try through this iPhone** after a video was refused.

## The ad blocker {#blocker}

Caster Show blocks ads, pop-ups and redirects. The shield to the left of the address shows how many things were blocked on the page. Tap it to:

- turn blocking on or off for every site (**Block Ads & Pop-ups**) or for the site you're on, if it doesn't work with blocking;
- hide something that got through (**Hide an Element…**, then tap it);
- update the filter lists (**Update**).

The filter lists are EasyList and EasyList Italy. The app downloads them and refreshes them every few days. No ad blocker catches everything.

## Privacy in short {#privacy}

- No account, no ads of our own, no analytics of our own, no tracking.
- History, bookmarks, tabs and cookies stay on your device. Private tabs leave nothing behind.
- You can turn off **Save Video History** in Settings → Privacy, and clear your history in **History → Clear**.
- The camera is used only when you scan the code on your TV.

The details are in the [privacy policy]({% include prefix.html %}privacy/).

## Contact {#contact}

Write to {% include email.html %}. It helps to name the site, the kind of TV and what the player said.

If we ask for a log: turn on **Settings → Help → Debug Mode**, repeat the problem, then share the file from the same screen. The log names sites, not full addresses, and nothing is sent unless you share it.
