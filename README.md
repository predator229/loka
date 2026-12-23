<p align="center">
  <img src=".github/assets/banner.png" alt="Loka : trouver un logement" width="100%">
</p>

<p align="center">
  <b>Français</b> · <a href="README.en.md">English</a>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Flutter-Dart%203.6-F7C01B?style=flat-square&logo=flutter&logoColor=white&labelColor=071a17" alt="Flutter, Dart 3.6">
  <img src="https://img.shields.io/badge/Firebase-Auth%20%C2%B7%20Google-14937a?style=flat-square&logo=firebase&logoColor=white&labelColor=071a17" alt="Firebase Auth et Google">
  <img src="https://img.shields.io/badge/API-backend--loka-f4f4f5?style=flat-square&labelColor=071a17" alt="API backend-loka">
  <img src="https://img.shields.io/badge/statut-prototype-F7C01B?style=flat-square&labelColor=071a17" alt="Prototype">
</p>

<h3 align="center">Chercher un logement sans courir la ville derrière un démarcheur.</h3>

---

## L'histoire

Trouver une chambre ou un appartement, c'est souvent des journées de visites, des frais de démarcheur avant même d'avoir vu le lieu, et peu d'informations fiables sur ce qui compte : le type de plafond, les voisins, les services autour.

**Loka** veut « économiser temps et argent tout en trouvant un logement de qualité qui correspond à vos besoins ». L'app montre les annonces avec ce que les locataires d'ici regardent vraiment, laisse filtrer selon son budget et ses critères, et prévoit un système de pièces pour accéder aux détails d'une annonce.

## Ce que fait l'app

- **Connexion** avec Google ou par numéro de téléphone (code SMS), via Firebase.
- **Accueil** : la liste des logements disponibles ; onglets Favoris, Journal et Profil.
- **Filtres** : budget minimum et maximum, aménagements, couverture de chambre (dallée, staffée, plafonnée), proximité d'un lieu.
- **Fiche logement** : pièces par type et surface, description, aménagements, colocataires, nombre de voisins, localisation ouverte dans Google Maps, services à proximité, informations sur l'annonceur.
- **Pièces** : solde, choix du nombre de pièces à recharger et du moyen de recharge.
- **Moyens de paiement** : numéros Mobile Money et cartes bancaires enregistrés, choix du moyen par défaut.
- **Journal** : un fil d'actualités.

Le paiement réel des recharges n'est pas encore branché : l'API crédite les pièces sans encaissement.

## La famille Loka

| Dépôt | Rôle |
|---|---|
| **loka** | L'app mobile (Flutter) |
| [backend-loka](https://github.com/predator229/backend-loka) | L'API (Node.js, Express, MongoDB) |

```mermaid
flowchart LR
  APP[App Flutter] -->|connexion| FB[Firebase Auth<br/>Google · téléphone]
  APP -->|jeton Firebase| API[backend-loka<br/>Express]
  API -->|vérifie le jeton| FA[Firebase Admin]
  API --> DB[(MongoDB)]
```

## Démarrer

```bash
git clone https://github.com/predator229/loka.git
cd loka
flutter pub get
flutter run
```

L'app attend l'API sur `http://localhost:5050/api/` (voir `lib/controllers/apis.controller.dart`) et un projet Firebase configuré (`lib/firebase_options.dart`).

## Structure

```
lib/
  views/          accueil, fiche logement, filtres, pièces, moyens de paiement, profil, connexion, journal
  controllers/    appels à l'API, état d'authentification, navigation
  models/         utilisateur, réglages, pays
  l10n/           textes français et anglais
images/           logo, icônes, illustrations
assets/           liste des pays
```

---

<p align="center">
  <a href="https://cybersds.fr"><img src=".github/assets/cybershield.png" alt="CyberShield Dev Solutions" width="44"></a><br>
  <sub>Conçu et développé par <a href="https://cybersds.fr"><b>CYBERSHIELD DEV SOLUTIONS</b></a> · Parakou, Bénin</sub>
</p>
