# Short Escape Play — structure commune, 18 novembre 2026

Versions : Paddock V30 / Opération Mousse V35 / Sélection Prestige V37.

## Périmètre
Ces trois livraisons restent indépendantes. Aucune dépendance à un autre ZIP. Chaque jeu conserve sa palette, ses décors, son audio et ses énigmes. L’interface commune est une copie locale de play.js / play.css ; les particularités de chaque jeu sont dans play-game.css. Il faut répercuter les évolutions de la structure commune dans les trois projets, sans fusionner leurs données Firebase.

## Structure de référence
Accueil : logo Short Escape Play cliquable (short-escape.com), logo du jeu, synopsis, Créer une équipe, Retrouver mon équipe ou Reprendre la partie, joueurs/durée, Classement, Données, Mentions légales, Crédits, Déconnexion si connecté. Mention alcool sur deux lignes et signature BERT CREATION discrète et cliquable, espacées.
Partie : bandeau supérieur maison, pause/reprise, équipe tronquée, chrono, son. Bandeau inférieur flèches, zoom, indices et délai. L’étape et son objectif ne sont plus répétés dans ce bandeau ; les consignes propres aux énigmes restent intactes.
Les indices reprennent les textes, délais et quantités de l’administration de chaque jeu. Le panneau liste Indice 1, Indice 2, etc., avec leur délai tant qu’ils sont verrouillés, sans ajout de texte d’objectif.
Fin : décor du jeu lisible sous un fondu, logo du jeu, Mission accomplie, équipe et chrono, puis Partager ma story, Rejouer avec cette équipe, Classement, Retour au portail. Le visuel story n’occupe plus l’écran de résultat. Short Escape Play apparaît sous les actions.
Les logos des stories PNG ne sont pas cliquables : les liens sont actifs dans l’interface du jeu.

## Pause et scores
Le nouveau service POST api/clock vérifie les identifiants de la partie. La pause est enregistrée côté serveur, reprise après rechargement et synchronisée entre appareils. Pendant une pause, seul le bandeau supérieur reste net et utilisable. Les délais d’indices et le temps de jeu excluent la pause. Les animations et les sons sont suspendus.
Le classement est limité au code d’activation de la partie authentifiée. Toutes les parties réussies sont affichées, y compris les rejeux. Le numéro est calculé par identifiant d’équipe et ordre de démarrage (et non par simple nom) ; la date apparaît à côté du résultat. Les tentatives abandonnées peuvent donc créer des numéros non consécutifs dans la liste des réussites. Les anciennes réussites présentes dans l’historique sont également prises en compte. Les démonstrations sont exclues. L’effacement administratif du classement marque aussi les parties concernées comme masquées.
Les scores demeurent calculés côté serveur. Le bonus café du Paddock est conservé : une fois par partie, 30 secondes gagnées, appliquées au chrono final.

## Spécificités Paddock
Le post-it fûts vides est masqué dans le simulateur, y compris à l’écran de contact.
L’aide à la conduite remplace les indices pendant la course. Le temps commence au premier départ, s’accumule pendant l’épreuve (y compris entre deux essais), exclut les pauses et reste mémorisé. Au bout de quatre minutes : « Souhaitez-vous une aide à la conduite ? ». Refuser reporte la proposition d’une minute. Accepter réduit réellement le trafic affiché et les véhicules pris en compte pour les collisions. Une aide supplémentaire peut être proposée une minute plus tard, jusqu’à trois niveaux. Aucun seuil d’échecs ne déclenche l’aide.
Le logo blanc officiel du Paddock est associé à Short Escape Play, séparé par un trait vertical, dans la story. Dans l’interface, il mène à https://www.lepaddockamneville.com/ ; les liens s’ouvrent dans un nouvel onglet.

## Vérifications
Syntaxe de tous les scripts JavaScript vérifiée. Préparation Firebase exécutée pour les trois distributions. Essais en navigateur Chromium aux dimensions mobiles : trois accueils publics, formulaire Paddock, barre de commandes, pause/reprise, reprise d’une pause après rechargement, trois écrans de résultat et préparation des stories. Course : offre à quatre minutes, refus et report d’une minute, masquage du post-it, sauvegarde du délai. Tests serveur avec doubles de base de données : autorisation de pause, idempotence, durée nette, bonus café, classement par code, parties répétées et noms identiques appartenant à des équipes différentes.
Les tests n’ont pas utilisé la base Firebase de production. Aucun déploiement en ligne n’a été effectué. Après publication, faire une partie de contrôle avec un code de test, notamment sur un véritable iPhone (Safari), puis vérifier la reprise sur un deuxième appareil.

## Transmission
Pour poursuivre chaque jeu dans sa conversation dédiée, transmettre son nouveau ZIP complet. Le présent fichier fixe la structure à préserver. Ne pas repartir d’un ancien ZIP V29/V34/V36, au risque de perdre cette harmonisation.


# Correctifs d’ergonomie — 18 novembre 2026

- Bandeau supérieur : accueil, pause, son, équipe puis chrono. Icônes regroupées ; nom tronqué si nécessaire ; chrono séparé.
- Bandeau inférieur : séparateurs verticaux identiques autour du zoom.
- Indices : fenêtre centrée dans la zone visible, croix accessible et fermeture Échap.
- Accueil : groupe principal abaissé et resserré ; déconnexion rapprochée des autres liens ; logo Short Escape Play conservé.
- Classement : colonne dédiée aux chronos, alignée à droite ; équipe et numéro de partie à gauche ; date en dessous.
- Paddock uniquement : nouveau fichier Message megane.mp3 intégré sans modification de la voix.

Vérifications : rendu et interactions automatisés Chromium aux formats 320×640, 390×844, 844×390 et 1280×800 ; noms longs, fermeture des indices, ordre des commandes et alignement des temps. Tests serveur existants : pause, classement par code, tentatives et bonus café. Pas de test sur appareil iPhone physique. Aucun déploiement effectué.
