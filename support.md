---
layout: help
lang: en
ref: support
permalink: /support/
title: "Support"
description: "How to use Caster Show: playing on Apple TV, Google TV, Chromecast and smart TVs from an iPhone, iPad or Android phone, troubleshooting, the ad blocker and contact."
lead: "Choose your phone and your TV to see how they work together. Help with problems is further down."
---

<nav class="toc" aria-label="On this page" markdown="1">
- [The TV isn't found](#not-found)
- [A video won't play](#wont-play)
- [What plays where](#formats)
- [Through the phone](#relay)
- [The ad blocker](#blocker)
- [Privacy in short](#privacy)
- [Contact](#contact)
</nav>

## The TV isn't found {#not-found}

- **Same Wi-Fi.** The phone and the TV must be on the same network. A guest network usually keeps devices apart: use the main network for both. A VPN on the phone can also hide the TV; turn it off and try again.
- **Permission on the iPhone.** The first time, iOS asks whether Caster Show may find devices on your local network. If you didn't allow it, open **Settings → Privacy & Security → Local Network** and turn on Caster Show. On the Apple TV, allow it too when asked.
- **A TV with the Caster Show app.** Open the app on the TV: phones find it only while it is open there. If it still isn't listed, link with the QR code or type the address the TV shows under **Can't find this TV?**. That also works on networks where devices can't see each other by themselves.
- **Chromecast and Google TV.** Some networks (hotels, offices, student housing, some mesh and guest networks) block the way they are found. If Google Home on the same phone can't see the device either, the network is blocking it. Use your own router or a hotspot, or another way to play.
- **Smart TVs.** On an iPhone, check that AirPlay is turned on in the TV's settings. On Android, turn the TV on first, and look at its screen: some TVs ask once whether the phone may play on them.
- **Still nothing.** Restart the TV and the router, then open Caster Show again.

## A video won't play {#wont-play}

The player says what happened and what you can do. The common cases:

- **DRM.** Videos protected by DRM, as paid streaming services use, can't be played or sent to a TV by Caster Show.
- **The site refuses.** Some sites give their video only to the browser that opened the page. Caster Show then sends it through the phone. If the TV still can't play it, play it on the phone.
- **The wrong video.** A page often holds several videos, among them ads. Tap the blue videos button in the bottom bar and choose another one.
- **No video found.** Start the video on the page first; some sites load it only then. If the list stays empty, request the desktop website in the page menu (the three dots).
- **The link has expired.** A video opened from History may no longer exist at its old address. Open its page again and start it from there.
- **The format.** Not every TV plays every kind of video: see the table below.

## What plays where {#formats}

The videos list and the player name the kind of video.

<div class="table" markdown="1">

| | HLS and MP4 | DASH and WebM |
|---|---|---|
| Caster Show on Apple TV | Yes | No |
| Caster Show on Google TV | Yes | Yes |
| Chromecast, and Google TV over Cast | Yes | Yes |
| AirPlay | Yes | No |
| Smart TV without an app, from Android | Depends on the TV | Depends on the TV |
| On the iPhone or iPad itself | Yes | No |
| On the Android phone itself | Yes | Yes |

</div>

## Through the phone {#relay}

Some videos need details that only the browser has, such as the site's cookies. For these, the phone fetches the video and passes it to the TV over your Wi-Fi. The player says so when it does.

- **iPhone and iPad:** keep Caster Show open and on the same Wi-Fi while the video plays.
- **Android:** it goes on in the background. Keep the phone on the same Wi-Fi.

If a TV with the Caster Show app was refused by the site, you can choose **Try through this iPhone** or **Try through this phone**.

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

Write to {% include email.html %}. It helps to name the site, your phone, the kind of TV and what the player said. The player and the page menu also have **Report a Problem**, which fills in a mail for you to read and send.

If we ask for a log: turn on **Settings → Help → Debug Mode**, repeat the problem, then share the file from the same screen. The log names sites, not full addresses, and nothing is sent unless you share it.
