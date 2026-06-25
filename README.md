# PosePilot

PosePilot is an Android app built with Kotlin and Jetpack Compose.

This repository currently contains **Phase 1 only**:
- a dark home screen
- a title, subtitle, short description, and button
- a placeholder Toast for the future camera flow

It does **not** include CameraX, MediaPipe, OpenAI, pose detection, ghost overlays, or any live camera features yet.

## Open In Android Studio

1. Open Android Studio.
2. Click **Open**.
3. Select this folder:
   `C:\Users\minod\OneDrive\Desktop\camera`
4. Let Android Studio sync the Gradle project.

## Run On A Phone

1. Enable **Developer options** and **USB debugging** on your Android phone.
2. Connect the phone by USB.
3. Approve the USB debugging prompt on the phone if it appears.
4. In Android Studio, choose your device from the device selector.
5. Click **Run** to install and launch PosePilot.

## Build Command

From the project folder, run:

```powershell
.\gradlew.bat assembleDebug
```

## If Android Studio Asks To Upgrade Gradle

For this Phase 1 starter project, choose to keep the project versions as they are first.

- Prefer **Don't Upgrade** or **Use Existing Gradle Wrapper**
- Sync and build once before changing any versions
- Only upgrade later if you want to intentionally migrate the project
