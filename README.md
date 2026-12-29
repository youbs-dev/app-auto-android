# Scénic Trajets

App Android et Android Auto qui enregistre les trajets de la voiture : parcours GPS, batterie, coût. Conçue pour un Renault Scénic électrique, elle gère aussi plusieurs véhicules.

Version actuelle : **0.25 (test)**. Il faut Android 8 ou plus récent.

## Ce que fait l'app

**Dans la voiture (Android Auto)**
- Trajet en cours, batterie, total du jour, bouton Démarrer / Arrêter
- Derniers trajets
- Bornes de recharge proches et alerte batterie basse
- Diagnostic : tout ce que la voiture transmet, avec la raison quand une valeur manque

**Sur le téléphone**
- Historique des trajets et carte du parcours
- Bilan : distance, énergie, coût, comparaison avec l'essence, journal des recharges
- Trajets domicile-travail comparés à la moyenne du même parcours
- Température extérieure de chaque trajet
- Envoi des trajets vers un serveur [Dawarich](https://dawarich.app)

L'enregistrement peut démarrer tout seul quand le téléphone détecte la conduite avec Android Auto connecté. Il s'arrête à la déconnexion ou après 10 minutes à l'arrêt.

## Installer

**Depuis GitHub :** ouvre la dernière exécution réussie de *Build APK* dans l'onglet *Actions*, télécharge `scenic-trajets-debug`, puis installe l'APK sur le téléphone.

**Depuis Android Studio :** ouvre ce dossier, branche le téléphone avec le débogage USB activé, puis clique sur ▶ *Run*.

**Depuis Google Play :** réservé aux testeurs du canal « Tests internes ».

Si l'app installée hors Google Play n'apparaît pas dans la voiture, active le mode développeur d'Android Auto (*Paramètres > Appareils connectés > Android Auto*, touche « Version » 10 fois), puis coche **Sources inconnues** dans *Paramètres pour les développeurs*.

## Régler

Dans l'app, ouvre *Réglages* :

1. **Android Auto et autorisations** : autorise la localisation et les données du véhicule.
2. **Véhicules** : chaque voiture est ajoutée à sa première connexion. Vérifie la capacité de la batterie.
3. **Prix de l'énergie** : prix du kWh et de l'essence, pour le calcul des coûts.
4. **Dawarich** (facultatif) : adresse du serveur et clé API, puis *Enregistrer et tester la connexion*. Si Dawarich tourne sur Umbrel, `/api/*` doit être accessible sans connexion Umbrel.

## Données

- Les trajets restent sur le téléphone, avec une copie dans *Téléchargements/Scenic Trajets*.
- Les fichiers de points sont gardés 2 mois par défaut. Si l'envoi automatique à Dawarich est configuré, un trajet n'est jamais supprimé avant d'avoir été envoyé.
- Pour les bornes et les cartes (OpenStreetMap), la température (Open-Meteo) et le nom des lieux (service d'adresses d'Android), l'app interroge des services externes, qui reçoivent donc des positions.

## Compiler

```bash
./gradlew assembleDebug
```

Il faut le JDK 17. L'APK se trouve dans `app/build/outputs/apk/debug/`.

## En cas de problème

*Réglages > Dépannage* affiche l'erreur exacte du dernier plantage. Sur un ordinateur, le journal Android utilise les filtres `ScenicTest` (données de la voiture), `ScenicTrajet` (enregistrement) et `ScenicSync` (envoi).
