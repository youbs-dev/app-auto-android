# Scénic Trajets

App Android + Android Auto qui enregistre les trajets (GPS, batterie, coût) et les envoie à Dawarich.
Kotlin, un seul module `app`. Code, commentaires, interface et commits en français ; l'interface tutoie.

- Package Kotlin : `fr.brice.scenictrajets`. Identifiant de l'app : `fr.youbs.scenictrajets`. Ne pas les aligner.
- Sources : `app/src/main/java/fr/brice/scenictrajets/`

## Où chercher

| Sujet | Fichiers |
|---|---|
| Écrans voiture (Car App Library) | `TestCarAppService`, `HomeScreen`, `TripsScreen`, `DiagnosticScreen`, `AllDataScreen`, `ChargersScreen` dans `Chargers` |
| Écrans téléphone (Compose, Material 3) | `MainActivity`, `SettingsActivity`, `BilanActivity`, `TripMapActivity`, `AppTheme` |
| Données lues dans la voiture | `CarData` (lecture), `CarSnapshot` dans `TripRecorder` (dernières valeurs) |
| Démarrage et fin automatiques | `DrivingDetector`, `TripService` |
| Enregistrement et fichiers CSV | `TripRecorder` |
| Calculs et textes communs | `TripStats`, `Routes` (domicile-travail), `Places` |
| Recharges, prix, coûts | `Energy` |
| Bornes et alerte batterie | `Chargers` (OpenStreetMap) |
| Véhicules | `Vehicles` |
| Envoi Dawarich, conservation | `Sync` |
| Température | `Weather` (Open-Meteo) |
| Plantages | `CrashLog` |

`MainActivity.kt` et `SettingsActivity.kt` dépassent 500 lignes : cherche la section utile avant de lire.

## Compiler

```bash
./gradlew assembleDebug
```

JDK 17, AGP 9.1, Gradle 9.3, `compileSdk` 37, `minSdk` 26. Il n'y a pas de tests automatiques : dire clairement
ce qui n'a pas été vérifié. GitHub Actions compile l'APK à chaque push (artefact `scenic-trajets-debug`).

## Publier

1. Augmenter `versionCode` et `versionName` dans `app/build.gradle.kts`.
2. Un message de commit contenant `[publier]`, ou une étiquette `publier-…`, envoie l'app sur Google Play
   (tests internes). **Ne jamais l'écrire sans demande explicite.**

## Pièges connus

- `androidx.car.app.MAP_TEMPLATES` doit rester dans le manifeste, sinon l'écran Bornes fait planter l'app.
- Un écran voiture doit prévoir que la donnée, l'autorisation ou la carte soit refusée. Afficher la raison, ne pas planter.
- Android Auto envoie la charge **brute** de la batterie. Afficher la valeur corrigée par `Vehicle.shownPercent`
  (Scénic : 96,3 % brut = 100 % affiché).
- `trajets.csv` et les fichiers de points contiennent l'historique réel. Séparateur `;`. N'ajouter une colonne qu'à la
  fin, avec une migration comme `migrateVehicleColumn`, et rester capable de lire les anciens fichiers.
- Appeler `VehicleStore.init(context)` au démarrage de chaque partie de l'app (écran, service, voiture).
- L'identifiant du véhicule d'origine est `scenic` : il sert aussi d'appareil dans Dawarich, ne pas le changer.
- Dawarich : une redirection ou une page HTML est un échec, même avec un code 200. Garder
  `instanceFollowRedirects = false`. Sur Umbrel, `/api/*` doit être accessible sans connexion Umbrel.
- Un trajet non envoyé ne doit jamais être supprimé par la durée de conservation.
- Versions de Compose, AGP et `compileSdk` liées entre elles : ne pas en monter une seule sans raison.

## Règles

- Dépôt public : aucune clé API, adresse de serveur ou position réelle. `app/debug.keystore` est versionné exprès ;
  la clé Google Play reste dans les secrets GitHub.
- Services externes gratuits et sans clé uniquement, sauf accord.
- Changement ciblé, sans reformater le reste du fichier.
