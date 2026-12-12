# Gofra Calculator

Android app for quick corrugated-board and corrugated-box weight estimates.

## Build
- Android Gradle Plugin 8.7.3
- Gradle 8.9
- Java 17
- Android SDK 35

Open the project in Android Studio, or run:

```bash
gradle assembleDebug
```

APK output:
`app/build/outputs/apk/debug/app-debug.apk`

## Included
- Corrugated sheet weight calculator (mm/cm/m, sheet area, batch weight)
- Corrugated box weight estimate for a regular slotted carton (FEFCO 0201)
- Paper cost estimate based on batch weight
- In-app calculation history (session only)
- Standalone Gofra Calculator launcher icon
- Sisu Trade / Trader of Dreams footer inside the app

## Calculation note
The box calculator estimates blank area as:
`(2 × length + 2 × width + glue flap) × (height + width)`

It is an estimate for a regular four-flap box. Actual die-line dimensions, flute take-up, board grade, glue, print, converting allowances and waste can vary by factory and box design. The entered board GSM is treated as the total grammage of the finished corrugated board.
