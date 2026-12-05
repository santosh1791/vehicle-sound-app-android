# AcousticMotors (Android) — Application Specification

## 1. Purpose & Overview
**AcousticMotors (Android)** is a native Android wrapper and offline runtime for the AcousticMotors interactive vehicle sound and dynamics simulator. It packages the full Web Audio API hybrid synthesis engine, real-time oscilloscope/spectrum visualizer, and 17-vehicle catalog directly inside Android assets so users can explore realistic engine acoustics, road-load physics, and tactile throttle/gear controls on mobile devices without requiring an external web server.

---

## 2. Target Platform & Technical Stack
- **Application ID:** `com.antigravity.acousticmotors`
- **Namespace:** `com.example.acousticmotors`
- **Minimum SDK:** API 24 (Android 7.0)
- **Target SDK:** API 34
- **Compile SDK:** API 36
- **Language & Build:** Kotlin (JVM toolchain 17), Gradle Kotlin DSL
- **Runtime Container:** Android `WebView` (`MainActivity.kt`) with `WebChromeClient`, `file:///android_asset/index.html`, hardware acceleration, portrait orientation lock, and JS bridge for Android back-button navigation (`window.handleAppBack()`).

---

## 3. Permissions & Manifest Configuration
- `android.permission.INTERNET` — Supports optional external font/CDN loading if online.
- `android.permission.MODIFY_AUDIO_SETTINGS` — Low-latency audio routing/configuration.
- `android.permission.VIBRATE` — Tactile feedback support.
- `MainActivity` flags:
  - `android:screenOrientation="portrait"`
  - `android:hardwareAccelerated="true"`
  - `mediaPlaybackRequiresUserGesture = false` in `WebSettings`

---

## 4. Functional Specification

### 4.1 Android Host Behavior (`MainActivity.kt`)
- Initializes a full-screen `WebView` with JavaScript, DOM storage, local file access, and viewport scaling enabled.
- Intercepts hardware/gesture back presses (`onBackPressed`) and delegates to `window.handleAppBack()` in JavaScript so users step backward through the 4-screen hierarchy (`Simulator → Models → Companies → Categories`) before exiting the app.
- Properly destroys the `WebView` on `onDestroy()`.

### 4.2 Embedded Simulator Cockpit (`app/src/main/assets/`)
The embedded web application mirrors the `vehicle-sound-simulator` engine and bundles local `.wav` and `.ogg` granular audio samples under `assets/audio/`:
1. **4-Step Navigation Flow (`app.js`, `index.html`):**
   - **Categories:** 2-Wheelers vs. 4-Wheelers.
   - **Manufacturers:** 5 brands per category.
   - **Vehicle Models:** 17 calibrated models (9 two-wheelers, 8 four-wheelers).
   - **Simulator Deck:** Real-time HUD, ignition toggle, Drive / Free Rev (Neutral) modes, Raw Engine vs. Real-World Air acoustic atmosphere toggle, and tactile circular D-pad controller (drag up for throttle, down for brake, left/right for manual downshift/upshift, center hub for speed/RPM hold).
2. **Hybrid Audio & Physics Engine (`soundEngine.js`, `vehicles.js`):**
   - Combines granular sample playback (`assets/audio/*`) with Web Audio API procedural synthesis (harmonics, BMEP bass resonance, Helmholtz airbox roar, supercharger/turbo whistle, road rumble, and overrun backfires).
   - Computes real-time RPM, gear shifts, vehicle speed (km/h), aerodynamic drag (`Cd`, frontal area), and road load using curb weight + 75 kg single-rider/driver payload.
3. **Audio HUD Visualizer (`visualizer.js`):**
   - Renders real-time oscilloscope waveform, FFT frequency spectrum bars, RPM bar with redline indicator, and backfire flash pulses via `AnalyserNode`.

---

## 5. Architecture & File Map
- `app/src/main/kotlin/com/example/acousticmotors/MainActivity.kt` — Active `ComponentActivity` hosting the `WebView` and JS back-navigation bridge.
- `app/src/main/assets/index.html` & `styles.css` — Mobile-first cockpit UI layout and styling.
- `app/src/main/assets/app.js` — Screen state machine, breadcrumbs, D-pad touch/pointer controller, and telemetry bindings.
- `app/src/main/assets/soundEngine.js` — `VehicleSoundEngine` (Web Audio API graph + road-load physics loop).
- `app/src/main/assets/vehicles.js` — Full vehicle acoustic & drivetrain dataset (`VEHICLE_DATA`).
- `app/src/main/assets/visualizer.js` — `AudioHUDVisualizer` canvas renderer.
- `app/src/main/assets/audio/` — 10 bundled engine samples (`.wav` / `.ogg`).
- `app/src/main/kotlin/com/example/acousticmotors/ui/` & `data/` — Unused Jetpack Compose template files retained from project initialization.
