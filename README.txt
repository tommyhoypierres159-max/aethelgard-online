AETHELGARD ONLINE — MISE À JOUR RELAIS + PvP

CONTENU
- index.html : client du jeu mis à jour.
- relais_v2.js : serveur WebSocket, guildes, alliances, factions et duels PvP.
- package.json : dépendance WebSocket et commande de démarrage Render.

INSTALLATION GITHUB / RENDER
1. Remplace le index.html de ton site GitHub Pages par celui du ZIP.
2. Dans le dépôt utilisé par Render pour le relais, remplace le fichier du serveur par relais_v2.js.
3. Vérifie que package.json est à la racine du dépôt Render.
4. Dans Render > ton service > Settings > Build & Deploy :
   - Build Command : npm install
   - Start Command : npm start
5. Déploie (Manual Deploy > Deploy latest commit).
6. Après le déploiement, ouvre https://aethelgard-relay.onrender.com/health
   Le serveur doit répondre avec un JSON contenant ok:true.

FONCTIONNALITÉS AJOUTÉES
- Factions renommées : Aurélys et Varkhane. Les anciennes valeurs Bonta/Brakmar sont converties automatiquement côté serveur.
- Agression immédiate : cliquer sur « Agresser » démarre directement un duel, sans demande d'acceptation à la cible.
- Duel PvP au tour par tour : frappe, frappe puissante, garde et abandon. Les actions et les PV sont validés par le serveur.
- Les récompenses de duel sont comptabilisées côté serveur (victoires, défaites, honneur).
- Reconnexion du relais et envoi du message d'identification du joueur dès l'ouverture du WebSocket.
- Guildes : création 1 000 000 Oryons ; invitations gratuites.
- Alliances : création 5 000 000 Oryons ; invitations gratuites.

IMPORTANT
Le service Render Free peut se mettre en veille et provoquer un délai au premier réveil. Attends que /health réponde ok:true avant de tester le jeu.
Le fichier JSON de données du serveur est local au service. Sur Render, configure un disque persistant et définis AETH_DATA_FILE vers un chemin situé sur ce disque si tu veux conserver les guildes, alliances et statistiques après redéploiement. Sans disque persistant, les données peuvent être perdues lors d'un redéploiement ou redémarrage.

Le duel PvP ajouté est un système tactique autonome au tour par tour dans une fenêtre de combat ; il n'utilise pas encore la grille de combat PvE existante.
