KHUBEE TIMER - APK banane ke 2 tareeke

A) Bina Android Studio ke (GitHub se):
 1. github.com par ek naya repository banao aur is folder ki saari files upload karo (.github folder samet).
 2. Repository mein Actions tab > "Build APK" > Run workflow.
 3. 3-5 minute baad run ke andar "khubee-timer-apk" artifact download karo, zip kholo, app-debug.apk phone mein install karo.

B) Apne computer par:
 npm install
 npx cap add android
 (AndroidManifest.xml mein POST_NOTIFICATIONS, SCHEDULE_EXACT_ALARM, VIBRATE, WAKE_LOCK permission jodo)
 npx cap sync android
 npx cap open android   -> Android Studio mein Build > Build APK

Phone par "unknown apps se install" allow karna padega.
