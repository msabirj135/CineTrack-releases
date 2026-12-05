# CineTrack releases

Installable builds of CineTrack (APK files only; the source code is private).

The app reads `latest.json` to find out whether a newer version exists, then downloads the APK named there.
Each APK is signed with the CineTrack release key; the app refuses any update signed with a different key.
