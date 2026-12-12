VILTRUMITE SENSI - ANDROID APP SOURCE

Ei ZIP-ti Android Studio project source. Eta ekhono compiled APK noy.

App name: VILTRUMITE SENSI
App icon: Website ZIP-er existing icon-512.png
Website: https://viltrumite-sensi1600.netlify.app/
Orientation: Portrait
Internet: Required

APK build korar jonno:
1. Android Studio install kora computer-e ZIP extract korun.
2. Android Studio > Open > VILTRUMITE_SENSI_ANDROID folder select korun.
3. Gradle sync shesh hote din.
4. Build > Build Bundle(s) / APK(s) > Build APK(s) click korun.
5. APK path: app/build/outputs/apk/debug/app-debug.apk

Play Store-e publish korar somoy debug APK noy; signed Android App Bundle (AAB) banate hobe.

Security notes:
- App sudhu HTTPS website load kore.
- Supabase secret/service-role key kono APK ba website-e rakhben na.
- Live wallet/deposit/payment feature real customer-der dewar age guardian/adult-er sathe test ebong payment provider-er niyom verify korun.

Note: Ei project source compile/test kora hoyni ekhane, karon ei environment-e Android SDK/Gradle build setup nei. Android Studio diye build korar por real device-e login, wallet, deposit, paid unlock, back button ebong network behavior test korun.

Mobile-only cloud build (GitHub Actions) option:
1. GitHub-e new repository create kore ei project-er sob file upload korun.
2. Repository-r Actions tab-e giye "Build VILTRUMITE SENSI APK" workflow open korun.
3. Run workflow press korun (push korleo auto build hobe).
4. Build complete hole Actions run-er niche Artifacts theke viltrumite-sensi-debug-apk download korun.
