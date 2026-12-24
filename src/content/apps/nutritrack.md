---
name: "NutriTrack"
tagline: "Just tell it what you ate."
platforms: [ios]
order: 2
icon: /apps/nutritrack/icon.png
accent: "#6E4BF5"
storeLinks:
  appStore: https://apps.apple.com/us/app/nutritrack-health-hero/id6795206336
screenshots:
  - src: /apps/nutritrack/screenshot-1.jpg
    alt: "Today: the week's days across the top, and '2 roti, dal tadka and a bowl of dahi' typed and read into items"
  - src: /apps/nutritrack/screenshot-2.jpg
    alt: "Importing a meal shared from ChatGPT, with each item's numbers filled in"
  - src: /apps/nutritrack/screenshot-3.jpg
    alt: "Searching 'dal' across 480+ Indian and Asian dishes"
  - src: /apps/nutritrack/screenshot-4.jpg
    alt: "Editing a logged item: its meal, amount, numbers and time, with Log again and Delete"
  - src: /apps/nutritrack/screenshot-5.jpg
    alt: "Today's supplements checklist"
  - src: /apps/nutritrack/screenshot-6.jpg
    alt: "Progress: streak, a short summary of the week, daily calories and weight"
  - src: /apps/nutritrack/screenshot-7.jpg
    alt: "Weight over 30 days against the pace of the plan, with an offer to update targets"
  - src: /apps/nutritrack/screenshot-8.jpg
    alt: "Your daily plan after one setup screen"
techStack: [Swift, SwiftUI, SwiftData, HealthKit, AVFoundation, Vision, App Intents, Foundation Models, WidgetKit, Swift Charts]
supportEmail: hello@sagarchandagarwal.com
faq:
  - q: "How do I log a meal?"
    a: "Just type it. Write '2 roti, dal, curd' in the box on Today and NutriTrack reads the dishes and amounts as you type; one tap logs them. You can also search, scan a barcode, paste a meal from ChatGPT into the same box, repeat a meal with 'Same as last time', or say 'Log a meal in NutriTrack' to Siri."
  - q: "Can I fix a meal, or fill in a day I missed?"
    a: "Yes. Tap any logged item to change its amount, meal or time, log it again, or delete it. Scroll back through recent days on Today, or pick any date from the calendar, and add what you missed; your streak follows the diary."
  - q: "Can I track my weight?"
    a: "Yes. Log weigh-ins on Progress in kg or lb and see your trend against the pace your plan is built on. When your weight has moved about 2 kg, NutriTrack offers to update your targets. With Apple Health connected, weigh-ins go to Health and readings from a scale or another app appear in your trend."
  - q: "What makes NutriTrack different from other calorie counters?"
    a: "It's built for the way India and Asia actually eat, and it stays out of your way. Over 480 dishes work offline with the names you use (search 'dahi', 'chawal', 'bhindi' or 'kway teow'), there's no account to create, and the whole app is three tabs: Today, Add and Progress."
  - q: "Can I bring in a meal I worked out with ChatGPT?"
    a: "Yes. Copy the reply and tap Paste in the box on Today, or select the text and choose Share → NutriTrack. It reads the items and their calories and macros, shows each one next to the original line so you can check it, and adds them to your day. This happens on your phone; NutriTrack doesn't use an AI service."
  - q: "Does NutriTrack use AI?"
    a: "Only on your iPhone. Meals are read by NutriTrack's own rules on every iPhone. On iPhones with Apple Intelligence, Apple's on-device model also helps with meals typed in your own words, such as 'had a couple of chapatis with some lentil soup'. Nothing you type is sent anywhere, dishes it has to estimate are marked 'AI est.', and you can switch it off in Profile → Smart reading."
  - q: "What if a barcode isn't found?"
    a: "Scan the nutrition label instead. Photograph the table on the pack, or pick a photo of it, and NutriTrack reads the numbers on your phone and fills them in for you to check."
  - q: "What kind of text can it import?"
    a: "One item per line with numbers ('Dal tadka — 210 kcal, 10g protein'), a recipe with a nutrition block, or just names ('2 roti, dal, curd'), which use NutriTrack's own values and are marked as estimates. You can edit any number before saving."
  - q: "Do I need an account?"
    a: "No. From version 1.2 there is no sign-in at all. Answer one setup screen and you're tracking. Everything stays on your device, and Profile → Erase all data removes it."
  - q: "How does NutriTrack set my calorie target?"
    a: "One setup screen asks your goal, activity, age, height and weight, then works out daily calories, protein, carbs and fat using the Mifflin-St Jeor equation. It's a starting point you can adjust at any time."
  - q: "Can I track supplements?"
    a: "Yes. Add what you take from a reference library of 37 common supplements (vitamin D, B12, iron, whey, creatine, isabgol, ashwagandha and more) or create your own, tick them off each day, and set optional reminders. Protein scoops count toward your macros automatically."
  - q: "Do I have to weigh everything in grams?"
    a: "No. Foods come with household measures (a bowl of dal, a piece of roti, a glass of chaas), so one tap logs a realistic serving. Grams are there when you want precision."
  - q: "Does it respect my diet?"
    a: "Yes. Choose from ten styles, including vegetarian, eggetarian, vegan, Jain (no onion, garlic or root vegetables), halal, kosher, gluten-free and dairy-free, and conflicting foods stay out of your suggestions and searches."
  - q: "What about water, sleep and Apple Health?"
    a: "Water and sleep tracking are optional and switched off by default to keep Today simple; turn them on in Profile. With your permission NutriTrack saves meals, water and weight to Apple Health and reads your weight and last night's sleep."
  - q: "Is it private? Is it free?"
    a: "Your diary, plan and supplements live entirely on your device. There's no server, no ads and no analytics. NutriTrack is completely free: no subscription and no locked features."
