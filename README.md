# Riftbound Duo

Journal partagé pour deux joueurs. Pour saisir une partie, renseigner sa légende, la légende adverse et le résultat. Les pseudos et la version de son propre deck sont facultatifs. Dans Notes par légende, sélectionner une légende ou en ajouter une, puis modifier et enregistrer son texte libre. Une decklist accepte du texte et une capture PNG, JPEG ou WebP de 2 Mo maximum.

## Essayer sur un appareil

Décompresser l’archive puis double-cliquer sur `index.html`. Le serveur local est facultatif. Pour l’utiliser, ouvrir un terminal dans le dossier `riftbound-duo`, lancer `python3 -m http.server 8000`, puis ouvrir `http://localhost:8000`. Les données restent dans ce navigateur et sont propres à cette adresse. Si le navigateur refuse le stockage local, le bandeau indique que la démo est temporaire. Les données de démonstration ne sont pas transférées lors du passage en mode partagé.

## Activer le journal partagé

1. Créer un projet Supabase et exécuter `schema.sql` une fois dans son SQL Editor.
2. Dans Authentication, créer les deux utilisateurs, avec leur e-mail et leur mot de passe, et les marquer comme confirmés. Désactiver les inscriptions publiques si le projet est dédié à ce journal.
3. Copier les deux UUID depuis Authentication. Exécuter l’instruction `insert` donnée à la fin de `schema.sql`, en la décommentant et en remplaçant les UUID et les pseudos. Seuls les comptes présents dans cette liste peuvent consulter et ajouter des entrées.
4. Dans `config.js`, renseigner l’URL du projet et sa **clé publiable**. Ne jamais utiliser la clé secrète ou `service_role`.
5. Déposer les fichiers du dossier à la racine du dépôt GitHub. Dans Settings → Pages, choisir la branche et le dossier racine comme source. Ouvrir l’URL publiée et se connecter avec chacun des deux comptes. Créer une decklist depuis le premier et vérifier sa présence après actualisation depuis le second.

Les images sont enregistrées avec leur version de deck et chargées à l’ouverture de sa fiche. En mode partagé, les entrées sont rechargées après un ajout, au retour sur l’onglet du navigateur ou via **Actualiser**. Les notes sont modifiables depuis leur onglet. Pour corriger une partie déjà enregistrée, passer par l’administration Supabase. Une nouvelle version de deck se crée depuis Decklists et préserve les références des parties précédentes.

## Catalogue et statistiques

Le catalogue embarqué couvre Origins, Proving Grounds, Spiritforged, Unleashed, Vendetta et Radiance. Les légendes déjà présentes dans les données restent disponibles. Les deux cartes Master Yi sont distinctes et un ancien « Master Yi » sans titre reste dans sa propre catégorie.

La matrice affiche les légendes jouées en lignes et les adversaires en colonnes. Chaque cellule donne les victoires sur le nombre total de parties du matchup, nuls compris. Une partie compte uniquement dans le sens saisi. Le catalogue et la matrice ne nécessitent aucune modification du schéma de la base.

Catalogue des légendes et domaines : https://senseos.gg/guides/riftbound/all-legends/
