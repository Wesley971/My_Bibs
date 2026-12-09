# My Bibs

Application mobile de suivi des biberons pour les parents, en React Native avec Expo. Tout est stocké sur le téléphone : pas de compte, pas de serveur.

| Accueil | Historique | Statistiques |
| --- | --- | --- |
| ![Total du jour, objectif et biberons du jour](docs/screenshots/accueil.jpg) | ![Historique groupé par jour](docs/screenshots/historique.jpg) | ![Graphique des 7 derniers jours et indicateurs](docs/screenshots/stats.jpg) |

<sub>Captures prises avec des données de démonstration.</sub>

## Ce que j'ai construit

- **Suivi du jour** : total, barre de progression vers l'objectif, et remise à zéro automatique à minuit, même si l'appli était en arrière-plan (minuteur + écoute d'`AppState`).
- **Historique** groupé par jour, avec modification et suppression confirmée.
- **Statistiques sur 7 jours** : graphique en barres fait à la main (View + SVG) coloré selon l'objectif, moyenne, meilleur jour, série de jours.
- **Scanner QR** avec `expo-camera`, protégé contre les doubles lectures.
- **Export CSV** compatible Excel français, partagé via la feuille de partage native.
- **Animations Reanimated** : fond étoilé, squelettes de chargement, toasts. Données versionnées (`schemaVersion`) pour de futures migrations.

## Stack

React Native 0.81, Expo SDK 54, TypeScript, React Navigation 7, Reanimated 4, AsyncStorage.

## Lancer le projet

```bash
npm install
npx expo start
```

Puis scanner le QR code avec l'appli Expo Go, ou lancer un émulateur Android / simulateur iOS.

---

Wesley Abdoul, développeur full stack TypeScript · [LinkedIn](https://www.linkedin.com/in/wesley-abdoul-ab2b36313) · [Portfolio](https://wesley971.github.io/Portfolio-Gold/)
