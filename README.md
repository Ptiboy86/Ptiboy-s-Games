# PtitBoy's Christmas Games — prototype

## Contenu
- Interface responsive pensée pour mobile et ordinateur.
- Menu de Noël, musique synthétique originale (Web Audio) et effets sonores activables séparément.
- Yéti Snake sur grille 18 × 18.
- Snow Smash sur grille 3 × 3, 3 vies, vitesse qui augmente puis se stabilise.
- Snow Runner à 3 voies, avec flocons, obstacles, saut et glissade.
- Pause de 3 minutes maximum.
- Classements locaux de démonstration via `localStorage`.

## Lancer le prototype
Ouvrir `index.html` dans un navigateur récent. Aucun paquet à installer.

## Important : prototype, pas encore bot Discord publié
Cette première version est un prototype jouable dans un navigateur. Les classements sont stockés sur l'appareil et ne sont donc pas encore partagés entre les joueurs.
Pour le rendre accessible depuis Discord sur Android, iOS et ordinateur, il faudra ensuite :
1. Créer une application dans le Discord Developer Portal.
2. Configurer une Discord Activity et son URL publique HTTPS.
3. Héberger l'interface et un serveur sécurisé.
4. Ajouter l'authentification Discord et une base de données distante pour les classements.
5. Tester les Activities sur les clients mobiles Discord compatibles.

Ne jamais placer le token du bot ou un secret Discord dans le JavaScript du navigateur. Les secrets doivent rester côté serveur.

## Prochaines améliorations conseillées
- Authentification Discord et pseudo/avatar réels.
- Classements mondiaux synchronisés.
- Vraies animations/sprites illustrés cohérents.
- Ajustement fin des règles, collisions et difficulté après tests.
- Musiques de Noël sous licence ou compositions originales.
