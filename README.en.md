<p align="center">
  <img src=".github/assets/banner.png" alt="Loka: find a place to live" width="100%">
</p>

<p align="center">
  <a href="README.md">Français</a> · <b>English</b>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Flutter-Dart%203.6-F7C01B?style=flat-square&logo=flutter&logoColor=white&labelColor=071a17" alt="Flutter, Dart 3.6">
  <img src="https://img.shields.io/badge/Firebase-Auth%20%C2%B7%20Google-14937a?style=flat-square&logo=firebase&logoColor=white&labelColor=071a17" alt="Firebase Auth and Google">
  <img src="https://img.shields.io/badge/API-backend--loka-f4f4f5?style=flat-square&labelColor=071a17" alt="backend-loka API">
  <img src="https://img.shields.io/badge/status-prototype-F7C01B?style=flat-square&labelColor=071a17" alt="Prototype">
</p>

<h3 align="center">Look for a home without chasing a rental agent all over town.</h3>

---

## The story

Finding a room or a flat often means days of visits, agent fees before you have even seen the place, and little reliable information about what matters: the kind of ceiling, the neighbours, the services nearby.

**Loka** wants to "save time and money while finding a quality home that fits your needs". The app shows listings with what local tenants actually look at, lets you filter by budget and criteria, and plans a coin system to unlock a listing's details.

## What the app does

- **Sign-in** with Google or by phone number (SMS code), through Firebase.
- **Home**: the list of available homes; Favourites, Journal and Profile tabs.
- **Filters**: minimum and maximum budget, amenities, ceiling type (concrete slab, plaster, suspended), proximity to a place.
- **Listing page**: rooms by type and surface, description, amenities, flatmates, number of neighbours, location opened in Google Maps, nearby services, advertiser details.
- **Coins**: balance, choosing how many coins to top up and how.
- **Payment methods**: saved Mobile Money numbers and bank cards, default method.
- **Journal**: a news feed.

Real payment for top-ups is not wired yet: the API credits coins without charging.

## The Loka family

| Repository | Role |
|---|---|
| **loka** | The mobile app (Flutter) |
| [backend-loka](https://github.com/predator229/backend-loka) | The API (Node.js, Express, MongoDB) |

```mermaid
flowchart LR
  APP[Flutter app] -->|sign-in| FB[Firebase Auth<br/>Google · phone]
  APP -->|Firebase token| API[backend-loka<br/>Express]
  API -->|verifies token| FA[Firebase Admin]
  API --> DB[(MongoDB)]
```

## Run it

```bash
git clone https://github.com/predator229/loka.git
cd loka
flutter pub get
flutter run
```

The app expects the API on `http://localhost:5050/api/` (see `lib/controllers/apis.controller.dart`) and a configured Firebase project (`lib/firebase_options.dart`).

## Layout

```
lib/
  views/          home, listing page, filters, coins, payment methods, profile, sign-in, journal
  controllers/    API calls, auth state, navigation
  models/         user, settings, country
  l10n/           French and English strings
images/           logo, icons, illustrations
assets/           country list
```

---

<p align="center">
  <a href="https://cybersds.fr"><img src=".github/assets/cybershield.png" alt="CyberShield Dev Solutions" width="44"></a><br>
  <sub>Designed and built by <a href="https://cybersds.fr"><b>CYBERSHIELD DEV SOLUTIONS</b></a> · Parakou, Benin</sub>
</p>
