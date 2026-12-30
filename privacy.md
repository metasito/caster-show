---
layout: page
lang: en
ref: privacy
permalink: /privacy/
title: "Privacy policy"
description: "What Caster Show stores on your device, what leaves it and who receives it. No account, no analytics of ours, no tracking."
lead: "For the Caster Show apps on iPhone, iPad, Apple TV, Android and Google TV, and for this website."
---

<div class="glance" markdown="1">

## At a glance

- No account, no ads of ours, no analytics of ours, no tracking. We run no server, and we can't see what you browse or watch.
- Your history, bookmarks, tabs, cookies and linked TVs are stored on your device only.
- The app connects to the websites you open, to your TV on your own network, and to the hosts of the ad-blocking lists.
- The app contains Google's Cast software, for Chromecast. We turned its analytics logging off. According to Google, it still sends Google diagnostic data, approximate location and, when Google's device list is used, usage data.
- The camera is used only to scan the code on your TV. Nothing it sees is stored or sent.
- If you write to us, we use your e-mail only to answer you.
- On Android and Google TV a few things differ, above all what Google's software sends: see [section 11](#android).

</div>

Date: {{ site.privacy_date[page.lang] }}

## 1. Who is responsible {#controller}

<address>
{{ site.developer_name }}<br>
{{ site.postal_address }}<br>
E-mail: {% include email.html %}
</address>

The developer is an individual based in Switzerland and is the controller under the Swiss Federal Act on Data Protection (FADP) and, where it applies, the EU General Data Protection Regulation (GDPR). Write to the address above about anything in this policy.

## 2. What stays on your device {#on-device}

Caster Show is a browser. Like any browser it keeps things so that it is useful, and it keeps them on your iPhone or iPad. None of this is sent to us: we have no server to receive it.

- **Pages you visited:** address, title and time, at most 5,000 visits. Private tabs are never recorded.
- **Videos you played:** the video's address, its page, title, where you stopped and where it played, at most 200. You can turn this off in Settings → Privacy → **Save Video History**. Private tabs are never recorded.
- **Bookmarks and favorites:** at most 1,000.
- **Open tabs:** address and title of up to 30 tabs, so they are back after a restart. Private tabs are not kept.
- **Cookies and website data:** what the websites you visit store, as in any browser. For private tabs they are kept in memory only and are gone when the tab closes.
- **Settings and choices per site:** your search engine, subtitles, skip times; the sites where you turned blocking off, asked for the desktop site or hid an element.
- **Linked Apple TVs:** the TV's name, a random identifier and a secret key. The key is stored in the device's Keychain and is not synced to iCloud. The app also keeps a random identifier of its own, by which a linked TV recognises your device, and the TV you used last.
- **Ad-blocking lists:** the downloaded lists and when they were updated.
- **Activity log:** a list of what the app did on the pages you opened, at most 300 lines, in memory only. It is gone when the app quits.
- **Debug log:** off by default. If you turn on Debug Mode, the app writes a log file (at most 2 MiB) that names sites but not full addresses, cookies or keys. It stays on the device unless you share it yourself, and is deleted 7 days after it was last written to once Debug Mode is off.

**On the Apple TV**, the Caster Show app stores the names of the linked iPhones and iPads with their secret keys (in the Keychain), a random identifier of its own, and a count of failed linking attempts. It keeps no history. The details of a video it plays (see section 3) are held in memory and dropped when the video stops.

History, video history, the debug log and the TV keys are kept out of device backups. The app's other data can be part of your iCloud or computer backup, if you use one; that is between you and Apple.

## 3. What leaves your device, and to whom {#recipients}

### Websites and the search engine

When you open a page, your device connects to that website and to the services it embeds, as in any browser. They receive your IP address, details of your device and browser, and their own cookies. What you type in the address field as a search goes to the search engine you chose in Settings (Google by default; Bing, DuckDuckGo, Ecosia or Yahoo). The app blocks many ads and trackers on those pages, not all of them. Each website and search engine is responsible for what it does with this data; their privacy policies apply.

To check whether a video can play, and to show small pictures in your video history, the app also requests the video and the page's picture from the site that hosts them.

### Your TV, on your own network

