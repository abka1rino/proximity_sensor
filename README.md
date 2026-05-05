# Proximity Sensor App

A Flutter application that displays a **green circle** when no objects are nearby and turns it **red** when an object appears within **20cm** of the device screen. The circle returns to green when the object moves away.

## Features

✨ **Real-time Proximity Detection**
- Uses the device's proximity sensor to detect nearby objects
- Displays visual feedback with a color-changing circle
- Green circle: No objects detected (> 20cm away)
- Red circle: Object detected (< 20cm away)

🎨 **Modern UI**
- Large, easy-to-read circular indicator
- Glowing shadow effect for better visibility
- Real-time status text showing detection state
- Dark theme for reduced eye strain
- Material Design 3 styling

📱 **Platform Support**
- ✅ Android (primary platform with proximity sensor support)
- ✅ iOS (if device has proximity sensor)

## Installation & Setup

### Prerequisites
- Flutter SDK installed (v3.11.5 or higher)
- Android Studio or Xcode for emulator/device testing
- Android device with proximity sensor or Android emulator

### Getting Started

1. **Clone or navigate to the project directory:**
   ```bash
   cd proximity_sensor
   ```

2. **Get dependencies:**
   ```bash
   flutter pub get
   ```

3. **Run the app on Android device/emulator:**
   ```bash
   flutter run
   ```

4. **Build APK (Android):**
   ```bash
   flutter build apk --release
   ```

5. **Build iOS app:**
   ```bash
   flutter build ios --release
   ```

## How It Works

The app uses the `proximity_sensor` plugin to listen to proximity sensor events and calculates **real distance in centimeters**:

### Distance Calculation
- The sensor returns raw integer values that are converted to actual distance measurements
- **Threshold**: 20cm is the critical distance for detection
- **When distance < 20cm**: Circle turns RED + "Object Detected!" message
- **When distance ≥ 20cm**: Circle remains GREEN + "No Object Nearby" message

### Real-time Feedback
- **Exact distance display**: Shows actual calculated distance in centimeters
- **Progress bar**: Visual indicator showing distance in the 0-100cm range
- **Status indicators**: Emoji warnings (⚠️ for close, ✓ for safe)
- The app updates in real-time as objects move closer or away

## Dependencies

- **proximity_sensor: ^1.3.10** - Accesses the device's proximity sensor
- **flutter_lints: ^6.0.0** - Code quality analysis

## Project Structure

```
lib/
  └── main.dart          # Main application with proximity sensor logic
android/
  └── app/src/main/
      └── AndroidManifest.xml    # Android permissions and configuration
ios/
  └── Runner/
      └── Info.plist     # iOS configuration
pubspec.yaml            # Flutter project configuration
```

## Permissions

### Android
- `WAKE_LOCK` - Allows the app to keep the device awake if needed

### iOS
- No special permissions required for proximity sensor access

## Customization

You can modify these aspects in `lib/main.dart`:

- **Circle size**: Change `width` and `height` in the `Container` widget (currently 200x200)
- **Colors**: Replace `Colors.red` and `Colors.green` with custom colors
- **Distance threshold**: Modify `THRESHOLD_CM` constant (currently 20.0 cm)
- **Max distance**: Adjust `MAX_DISTANCE_CM` for the sensor range (currently 100cm)
- **UI layout**: Adjust spacing, text styles, and layout structure

### Sensor Calibration

If the distance readings don't match your device's actual sensor range, adjust the `_calculateDistance()` function:

```dart
double _calculateDistance(int rawSensorValue) {
  // Adjust this formula based on your specific device's sensor
  // The sensor returns values that need to be mapped to actual distance
  
  // Example: if your sensor returns 0-50 instead of 0-100:
  // distance = (50 - rawSensorValue).toDouble();
}
```

**Pro Tip:** Test your device's sensor range by moving an object closer/away and noting the raw values in debug logs.

## Troubleshooting

### App won't run on emulator
- Ensure you're testing on a physical device with a proximity sensor
- Android emulators typically don't have proximity sensor simulation

### Proximity sensor not working
- Check if your device has a proximity sensor (most modern phones do)
- Verify the app has proper permissions (check device settings)
- Try restarting the device or app

### Build issues
```bash
# Clean and rebuild
flutter clean
flutter pub get
flutter run
```

## Notes

- The proximity sensor is typically located near the top of the device (earpiece area)
- The sensor works best in a dark environment
- The app is optimized for portrait orientation but supports all orientations

## License

This project is created for learning and development purposes.
