NIFTY 50 PRICE ALERT — VERCEL WEB APP
=====================================

He Vercel sathi ready kelele Web App aahe (root madhe index.html + api/nifty.js + api/ntfy.js).
Yat Python, Termux, kinva Android Studio chi garaj nahi!

VERCEL VAR DEPLOY KASE KARAYCHE (2 minute):
--------------------------------------------
1. Hi ZIP file extract kara. Tumhala 3 goshti disatil:
   - index.html
   - api/ folder (nifty.js ani ntfy.js)
   - README_VERCEL.txt
2. GitHub var ek NAVIN repository banva (Ex: nifty50-alert-web)
   ani "Add file" -> "Upload files" madhun index.html ani api/ folder root madhe upload karun Commit kara.
   (Jar juni repo vaprat asal, tar aadhi Android Gradle/Java files kadhun he 2 items root madhe taka.)
3. Vercel (vercel.com) var ja -> "Add New" -> "Project" -> navin GitHub repo Import kara.
   - Framework Preset: Other
   - Root Directory: ./
   - Deploy var click kara.
4. Deploy zalyavar tumhala https://....vercel.app link milel!

NOTE:
-----
- Yahoo Finance (^NSEI) data sadharan ~1-2 min delayed asto; kadhikadhi cloud server IP mhanun rate-limit yeu shakte.
- Hi website browser tab open astanach price check karun alarm/ntfy alert dete.
- Phone screen band astana background alerts sathi GitHub Actions varun Android .apk (v3-5min) build kara!
