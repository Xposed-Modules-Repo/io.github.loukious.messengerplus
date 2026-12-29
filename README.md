# Messenger Plus

An Xposed module for Messenger that removes ads and tracking, and adds privacy options, downloads and original-quality media.

## Requirements

- Android **8.1 or newer**, on a **64-bit ARM** phone. Saving files needs Android 10 or newer.
- A framework with the modern libxposed API **101 or newer**, such as LSPosed or Vector.
- **Messenger** (`com.facebook.orca`). Messenger Lite is not supported.

Tested with Messenger **591.1.0.72.94**. Other versions may work, but a Messenger update can break single features.

LSPatch and NPatch are supported in the code, but have **not been tested on a phone yet**. Reports are welcome.

## Install

1. Install the APK from [Releases](https://github.com/Xposed-Modules-Repo/io.github.loukious.messengerplus/releases).
2. Enable the module and select **Messenger** as its scope.
3. Force stop Messenger and open it again.
4. Open the settings from the launcher icon, your Xposed manager, or by **holding the "messenger" title** above your chats.

Changes take effect when Messenger restarts; it offers to do that when needed.

## Features

**On by default**

- **Ads:** block game ads, friend suggestions in the chat list and Marketplace promotions. Reward videos in games count as
  watched.
- **Tracking:** block usage logs, crash reports, performance traces, ad attribution, on-device statistics and Google logs, and
  hide the advertising ID.
- **Links:** remove Facebook's redirect and tracking ids from links you open, copy, share or paste, and open Facebook posts instead
  of the feed.
- **Downloads:** save voice messages and stories to `Download/MessengerPlus`.
- **Media info:** resolution, size, format, codecs and camera details of photos, videos and voice messages.
- **Hide the Meta AI button.**

**Off by default**

- **Privacy:** hide your online status, typing, seen, story views and Instants views.
- **Reopen view-once photos** and videos as often as you like, while Facebook still has them.
- **Keep unsent messages** (experimental): messages others unsend stay, marked in red with the time.
- **Original photos and videos:** send them without Messenger's compression, without the location. Photos up to 25 MB, videos
  up to 100 MB.
- **Raw voice messages:** record without noise suppression, in higher quality.
- **Interface:** hide the status row, Instants and single tabs, and use classic chat heads instead of bubbles, with
  an optional cooldown after you close one.
- **Open links in your browser** instead of Messenger's.
- **Internal menu:** open Messenger's hidden staff settings.

## Good to know

- **Full media quality is only possible in encrypted chats.** In other chats Facebook compresses photos and videos again on its
  server.
- Messages that were unsent before your phone received them can't be kept.
- With "Hide seen", chats can stay unread on your other devices too.
- No ads were found in the chat list or in stories of this Messenger version, so there is no switch for those.

## LSPatch and NPatch

- Leave the **signature bypass** on. Without it Messenger shows empty screens.
- Android refuses a patched Messenger while the original Facebook or Instagram is installed. **Install beside Facebook** in the
  settings app prepares an original Messenger APK that doesn't have this problem; patch that copy.
- Switching to a patched Messenger means uninstalling the original one. Back up your encrypted chats first.

## Source and problems

The code is at [Loukious/MessengerPlus](https://github.com/Loukious/MessengerPlus), under GPL-3.0. Please report problems in its
[issues](https://github.com/Loukious/MessengerPlus/issues), with your Messenger version and framework.
