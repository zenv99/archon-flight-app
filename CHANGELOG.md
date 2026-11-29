# Changelog

## 1.0.7

- Settings scrolls and stays responsive, Tools opens reliably, and the heading digits match the compass rose. Same signing key as 1.0.6, so it updates in place.

## 1.0.6

- This build is signed with a new app signing key. If you already have 1.0.5 or an earlier 1.0.6 test installed, uninstall it first, then install this APK. Android and Obtainium will not update over the old key.
- Uninstalling clears local app data such as saved instrument order and unlock state. After you install the new build, open the app and tap “Have a code?” to enter your unlock code again.

## 1.0.5

- The onboard ADS-B receiver is the primary traffic source whenever its reports are fresh. It uses GDL 90 on UDP port 4000 and needs no account.
- ADSB.lol is the online backup after receiver traffic goes stale. No key is required. The credit is the Open Database License notice in the README.
- FlyItalyADSB is an optional third source and stays off until you turn it on. Its CC BY-SA credit appears when it is enabled.
- A shared aircraft address keeps the receiver’s report when the receiver is fresh.
- The map names the active source and says the display is advisory only, not certified.

## 1.0.4

- The receiver can stay on its own Wi-Fi while internet traffic and weather use the phone’s satellite or cellular connection.
- The map shows LINK LOST after three seconds without a receiver heartbeat, and it does not freeze the last bank angle.
- Attitude older than two seconds is marked GPS ONLY while position is still arriving. Traffic older than eight seconds drops out.

## 1.0.3

- A phone and a tablet on the same network can share the heading bug, flight plan, checklist, and theme. No account is required.
- Weather and internet traffic wait longer and retry on a slow satellite link.
- Synthetic instrument approaches are drawn from public procedure data. They are advisory, not a certified approach.
- Airport observations and forecasts can be shown from the aviation weather cache.
- A closing traffic alert is spoken as “Traffic, traffic.”
- Checklists can be edited.

## 1.0.2

- An onboard receiver is preferred for traffic, position, and attitude while it is connected.
- GDL 90 traffic, ownship, and attitude are decoded on the device.

## 1.0.1

- Glass instrument faces are the default, including a heading situation indicator with a course pointer.
- Swipe an instrument to change its style. Long-press to rearrange the six-pack.
- Weather radar can be shown for the regions that publish an official mosaic.
- Spoken traffic callouts use the bundled Kristin voice.

## 1.0.0

- First public sideload build: backup six-pack, advisory map, and the in-app terms gate.
