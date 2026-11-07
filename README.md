# AcousticMotors (Android)

AcousticMotors is a native Android vehicle engine sound simulator application that models realistic vehicle acoustics, throttle dynamics, RPM telemetry, and manual/automatic gear shifts across superbikes, supercars, and muscle cars.

## Features

- **Realistic Engine Physics:** Accurate gear ratios, redline cutoffs, primary reduction, and vehicle acoustic feedback.
- **Interactive Controls:** Accelerator pedal, brake, clutch, and paddle shifters.
- **Multiple Vehicle Profiles:** Supercars (V10, V12, Rotary), Superbikes (Crossplane, Screamer, V-Twin), and more.
- **Audio Synthesis:** Low-latency dynamic pitch and frequency modulation.

## Building and Running

### Prerequisites
- Android Studio Ladybug / Meerkat or Android SDK (API 34+)
- JDK 17 or higher

### Build APK
```bash
./gradlew assembleDebug
# or for release:
./gradlew assembleRelease
```
The output APK will be generated under `app/build/outputs/apk/`.
