NIFTY 50 PRICE ALERT — ANDROID APK PROJECT
==========================================

Ya ZIP madhe sampurna native Android app cha source code ani automatic GitHub Actions APK builder aahe.
Yat Termux, Python, Render server, kinva PC 24x7 chalu thevnyachi garaj nahi!
App direct Yahoo Finance (^NSEI) varun phone varach Nifty 50 chi price check karte.

--------------------------------------------------
APK KASA BANVAYCHA (GitHub — Android Studio shivay, ~3 minute):
--------------------------------------------------
1. github.com var free account ne login kara ani "New repository" banva (Ex: nifty50-alert-apk).
2. Ya ZIP file la extract kara.
3. Repo madhe "Add file" -> "Upload files" madhun sagle files/folders upload kara:
   - settings.gradle, build.gradle, gradle.properties
   - app/ folder
   (Tip: GitHub browser uploader ".github" naavacha hidden folder skip karto!)
4. Mhanun repo madhe "Add file" -> "Create new file" click kara:
   - File path madhe exact he type kara: .github/workflows/build-apk.yml
   - Ya ZIP madhlya "build-apk.yml" file madhla poorna code copy karun paste kara ani "Commit changes" kara.
5. Varchya "Actions" tab madhe ja -> "Build Nifty 50 Alert APK" nivda -> "Run workflow" click kara.
6. ~2 minute thambla ki green tick yeil -> tyavar click kara -> khali "Artifacts" madhun
   "Nifty50-Price-Alert-APK" download kara.
7. Downloaded ZIP extract kelyavar tumhala "app-debug.apk" milel.
   Ti phone var pathvun tap kara ani Install kara!

--------------------------------------------------
PARYAY 2 (Windows PC — Android Studio aslyas):
--------------------------------------------------
1. ZIP extract kara ani Android Studio madhe "Open" karun ha folder nivda.
2. Gradle sync purna zalyavar: Build -> Build Bundle(s) / APK(s) -> Build APK(s).
3. Ready APK: app/build/outputs/apk/debug/app-debug.apk

--------------------------------------------------
INSTALL KELYAVAR MAHATVACHI SETTING (Vivo / Xiaomi / Oppo / Realme):
--------------------------------------------------
- Notification permission "Allow" kara.
- App madhla "Battery Settings" button dabun "Unrestricted" / "Allow background usage" nivda,
  mhanje screen band astanahi monitor chalu rahil.
- Market band astana (Sat-Sun / 3:30 PM nantar) "Test Alarm" button dabun sound test kara!

--------------------------------------------------
NOTE:
--------------------------------------------------
- Data source: Yahoo Finance (^NSEI) — free aahe, pan ~1 te 2 minute delayed asu shakte.
- Default poll interval: 60 seconds (Yahoo block karu naye mhanun).
- Market Hours Only ON aslyas: Mon-Fri, 9:15 AM - 3:30 PM IST madhe nivadlelya interval ne (30 / 60 / 120 sec) check hote,
  ani itar veli battery vachvnyasathi dar 5 minitani check hote.
- Optional: Settings madhe tumcha ntfy.sh topic taklyas backup push pan yeil.
