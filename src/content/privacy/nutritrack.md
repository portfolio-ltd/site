---
app: "NutriTrack"
lastUpdated: "2026-12-24"
---

## Overview

NutriTrack keeps your food diary on your device and talks to the internet only to look up food information. This policy explains exactly what data the app handles and where it goes.

## Data we collect

**We do not operate any servers and do not collect your personal data.** NutriTrack has no analytics, no advertising, no crash reporting, and no tracking of any kind.

## No account

From version 1.2, NutriTrack has no sign-in of any kind: you answer one setup screen and start tracking. Earlier versions offered an optional email or Sign in with Apple profile that was stored only on your device and never transmitted; after updating, that sign-in is no longer used and your diary carries over as it is.

## Data stored on your device

Your food diary, custom and saved foods, recipes, supplements (doses, reminder times and the days you mark them taken), streak, optional hydration and sleep logs, weigh-ins (each weight you log, with its date), and settings are stored locally using Apple's SwiftData. So are the setup answers used to calculate your daily targets: age, sex (optional), height, weight, activity level, goal and dietary preferences, plus a name if you choose to add one. The Home Screen and Lock Screen widgets read a summary through a private App Group shared only with the app. There is no cloud sync.

## Importing text from other apps

You can bring a meal or recipe into NutriTrack from another app, for example a reply from ChatGPT, by sharing the text to NutriTrack or by copying it and tapping Paste in the app. The text is read **on your device** to find food names and nutrition values; it is not sent to us, to an AI service, or to anyone else. Shared text is held in the private App Group only until the app opens it. NutriTrack reads your clipboard only when you tap Paste. Meals you type into the app are read the same way, on your device.

## Smart reading (on your device)

From version 1.3, on iPhones with Apple Intelligence, NutriTrack can use Apple's on-device language model to understand meals typed in your own words. The model runs on your iPhone, so the text still does not leave your device and is not sent to us or to any AI service. You can turn this off in Profile → Smart reading; NutriTrack then reads text with its built-in rules only, as it does on every other iPhone.

## Siri and Shortcuts

If you log a meal or water with Siri or the Shortcuts app, iOS passes your words to NutriTrack, which reads them on your device in the same way. How Siri itself handles a spoken request is covered by Apple's privacy policy.

## Food database lookups

To identify foods, NutriTrack sends **only the search text you type or the barcode you scan** to two public food databases:

- **Open Food Facts** (search.openfoodfacts.org and world.openfoodfacts.org) — packaged and branded foods
- **USDA FoodData Central** (api.nal.usda.gov) — generic foods and branded fallback

To show products sold near you first, product searches may also include your country, taken from your device's region setting. These requests contain no personal identifiers, no account information, and nothing about your diary. Previously scanned barcodes are cached on-device so repeat scans work offline.

If you manually enter nutrition facts for a product that's missing from Open Food Facts, that product information (barcode, name, brand, nutrition values — never anything about you or your diary) is contributed back to the Open Food Facts public database under its open-data licence.

## Apple Health (optional)

With your permission, NutriTrack saves the calories, protein, carbs, fat and water you log to Apple Health, and from version 1.3 the weight you log as well. It reads two things from Health: your weight, so weigh-ins recorded by a scale or another app appear in your trend, and last night's sleep, to show it on Today. Weigh-ins read from Health are copied into the weight log on your device.

When you delete a meal, a water entry or a weigh-in in NutriTrack, the entry NutriTrack saved to Health is removed too. Entries from other apps are never changed.

Health data is handled by Apple's HealthKit on your device; it is never sent to us or any third party. Revoke access anytime in Settings → Health.

## Camera and photos

Camera access is used to scan food barcodes and, from version 1.3, to photograph a nutrition label when a barcode isn't known, so the app can read the numbers off it. You can choose a photo of a label from your library instead; NutriTrack sees only the photo you pick. Barcodes and labels are read on your device, and the images are never stored by the app or uploaded.

## Notifications

Meal, hydration, streak, and supplement reminders are local notifications scheduled on your device, only if you allow notifications.

## Health information

Nutrition targets and supplement information in NutriTrack are general estimates for adults, not medical advice. Supplement reference data (daily needs and upper limits) is bundled in the app and works offline.

## Data deletion

Use "Erase all data" in Profile to erase everything, including your weigh-ins, or simply delete the app. Health data you wrote can be removed from the Health app.

## Children's privacy

NutriTrack does not knowingly collect any data from anyone, including children under 13.

## Changes to this policy

If this policy changes, the updated version will be posted on this page with a new "last updated" date.

## Contact

Questions about privacy? Email [hello@sagarchandagarwal.com](mailto:hello@sagarchandagarwal.com).
