# Privacy Policy — Liquid Launcher TV

**Last updated:** 15 December 2026

The published version of this policy — the one referenced by the Google Play
listing — lives at
**[fireflies-studios.ca/liquid-launcher-tv/privacy.html](https://fireflies-studios.ca/liquid-launcher-tv/privacy.html)**.
This file mirrors it; if the two ever disagree, the published page is authoritative.

Liquid Launcher TV ("the app") is a home-screen launcher for Android TV and Google TV, published by Fireflies Studios.

**The app has no accounts, no analytics, no advertising, and no tracking of any kind. We operate no servers and we do not receive, store, or have access to any of your data.**

---

## What stays on your device

All of the following is stored locally on your TV and never transmitted anywhere:

- Your settings — theme, clock format, wallpaper choice, screensaver and weather preferences
- Your app arrangement, hidden apps, and per-app custom icons
- Your premium purchase status, held in the device's hardware-backed encrypted storage
- The list of apps installed on your TV, read from the system so the launcher can display them
- "Continue Watching" entries, read from the system TV provider that your streaming apps write to

None of this is uploaded, backed up to us, or shared with anyone. If Android's own backup is turned on for your Google account, Android may include these settings in your TV's backup, which Google keeps for you; we never see it. Whether you've unlocked Premium is never part of that backup.

---

## What leaves your device

Three things can cause the app to make a network request. None involves an account, and none reports anything about you to us — we run no servers.

### Weather

There's no GPS, no location permission, and no IP lookup — your location is never detected. If you want weather on the screensaver, in the top bar or as Live Weather, you manually type a city and pick it from a list. That single choice is the only location information the app ever has.

The city name you type is briefly sent to Open-Meteo to look up matching places. Once you pick one, it's saved on your TV, and while the screensaver, the top bar or Live Weather shows weather, those coordinates are sent to Open-Meteo about every 30 minutes to fetch current conditions — nothing else, and nowhere else.

If you don't set a weather location, no weather is ever fetched. To clear one: Preferences → Screensaver → **Weather Location** → *Turn off weather*.

### Ambient Mode photos

With **Ambient Mode** on, the screensaver shows photographs from Unsplash (`images.unsplash.com`); the next one is downloaded ahead of time while the home screen is up, so the screensaver opens on it. These are ordinary image downloads and carry no information about you beyond what any web request necessarily reveals. With Ambient Mode off, no photos are fetched.

### Continue Watching artwork

Each Continue Watching row comes with the address of its artwork, chosen by the streaming app that shared it. The app downloads that picture from the address given, usually the streaming service's own image server, as the service's own app would. Like any web request, that tells the server your IP address; nothing else is sent.

Third-party services used:

| Service | What it receives | When | Privacy policy |
|---|---|---|---|
| Open-Meteo | the city name you type, then the coordinates you chose | only if you set a weather location | https://open-meteo.com/en/terms |
| Unsplash | nothing beyond the image request itself | only with Ambient Mode on | https://unsplash.com/privacy |
| Your streaming apps' image servers | nothing beyond the image request itself | while Continue Watching shows their rows | the streaming service's own policy |

---

## Accessibility service

The app includes an optional accessibility service used for a single purpose: letting the **Home** button open Liquid Launcher on devices where the built-in launcher would otherwise take priority.

It is deliberately scoped as narrowly as the platform allows:

- **It cannot read screen content.** The service declares `canRetrieveWindowContent="false"`, so the system never provides it with the text or contents of any window.
- It receives only `typeWindowStateChanged` events, and only for your TV's built-in launcher and Liquid Launcher itself.
- It filters key events solely to detect the Home key press. Nothing else is read; the Back button override is handled inside the app and never involves this service.

It collects nothing, stores nothing, and transmits nothing. The service is off unless you enable it, and you can disable it at any time in your TV's Accessibility settings.

---

## Now Playing and notification access (coming in 1.7)

Now Playing shows what is playing on your TV (Spotify, YouTube Music, Plex or any app with playback controls) and lets you pause or skip it from the top bar. Android only lets an app see the TV's players while it has **notification access**, so Now Playing asks you to turn that on, after a screen explaining why.

- **It never reads your notifications.** The access is used only to ask Android which player is playing: its title, artist, artwork and position, and the name and icon of the app playing it.
- It sends that player only play, pause, next and previous, and only when you press them.
- What is playing is shown and then forgotten: it is never saved, logged or sent anywhere, and the artwork comes from the player itself, not from the internet.

Now Playing stays off unless you turn it on. You can turn off notification access at any time in your TV's Settings › Apps › Special app access › Notification access.

---

## Purchases

Premium is a one-time in-app purchase processed entirely by **Google Play Billing**. We never see or receive your payment details. Your purchase is validated on-device and recorded as a single flag in encrypted local storage.

Refunds are handled by Google Play: https://support.google.com/googleplay/answer/2479637

---

## Permissions

| What the app can do | Why, and when |
|---|---|
| Use the internet | Only to fetch weather, Ambient Mode photos, and Continue Watching artwork from the streaming services' own image servers. With weather and Ambient Mode off and Continue Watching off or empty, the app never connects to anything. |
| Read and update your TV's "watch next" list | To show Continue Watching, and to remove an entry when you ask it to. This list lives on your TV and is written by your streaming apps. |
| Read photos and videos on this device | Only while you're choosing a wallpaper, a video wallpaper, or your own picture for an app. Only the files you pick are read, and they stay on your TV. |
| See what is playing (notification access, coming in 1.7) | Only if you turn on Now Playing. Used to show and control the playing app; notifications are never read. |
| Start when your TV boots | Only if you turn on "Start on Boot" in Preferences → Controls. |

The app does **not** request `QUERY_ALL_PACKAGES`. To show your apps it uses a scoped `<queries>` declaration, so it can see only apps that publish a launcher or TV-input entry point — not your full installed-app list.

Pictures and videos you pick are read only to show them. A picture you pick for an app is copied into the app's own storage on the TV, so it keeps working if the original is deleted. None of them is ever uploaded or sent anywhere.

---

## Children

The app is a general-purpose utility and is not directed at children. It collects no personal information from anyone, regardless of age.

---

## Changes

If this policy changes, the updated version will be published here with a new "last updated" date.

---

## Contact

Questions about privacy: email **firefliesstudios.ca@gmail.com**, or [open an issue](../../issues) in this repository.
