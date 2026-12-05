# Le Labo à Tests

Huit tests débiles et étonnamment précis, plus un jeu pour deviner les champions LoL, à faire seul ou entre potes. Ouvre `index.html` pour la page d'accueil.

| Test | Dossier | Questions |
|---|---|---|
| Quel est ton main LoL ? (173 champions) | `main-lol/` | 17 |
| Devine le Champ (jeu, 173 champions, 4 modes, un champion au hasard à chaque partie) | `devine-le-champ/` | – |
| Ton jeu idéal (672 jeux) | `jeu-ideal/` | 22 |
| Quel pouvoir dort en toi ? (61 pouvoirs) | `pouvoir/` | 24 |
| 16débilités (17 types, dont un secret) | `16debilites/` | 48 |
| Qui est le plus gros kiffeur ? (1 à 10 joueurs) | `kiffeur/` | 20 |
| Le Grand Test de Personnalité (15 profils) | `personnalite/` | 40 |
| Quel perso de South Park es-tu ? (18 personnages) | `south-park/` | 19 |
| Quel poney de My Little Pony es-tu ? (18 personnages) | `my-little-pony/` | 18 |

Tout fonctionne hors ligne : chaque test est un simple fichier HTML. Le test LoL a besoin de son dossier `icons/` (s'il manque, les icônes sont récupérées sur les serveurs de Riot). Devine le Champ réutilise ces icônes ; ses modes Compétence et Splash chargent les images depuis les serveurs de Riot et ont donc besoin d'internet.

Déploiement Netlify : aucune commande de build, dossier de publication = racine du dépôt.

> Tests pour s'amuser, sans aucune valeur scientifique ni médicale.
> Le test LoL et Devine le Champ ne sont pas approuvés par Riot Games. League of Legends et ses champions sont des marques de Riot Games, Inc. Icônes et textes des champions : Data Dragon de Riot Games.
> Le test South Park est un fan-test non officiel. La série et ses personnages appartiennent à Comedy Central et Paramount ; les illustrations du test sont des créations originales.
> Le test My Little Pony est un fan-test non officiel. La série et ses personnages appartiennent à Hasbro ; les illustrations du test sont des créations originales.
