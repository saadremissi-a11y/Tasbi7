# Xperia Tasbih — Native Android Kotlin Project

Lightweight Jetpack Compose digital Tasbih counter built specifically for the **Sony Xperia 10 III**, featuring screen-off/lockscreen hardware button counting.

## Hardware Button Support
1. **Xperia 4th Side Key (Assist / Side Shortcut)**:
   - Intercepted via `TasbihAccessibilityService` (`flagRequestFilterKeyEvents`) for `KEYCODE_ASSIST` (219), `KEYCODE_VOICE_ASSIST` (231), OEM `scanCode`, or via `AssistTriggerActivity` (`ACTION_ASSIST` / `ACTION_VOICE_COMMAND`).
2. **Volume Up / Volume Down**:
   - Works while the screen is off and locked via `MediaSessionCompat` + `VolumeProviderCompat` inside `TasbihForegroundService`, as well as via `AccessibilityService` and foreground `dispatchKeyEvent`.
3. **Detect / Capture Button Mode**:
   - Press any physical key once to record its exact `keyCode` and hardware `scanCode` into Jetpack DataStore.

## Screen-Off Setup on Sony Xperia 10 III
1. Open the app and tap **Setup** (or the gear icon).
2. Grant **Notifications** permission (shows live persistent count notification).
3. Grant **Unrestricted Battery** (`REQUEST_IGNORE_BATTERY_OPTIMIZATIONS`) to prevent Sony STAMINA / Doze from suspending key events.
4. Enable **Xperia Tasbih Hardware Button Listener** in **Settings > Accessibility**.
5. *(Optional)* If your Xperia firmware launches Google Assistant on the 4th side key, set **Xperia Tasbih** as your Default Digital Assistant app or disable Google Assistant on that key so `TasbihAccessibilityService` intercepts it silently.

## Build & Install
Open the `android-tasbih` folder in **Android Studio (Ladybug or newer)**, sync Gradle, and run on your Xperia 10 III over USB debugging (`./gradlew installDebug`).