- **Apple TV with the Caster Show app.** When it connects, your iPhone tells the TV its name and the app's random identifier and version; this first exchange is not encrypted. For a video you play, it sends the video's address, title, site, a picture address, your subtitle and audio preferences and the position. When a site gives the video only to the page that showed it, the page's address and the site's cookies for that video are sent too. The video's details and the cookies travel encrypted and only to a TV you linked. Everything stays within your network. The TV then fetches the video from the website itself.
- **AirPlay.** The app hands the video to iOS, which sends it to the AirPlay device you choose. Apple's software does this.
- **Chromecast and Google TV.** The app sends the device you choose the video's address, title and site. The Chromecast runs Google's player and fetches the video itself. See also Google below.
- **Through the iPhone (the relay).** For some videos the iPhone fetches the video and passes it to the TV. This connection is inside your Wi-Fi and is not encrypted: someone else on the same network could see which video is passed on.

Finding TVs uses the local network permission. The names of nearby devices are used to show the list and are not sent anywhere.

### Google (the Cast software) {#google}

To find and control Chromecast devices, the iPhone and iPad app contains Google's Cast SDK. It is loaded when the app starts. We turned off its analytics logging, the part that according to Google sends a device identifier with each log upload. According to Google, the software still automatically collects **diagnostic and performance data, approximate location, and usage data when Google's Cast device list or controls are used**, and Google uses it to monitor and improve the reliability and performance of its Cast software. This data goes straight from your device to Google. We do not receive it and cannot see it. The Apple TV app does not contain this software.

Recipient: Google LLC, 1600 Amphitheatre Parkway, Mountain View, CA 94043, USA (for users in the European Economic Area and Switzerland, Google names Google Ireland Limited, Gordon House, Barrow Street, Dublin 4, Ireland, as responsible for its services). Google's privacy policy: [policies.google.com/privacy](https://policies.google.com/privacy).

### The ad-blocking lists {#lists}

The ad blocker works with the public filter lists EasyList and EasyList Italy. The app downloads them when it first starts and again when they are more than four days old, or when you tap Update. As with any download, the host receives your IP address and basic details of the request. Nothing about what you browse is sent.

