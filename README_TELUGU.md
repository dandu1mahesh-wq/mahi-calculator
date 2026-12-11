# Mahi Calculator – APK Build

ఇది Android కోసం offline calculator app source project. ఈ project లో basic operations (+, −, ×, ÷), percentage, decimal, AC, DEL ఉన్నాయి.

## APK ఎలా పొందాలి (మొబైల్ నుంచే)
1. `MahiCalculator.zip` ను extract చేయండి.
2. GitHub లో login అయి కొత్త repository create చేయండి (ఉదా: `mahi-calculator`).
3. Extract చేసిన project లోని files/folders అన్నింటినీ repository కి upload చేసి `Commit changes` చేయండి.
4. Repository లో **Actions** tab తెరవండి.
5. `Build Mahi Calculator APK` workflow ఎంచుకుని **Run workflow** నొక్కండి. `main` branch select చేసి run చేయండి.
6. Build పూర్తయ్యాక ఆ run తెరిచి కింద ఉన్న **Artifacts** లో `Mahi-Calculator-APK` నొక్కి ZIP download చేయండి.
7. ZIP extract చేసి `app-debug.apk` ఫైల్ Android లో install చేయండి. అవసరమైతే Settings లో ఆ ఫైల్ మేనేజర్‌కు “Install unknown apps” అనుమతి ఇవ్వండి.

గమనిక: ఈ environment లో Android SDK/Gradle build toolchain లేదు. అందువల్ల ఇక్కడ APK binary ని compile చేయలేదు. GitHub Actions workflow APK ని build చేసి downloadable artifact గా ఇస్తుంది.
