# ygoprodeck-app releases

Android app for [ygoprodeck.com](https://ygoprodeck.com): the site in a WebView, plus offline card search, ad blocking and native downloads. Unofficial, not affiliated with YGOPRODeck. The source is private, and this repo only holds builds.

## install

Grab the APK from the [latest release](https://github.com/658060/ygoprodeck-app-releases/releases/latest) and open it on the phone (allow installs from that app when asked), or `adb install -r ygoprodeck-*.apk`. Android 10+.

[Obtainium](https://github.com/ImranR98/Obtainium) can track this repo for updates.

## features

- status/nav bars follow the site theme, pull-to-refresh from the top of the page
- discord login stays in-app, other outside links open externally. ygoprodeck links from other apps open here once enabled under "Open by default" in the app's Android settings
- .ydk, PDF and CSV exports save to Downloads
- long-press links and images for save/share/copy/open in browser. card images save to Pictures
- ads and analytics blocked
- offline: the full card list syncs on launch and is searchable from the "Can't reach" screen. card art seen online is cached and shows offline
