# LUMENS 7 — règles du projet

## Sauvegarde du joueur : ne jamais la casser

Le jeu (`lumens7.html`, copié en `index.html` dans le dépôt kevbeud-gif/Lumens7) garde la progression du joueur dans le `localStorage` du navigateur du casque. Toute modification future du jeu doit la préserver :

- Ne jamais renommer, vider ni supprimer les clés `glouton.settings` (réglages), `glouton.scores` (tableau des scores) et `lumens7.progress` (progression : tutoriel terminé, etc.).
- Lecture toujours par fusion avec des valeurs par défaut (`Object.assign(défauts, sauvegarde)`) : un nouveau champ reçoit une valeur par défaut, un ancien champ est conservé tel quel.
- Ne jamais changer le sens ni le format d'un champ existant. Pour un changement de format, ajouter un nouveau champ et migrer l'ancien sans l'effacer.
- Le site doit rester à la même adresse (https://kevbeud-gif.github.io/Lumens7/) : la sauvegarde est liée à l'adresse.
