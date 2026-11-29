JARVIS Android Starter Project (MVP 0.1)

Is ZIP mein Android Studio/Gradle project source hai; compiled APK nahi hai.
Build karne ke liye Android Studio + Android SDK + JDK 17 aur internet chahiye.
Project ko Android Studio mein open karein, Gradle sync hone dein, phir Build > Build APK(s).

MVP features:
- JARVIS neon-blue Arc Reactor / rotating radar UI
- JARVIS, FRIDAY, EDITH, ULTRON, VISION response-style modes
- Gemini API key paste/save/test screen
- Gemini 2.5 Flash generateContent compatibility endpoint
- Basic text chat, optional Web Speech API voice input and speech output

Important:
- Google Gemini docs ke mutabik June 2026 se Interactions API naya default interface hai; generateContent ab legacy maana jata hai, lekin abhi supported hai. Is MVP mein compatibility ke liye generateContent use kiya gaya hai; next build mein Interactions API migration karni chahiye.
- API key local WebView storage mein rakhi jaati hai; production app ke liye Android Keystore / backend proxy recommended hai. App ko public distribute karne se pehle key security harden karein.
- Voice recognition WebView/device support par depend karti hai. Is build mein native always-listening wake word nahi hai.
- Yeh starter source hai, compiled/tested APK nahi.

Cloud build helper:
- Is ZIP ko GitHub par ek naye repository mein upload karein.
- Actions tab mein "Build JARVIS APK" workflow run karein (ya main/master par push karein).
- Successful run ke Artifacts section se JARVIS-debug-APK download karein.
- ZIP mein APK abhi included nahi hai; APK GitHub Actions build ke baad milegi.
