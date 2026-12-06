# Shanti Alankar Mandir — Flutter starter

A cross-platform Flutter app starter for Android and iOS, based on the supplied reference screens. It includes the five bottom tabs, shop banner, contact details, GST calculator, phone OTP integration code, and a backend adapter for live gold/silver rates.

## Current project status

- UI and navigation: implemented in Flutter.
- Shop identity and supplied banner: added.
- Phone OTP: Firebase Auth code is included, but intentionally disabled until you configure your own Firebase project.
- Live gold/silver: backend endpoint and provider adapter are included. No fake rates are displayed. A paid/authorized provider subscription and its exact API credentials/schema are needed before live rates can work.
- Previous day: the backend saves one daily snapshot after a successful provider fetch. The current starter exposes previous closing values; intraday high/low history requires a provider that supplies historical OHLC/high-low data.
- Store catalogue: category landing page is ready; real product photos, descriptions, inventory and prices have not been supplied yet.
- APK/IPA: not built in this environment because Flutter SDK, Android SDK, Xcode signing and Firebase project credentials are not available here.

## 1. Install tools

Install Flutter, Android Studio (Android SDK) and Xcode on a Mac for iOS builds. Check Flutter installation:

```bash
flutter doctor
```

From this folder generate the native platform folders (if they are not present):

```bash
flutter create --platforms=android,ios .
flutter pub get
```

## 2. Configure Firebase phone login

1. Create a Firebase project at https://console.firebase.google.com/.
2. Add Android and iOS apps using the same application ID you choose for this project.
3. Enable **Authentication → Sign-in method → Phone** and set the allowed SMS regions to the countries you serve.
4. For Android, add the app SHA-1/SHA-256 fingerprints in Firebase.
5. For iOS, configure the APNs key/capabilities as required by Firebase.
6. Install FlutterFire CLI and configure both platforms:

```bash
dart pub global activate flutterfire_cli
flutterfire configure
```

This generates `lib/firebase_options.dart` and replaces the placeholder. Then change `kFirebaseConfigured` to `true` in `lib/app_config.dart`. The login button is on the Home header. Test OTP using Firebase's test phone-number facility before production.

Official docs: https://firebase.google.com/docs/flutter/setup and https://firebase.google.com/docs/auth/flutter/phone-auth

## 3. Connect a real gold/silver provider

Choose a rate provider that is licensed to supply the rates you intend to display. Before integrating it, obtain its current API documentation, commercial terms, authentication method, rate units, update schedule, and historical-data availability directly from that provider. Do not assume the sample response or auth header below is your actual contract.

The backend adapter expects an IBJA-style response containing:

```json
{
  "date": "YYYY-MM-DD",
  "updated_at": "ISO-8601 timestamp",
  "gold": { "999": 0, "995": 0, "916": 0 },
  "silver": { "999": 0 }
}
```

These zeros are schema examples only, not rates. Edit `backend/src/server.js` `normalize()` to match the exact provider documentation. Configure the server:

```bash
cd backend
cp .env.example .env
# Edit .env with the provider URL, API key and confirmed auth header/scheme
npm install
npm start
```

Never commit `.env`, and never put a provider API key in Flutter/Dart code. Deploy this backend to an HTTPS host before production. Then build Flutter with the deployed URL:

```bash
flutter run --dart-define=API_BASE_URL=https://YOUR-HTTPS-API-HOST
```

The default Android emulator URL `http://10.0.2.2:8080` is for local development only. A physical Android phone needs your computer's LAN IP and local network permission; iOS simulator/device needs a reachable backend URL. Use HTTPS in production.

## 4. Build

```bash
flutter build apk --release
flutter build appbundle --release
flutter build ipa --release
```

iOS archive/signing requires macOS and an Apple Developer signing setup. App Store / Play Store submission and business verification are separate steps.

## 5. Before public launch

- Verify the shop address, phone and email.
- Add a verified Google Maps pin.
- Add actual product catalogue images and prices.
- Confirm whether displayed rates are per gram or per kg, purity, taxes, making charges and update timestamps with the provider.
- Add privacy policy, terms, consent for phone authentication and support details.
- Add server-side rate limits, monitoring, secure secrets storage and backups before production.

## App configuration

Shop details are in `lib/main.dart` constants near the top. The banner is `assets/store_banner.png`.

# Shanti Alankar Mandir

Jewellery Shop Mobile App

Shop: Shanti Alankar Mandir
Address: Ghogha Chatti, Maniyar, Ballia, UP
Phone: 9838288485
Email: shantialankarmandir@gmail.com
lib/ 
backend/ 
assets/ 
pubspec.yaml
README.md 
.gitignore 
