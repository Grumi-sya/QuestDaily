QUESTDAILY GOD TIER — PROIECT ANDROID WEBVIEW

Proiectul conține pagina HTML furnizată, plasată în:
app/src/main/assets/index.html

CUM GENEREZI APK-UL
1. Dezarhivează QuestDailyAndroid.zip.
2. Deschide Android Studio.
3. Alege File > Open și selectează folderul QuestDailyAndroid (cel care conține settings.gradle).
4. Așteaptă sincronizarea Gradle și instalarea componentelor SDK solicitate.
5. Alege Build > Build Bundle(s) / APK(s) > Build APK(s).
6. APK-ul debug se găsește de regulă în app/build/outputs/apk/debug/app-debug.apk.

NOTE IMPORTANTE
- Aplicația încarcă HTML-ul local din assets.
- Pagina folosește Tailwind, Google Fonts, Font Awesome și Tone.js de pe CDN-uri externe.
  Pentru aspectul complet și sunete este necesară conexiune la internet.
- Progresul este păstrat în localStorage-ul WebView.
- API-ul de notificări din browser nu este disponibil în mod fiabil în Android WebView;
  butonul de notificări poate indica faptul că funcția nu este suportată. Pentru notificări
  Android native ar fi necesară o integrare separată.
- Filtrele ABI au fost adăugate conform cerinței; pagina nu include biblioteci NDK native.