changelog:
  - version: "1.3"
    date: "2026-12-24"
    notes:
      - "Past days: scroll back on Today, or pick any date, and fill in what you missed"
      - "Edit a meal: change the amount, the meal or the time, or log it again"
      - "Same as last time: repeat your usual breakfast in one tap"
      - "Weight: log weigh-ins, see your trend against your plan, and update your targets when your weight changes. Works with Apple Health"
      - "Progress: 7, 30 or 90 days, with a short summary. Tap a day to open it"
      - "Scan a nutrition label when a barcode isn't known"
      - "Ideas for your next meal that fit what's left today"
      - "Siri and Shortcuts, Lock Screen widgets, and widgets in light mode"
      - "On iPhones with Apple Intelligence, meals typed in your own words are understood better, on your iPhone"
      - "iPad: Today in two columns. Fixes for reminders, the streak and numbers that went stale overnight"
  - version: "1.2"
    date: "2026-11-19"
    notes:
      - "Just type it: write '2 roti, dal, curd' on Today and it's logged"
      - "No account needed: one setup screen, then start tracking"
      - "Import from ChatGPT: share or copy a meal or recipe and NutriTrack fills in the items and numbers"
      - "Supplements: daily checklist, reminders and a 37-item reference library"
      - "Three simple tabs: Today, Add and Progress"
      - "480+ offline Indian and Asian dishes, plus country-first product search"
      - "Now on iPad, with landscape and Split View"
      - "New design, a new icon with Bite the mascot, readable light mode, and many fixes"
  - version: "1.0"
    date: "2026-08-14"
    notes:
      - "Fiber tracking and widget fixes"
      - "USDA FoodData Central integration and light mode"
      - "Indian-first food database with regional-language aliases"
      - "Home screen widgets, barcode scanning, missions and streaks"
---

## What it is

Just tell NutriTrack what you ate. Type "2 roti, dal, curd" and it's logged, with calories and macros worked out. It's a crisp tracker for iPhone and iPad, built for the way India and Asia actually eat. Over 480 dishes, from poha and dal tadka to ramen and nasi lemak, work offline with household servings and regional names.

It also takes what you've already worked out elsewhere: share or copy a meal from ChatGPT or any assistant and NutriTrack fills in the items and numbers, without calling an AI service itself. Your diary goes back in time, so you can fix a meal or fill in a day you missed, and it tracks your weight alongside your plan. There's no account, and everything stays on your device.

## How it works

1. **Set up in under a minute.** One screen (goal, activity, age, height, weight) gives you a daily calorie, protein, carb and fat target. No sign-up.
2. **Just type it.** Write a meal the way you'd say it in the box on Today. NutriTrack reads the dishes and amounts as you type, and one tap logs them. You can also search or scan a barcode.
3. **Import from ChatGPT.** Paste a reply into the same box, or choose Share → NutriTrack. Check each item against the original line, edit if needed, and add it. Save dishes to reuse.
4. **Keep your supplements on track.** Add vitamins, minerals, protein powders or Ayurvedic staples from the reference library and tick them off each day.
5. **Fix it later.** Tap a logged item to change it, or go back to an earlier day and add what you missed.
6. **See your progress.** Progress shows 7, 30 or 90 days of calories and macros with a short summary, your streak, your weight trend and how often you took your supplements.
