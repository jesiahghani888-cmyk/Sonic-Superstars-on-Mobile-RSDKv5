# Sonic Superstars on Mobile (RSDKv5)

This project provides a complete framework for building a mobile app (APK) for **Sonic Superstars** using the **RSDKv5 (Retro Engine v5)** decompilation. It includes the engine, game logic, and a customized Android project with Discord integration and **RSDK © 2026** branding.

## **Project Structure**

*   `RSDKv5-Decompilation/`: The core engine source code.
*   `Sonic-Mania-Decompilation/`: The game logic source code (used as the base for the Superstars mod).
*   `android/`: The Android Studio project (located inside `RSDKv5-Decompilation/android`).
*   `mods/`: Place your Sonic Superstars mods here.

## **How to Build the APK**

To build the mobile app, you will need a computer with **Android Studio**, **Android SDK**, and **Android NDK** installed.

### **1. Prerequisites**
*   **Android Studio**: [Download here](https://developer.android.com/studio)
*   **Android NDK**: Install via Android Studio SDK Manager (Version 21 or higher recommended).
*   **CMake**: Install via Android Studio SDK Manager.

### **2. Setup the Project**
1.  Clone this repository to your local machine.
2.  Open **Android Studio**.
3.  Select **"Open an Existing Project"** and navigate to the `RSDKv5-Decompilation/android` folder.
4.  Wait for Android Studio to sync the Gradle files.

### **3. Configure the Game Logic**
The Android project is already configured to use the `Sonic-Mania-Decompilation` folder as the game logic via a symbolic link.
*   If you are on **Windows**, you may need to recreate the symlink if it doesn't work:
    ```cmd
    cd RSDKv5-Decompilation\android\app\jni
    mklink /d Game ..\..\..\..\Sonic-Mania-Decompilation
    ```

### **4. Build and Run**
1.  Connect your Android device or use an emulator.
2.  Click the **"Run"** button (green play icon) in Android Studio.
3.  The APK will be built and installed on your device.

## **How to Play Sonic Superstars**

Since this is a decompilation, you must provide your own game assets.

1.  **Get the Data.rsdk**: You need the `Data.rsdk` file from a legal copy of Sonic Mania.
2.  **Apply the Superstars Mod**:
    *   Download the **Sonic Superstars Mod** (e.g., from GameBanana).
    *   Place the mod folder into the `mods/` directory on your Android device (usually `Internal Storage/RSDKv5/mods/`).
3.  **Launch the App**:
    *   Open the **Sonic Superstars** app on your phone.
    *   Select the folder where your `Data.rsdk` and `mods/` are located.
    *   Enjoy the game!

## **Features**
*   **Discord Integration**: A "Join Discord" button is included in the launcher to connect with the community.
*   **RSDK © 2026 Branding**: Updated branding for the 2026 release.
*   **Playable Characters**: Sonic, Tails, Knuckles, and Amy (via mods).

## **Join the Community**
For support and updates, join the **Retro Engine Modding Discord**: [https://discord.gg/retroengine](https://discord.gg/retroengine)

---
**Disclaimer**: This project is for educational purposes only. We do not own the Retro Engine or Sonic the Hedgehog. Please support the official releases by SEGA and Evening Star.