- `easylist.to`, published by the EasyList authors and delivered through Cloudflare, Inc. and GitHub, Inc. (USA).
- `easylist-downloads.adblockplus.org`, operated by eyeo GmbH, Kunibertsgasse 10, 50668 Cologne, Germany ([privacy policy](https://adblockplus.org/privacy)).

### Apple

You get the apps from Apple's App Store, under Apple's privacy policy. If you agreed on your device to share analytics with app developers, Apple gives us crash reports and usage statistics in a form that does not identify you. We use no other crash or analytics service.

### When you write to us

If you e-mail us, we receive your address and whatever you write or attach, such as a debug log you chose to share. We use it only to answer you and to fix the problem. Our e-mail provider processes these messages for us.

### This website

This website is hosted by GitHub Pages (GitHub, Inc., USA). GitHub logs the IP address of visitors for security purposes. The site sets no cookies, loads nothing from other servers and has no analytics.

## 4. Why, and on what legal basis {#basis}

- **To do what you ask of the app:** opening pages, finding and playing videos, sending them to your TV, blocking ads. Under the GDPR this is the performance of the contract of use with you (art. 6(1)(b)).
- **To keep the app working and secure:** downloading the filter lists, Google's diagnostics for its Cast software, GitHub's security logs for this website. Under the GDPR this is our legitimate interest in a product that works and is safe (art. 6(1)(f)).
- **To answer you:** your e-mails, on the basis of your request (art. 6(1)(b)) and our legitimate interest in giving support (art. 6(1)(f)).

Storing data on your device, and reading it there, happens only as far as it is needed for the functions you use. Under Swiss law we process personal data in line with the principles of the FADP: only for the purposes named here and no more than they need.

We do not sell data, show no advertising, build no profiles and make no automated decisions about you.

## 5. Other countries {#transfers}

We ourselves send your data nowhere. The recipients named in section 3 are in these countries:

- **USA:** Google LLC, GitHub, Inc. and Cloudflare, Inc. Google and GitHub state that they are certified under the Swiss-U.S. and EU-U.S. Data Privacy Frameworks, which Switzerland and the EU recognise as adequate protection for certified companies. Where that does not apply, the data is sent because it is needed for a function you asked for (FADP art. 17 para. 1 let. b; GDPR art. 49(1)(b)).
- **Germany** (eyeo GmbH) and **Ireland** (Google Ireland Limited), which have adequate data protection under Swiss law and apply the GDPR.
- **Websites you open** can be anywhere in the world. You choose them.

## 6. How long data is kept {#retention}

- **On your device:** until you delete it, up to the limits in section 2. **History → Clear** deletes pages and videos; single entries can be deleted too. Closing a private tab deletes its data. Deleting the app deletes everything it stored, including cookies. On the Apple TV, deleting the app removes the links.
- **Your e-mails to us:** until your request is settled, and at most 12 months after our last reply.
- **Google, the list hosts, GitHub and the websites you visit** keep their data for as long as their own policies say. eyeo states 30 days for download logs.

## 7. Your rights {#rights}

You can ask us whether we process data about you, and for a copy of it; to have it corrected or deleted; to restrict or object to its processing; and to receive data you gave us in a common format. Under the GDPR you can also withdraw consent where processing rests on it. Write to the address in section 1. We answer free of charge, as a rule within 30 days.

Please note what we can and can't do: the only personal data we hold ourselves is your e-mail correspondence. Your browsing data is on your device, where you control it (section 6). For data held by Google, the list hosts or a website, turn to them.

## 8. Supervisory authorities {#authorities}

- **Switzerland:** Federal Data Protection and Information Commissioner (FDPIC), Feldeggweg 1, 3003 Bern, [edoeb.admin.ch](https://www.edoeb.admin.ch/en). You can report a suspected violation there.
- **EU and EEA:** you have the right to lodge a complaint with the data protection authority of the country where you live or work. The authorities are listed at [edpb.europa.eu](https://www.edpb.europa.eu/about-edpb/about-edpb/members_en).

## 9. Children {#children}

Caster Show is a general web browser and is not aimed at children. It gives open access to the web, which is why it carries a high age rating on the App Store. We do not knowingly collect data about children.

## 10. Security {#security}

The link between the iPhone and the Apple TV is set up with a one-time code or QR code and is encrypted from then on. Keys are stored in the Keychain. Files with history are protected by the device's encryption. Logs never contain cookies, keys or full addresses.

## 11. Android and Google TV {#android}

Everything above also applies to the apps for Android phones, Android tablets and Google TV. Where it speaks of the iPhone, read your phone or tablet; where it speaks of the Apple TV app, read the Google TV app. This is what differs:

- **Google's Cast software.** The Android phone and tablet app contains Google's Cast SDK for Android. According to Google, it collects data about interactions with Cast devices, about the device and about the app, to monitor the use and performance of the SDK and to find defects. Google states that this data is anonymous, encrypted on its way and kept only for a short time, and that neither the developer nor the user can turn the collection off or have the data deleted. The setting that turns analytics logging off, mentioned in section 3, exists only on iPhone and iPad. The software starts only on devices with Google Play services. The Google TV app does not contain it.
- **Scanning the code.** The app has no access to the camera. When you choose to scan the code on your TV, Google's code scanner, a part of Google Play services, opens and gives the app only the text of the code. According to Google, the scanner processes the picture on the device and sends Google technical data for diagnostics and usage statistics, which can include an identifier for this installation of the app.
- **Pages.** Web pages are shown by Android System WebView. To warn of dangerous websites it can use Google Safe Browsing, which checks addresses against lists of known threats. We asked WebView not to send its own usage statistics to Google.
- **Smart TVs without our app (DLNA).** While the list of TVs is open, the app asks on your Wi-Fi which TVs are there. The TV you choose gets the video's title and an address on your phone, and your phone passes the video on. This connection stays inside your network and is not encrypted.
- **Linked TVs.** When it connects, the app tells the TV the name of your phone as set in Android, a random identifier and the app's version; this first exchange is not encrypted. Everything about the video then travels encrypted, as described in section 3.
- **The time.** For some live streams, the player asks Google's time server (`time.android.com`) for the exact time. The server receives your IP address.
- **Where data is kept.** The keys of linked TVs and phones are encrypted with a key from the Android Keystore. The app's data is not part of Android's backup and is not copied to a new device. Uninstalling the app deletes it.
- **Google Play.** You get the apps from Google Play, under Google's privacy policy. If you agreed on your device to share usage and diagnostic data, Google gives us crash reports and statistics in a form that does not identify you. We use no other crash or analytics service.

## 12. Changes {#changes}

When the app or the law changes, we update this policy and the date at the top. The current version is always on this page.
