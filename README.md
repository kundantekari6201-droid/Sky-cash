# Cash Panda — Dark-Themed Flutter Earning App

A modern, dark-navy (`#0B1021`) Android earning application built with Flutter, featuring bright blue, purple, and gold coin UI accents plus full **Google AdMob SDK (`google_mobile_ads`)** integration.

## Modules Included

1. **Home Dashboard** (`lib/screens/home_screen.dart`):
   - Personalized greeting, gold coin wallet balance card, quick action grid (Surveys, Games, Tasks, Watch Videos), and shortcuts to all 6 extra earning features.
   - Displays **Banner Ad** cleanly at the bottom.
2. **6 Extra Earning Features**:
   - **Daily Check-in Streak** (`daily_checkin_screen.dart`): 7-day progressive coin bonus (triggers Rewarded Interstitial Ad before crediting).
   - **Lucky Spin Wheel** (`spin_wheel_screen.dart`): Interactive `CustomPainter` spin wheel with 3 daily spins (triggers Rewarded Interstitial Ad before crediting).
   - **Scratch & Win Cards** (`scratch_card_screen.dart`): Digital interactive scratch-to-reveal foil card (triggers Rewarded Interstitial Ad before crediting).
   - **Daily Math & GK Quiz** (`quiz_screen.dart`): Countdown timer quiz rewarding coins for each correct answer.
   - **Promo Code Box** (`promo_code_screen.dart`): Redeem giveaway codes (test codes: `PANDA100`, `WELCOME50`, `BONUS250`, `INDIA2026`).
   - **Weekly Leaderboard** (`leaderboard_screen.dart`): Top 10 ranking podium & weekly prize pool. Displays **Banner Ad** cleanly at the bottom.
3. **Offerwall & Playtime Games**:
   - `offerwall_screen.dart`: Clean grids for Survey partners (`CPX Research`, `BitLabs`, `TimeWall`, etc.) and Task partners (`Tapjoy`, `TimeWall`, `Adscend`, `Torox`, etc.).
   - `games_screen.dart`: `Catalog` and `My Apps` tabs showing per-minute and total coin payouts. Displays **Banner Ad** cleanly at the bottom.
4. **Refer & Earn** (`refer_earn_screen.dart`):
   - Unique referral link generator with copy button, one-click WhatsApp / Facebook / SMS share buttons, "How it works", and referral history tab.
5. **Wallet & Withdrawal** (`wallet_screen.dart`):
   - Coin-to-INR converter (`100 coins = ₹1 INR`), UPI ID payout options (**PhonePe**, **GPay**, **Paytm**), Gift Card options (**Google Play**, **Amazon Pay**), and **Pending / Completed** transaction history tabs.

## Google AdMob Configuration

All AdMob IDs and the safety switch live in `lib/config.dart`:

- **Safety Flag**: `const bool isTestMode = true;`
  - When `true`, Google's official Android test ad unit IDs are used automatically so you can test safely without risking policy violations.
  - Switch `isTestMode` to `false` before publishing your release build to activate your live IDs.
- **AdMob App ID** (in `android/app/src/main/AndroidManifest.xml`): `ca-app-pub-8149287913281823~2599478562`
- **Live Banner Ad Unit ID**: `ca-app-pub-8149287913281823/5459098702`
- **Live Rewarded Interstitial Ad Unit ID**: `ca-app-pub-8149287913281823/8692087503`

Coins for **Watch Videos**, **Spin Wheel**, **Scratch Card**, and **Daily Check-in** are credited **only inside the SDK's `onUserEarnedReward` callback**.

## Running the Project

```bash
flutter pub get
flutter run
```

> Requires Flutter `>=3.38.1` (Dart `>=3.10.0`) for `google_mobile_ads: ^9.3.0`, and Android SDK 35 (`minSdk 23`).
