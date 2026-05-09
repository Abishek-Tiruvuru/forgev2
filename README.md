# Forge — Gym Tracker PWA v5

Gym + nutrition + hydration + cardio + projections, all in one offline PWA.

## What's new in v5

### Personal greeting
- Asks for your name as the first onboarding step
- "Good morning, [name]" toast every time you open the app on a new day
- Time-based greeting variants (morning / afternoon / evening / night / midnight)
- Name editable any time in Settings

### Better navigation
- New **Fuel** tab in the bottom nav — combines Nutrition + Hydration in one place, since these are the things you log most often
- Stats tab now shows: Lifting progress, Cardio, Projections (food moved out)
- New **Profile** tab combines Ranks/Quests + Settings
- 5 clean tabs: Home / Split / Fuel / Stats / Profile

### Fuel screen
- Two big tappable rings showing today's calories and water at a glance
- Quick-log row for instant water/food/scan
- Live macro bars with stagger animations
- Recent meals with timestamps
- Hit-state border colors when goals achieved

### Hydration screen
- Big visual with rising water fill animation as % climbs
- Container indicators that pop in one by one
- Three log buttons: full container, half, custom (any ml)
- Undo last drink
- 14-day history bar chart (green when goal hit, blue otherwise)

### Goal-hit celebrations
- 🎉 Confetti burst + haptic cheer when you hit your daily water goal
- 🎉 Same when you hit your daily calorie target
- Dedicated celebration banner with bouncing icon
- Only fires once per day per goal — no spam

### Smooth animations everywhere
- Page transitions: smooth fade + slide-up entry on every screen
- Card stagger: each card on a screen fades in 70ms after the previous one
- Macro bars expand from 0 to filled with a delay
- Container pips pop in sequentially during hydration
- Onboarding name field has floating wave emoji
- Quest items slide in from the left
- Reduced-motion respected for accessibility

### Local-only storage badge
- Settings shows a clear "Your data lives on this device only" card with a 🔒 icon
- No accounts, no servers, no tracking

## Carried forward from v4

- 270+ Indian foods database with smart parser
- Manual food entry + scan label (OCR or AI vision)
- Personal food library with quantity picker
- Workouts with exercise alternatives, custom split, RIR-based progressive overload
- Cardio tracker with METs-based calorie calc
- Weight + muscle gain projections
- 6 ranks (Novice → Legend) with XP and daily quests

## File layout
```
forge/
├── index.html          ← the entire app (~290KB)
├── manifest.json
├── sw.js               ← cache v5
└── icons/
```

## Deploy

1. **Host**: drag the `gym-app` folder onto https://app.netlify.com/drop → get HTTPS URL
2. **APK**: paste URL into https://www.pwabuilder.com/ → Package For Stores → Android → Generate
3. **Install**: transfer the `.apk` to your phone, allow unknown apps, tap to install

## Privacy

Everything runs on your device. The only network calls are:
- Loading the app once (then cached for offline use forever)
- Tesseract OCR data (~5MB, downloaded once on first scan, cached forever)
- Anthropic API (only if you opt in by adding a key in Settings)

Reset wipes everything. Uninstalling wipes everything.
