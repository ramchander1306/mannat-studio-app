# मन्नत • Mannat Studio — Android App Project

इस फ़ोल्डर में आपका पूरा अपडेटेड ऐप (`www/index.html`), Google Sheet सिंक कोड (`google-apps-script/Code.gs`) और Android `.apk` बनाने का तैयार सेटअप रखा गया है।

---

## 1️⃣ Google Sheet से Live Connect कैसे करें (APK और Browser दोनों के लिए)
1. अपनी Google Sheet खोलें → ऊपर मेनू में **Extensions → Apps Script** पर क्लिक करें।
2. वहाँ मौजूद कोड को हटाकर `google-apps-script/Code.gs` फ़ाइल का पूरा कोड पेस्ट करें और **Save (Ctrl+S)** करें।
3. ऊपर दाईं ओर **Deploy → New deployment** पर क्लिक करें।
4. Type में **Web app** चुनें:
   - **Execute as**: `Me`
   - **Who has access**: `Anyone`
5. **Deploy** करें, Google की परमिशन Allow करें, और जो **Web App URL (`/exec`)** मिले उसे कॉपी कर लें।
6. अब ऐप खोलें → **Setting → 📊 Google Sheet Live Sync** में वह URL पेस्ट करें और **✓ Save & Connect** दबाएं।
7. पहली बार अपना मौजूदा डेटा Sheet में भेजने के लिए **⬆️ Push All to Sheet** दबाएं। (Google Sheet में `Mannat_App_Data` नाम का नया टैब अपने-आप बन जाएगा और हर बुकिंग/पेमेंट ऑटो-सिंक होगी!)

---

## 2️⃣ सीधे कंप्यूटर / मोबाइल ब्राउज़र में चलाने के लिए
- `www/index.html` फ़ाइल पर डबल-क्लिक करें — ऐप तुरंत खुल जाएगा।

---

## 3️⃣ बिना Android Studio के फ्री `.apk` कैसे बनाएं (GitHub से - सबसे आसान)
1. [github.com](https://github.com) पर एक नया (New) Repository बनाएं।
2. इस पूरे फ़ोल्डर (`www`, `.github`, `google-apps-script`, `package.json`, `capacitor.config.json`) की सारी फ़ाइलें उसमें अपलोड करें।
   *(ध्यान दें: `.github` फ़ोल्डर भी अपलोड होना ज़रूरी है)*
3. GitHub में ऊपर **Actions** टैब पर क्लिक करें।
4. **Build Mannat Studio Android APK** वर्कफ़्लो अपने-आप चलेगा (या **Run workflow** दबाएं)।
5. 2–3 मिनट बाद नीचे **Artifacts → Mannat-Studio-APK** पर क्लिक करके अपनी `.apk` फ़ाइल डाउनलोड कर लें और फोन में इंस्टॉल करें!

---

## 4️⃣ अपने PC पर Android Studio से `.apk` बनाने के लिए (अगर Node.js और Android Studio इंस्टॉल है)
PowerShell में इस फ़ोल्डर के अंदर यह कमांड चलाएं:

```powershell
npm install
npx cap add android
npx cap sync android
cd android
.\gradlew assembleDebug
```

तैयार APK यहाँ मिलेगा:
`android\app\build\outputs\apk\debug\app-debug.apk`
