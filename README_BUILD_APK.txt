==========================================================
TYPING MASTER PRO - ANDROID APK BUILD GUIDE
==========================================================

Included Features in this Android App:
- 3 Typing Modes: Hindi Remington GAIL (Mangal Unicode), Hindi Inscript (Unicode), English (QWERTY)
- 24 Built-in Lessons (Home/Top/Bottom Rows, Words, and Full Exam Paragraphs) + Custom Paragraph mode
- Exam Timers: 1m, 2m, 5m, 10m, 15m, or Unlimited
- Real-Time Highlighting:
  * Active typing word highlighted in GREEN
  * Wrong words highlighted in RED font
- Live WPM (Gross & Net), Accuracy %, Mistake Review Modal
- 100% Offline (No Internet Permission Required)
- Supports Physical USB/Bluetooth OTG Keyboards & Native Mobile Keyboard

----------------------------------------------------------
METHOD 1: BUILD APK FREE IN CLOUD (NO PC REQUIRED - 2 MINS)
----------------------------------------------------------
1. Create a free account on https://github.com (works on phone browser).
2. Create a new repository (e.g., typing-master-pro).
3. Extract this ZIP file and upload all files & folders (including the
   hidden .github folder) to your GitHub repository.
4. Go to the "Actions" tab in your repository -> click "Build Typing Master Pro APK"
   -> click "Run workflow" (or it runs automatically on push).
5. Wait ~1-2 minutes for the green checkmark, then open the completed run
   and download "TypingMasterPro-APK" under Artifacts.
6. Unzip it and install `app-debug.apk` on your Android phone!

----------------------------------------------------------
METHOD 2: BUILD APK IN ANDROID STUDIO (ON PC / LAPTOP)
----------------------------------------------------------
1. Extract this ZIP into a folder.
2. Open Android Studio -> File -> Open -> select the extracted folder.
3. Wait for Gradle Sync to finish.
4. Go to top menu: Build -> Build Bundle(s) / APK(s) -> Build APK(s).
5. Your installable APK will be generated at:
   app/build/outputs/apk/debug/app-debug.apk
