# Architecture centrale — Mon Univers TV

## Rôle

Mon Univers TV est le troisième des sept outils de l'écosystème. Il fournit l'interface média (catalogue, films, séries, playlists, préférences TV et bibliothèque personnelle) ; Mon Univers reste le seul propriétaire de l'identité, des autorisations, des données et des fichiers.

## Cible

- Slug : `mon-univers-tv`.
- Projet Supabase : `lsvfgknxxbhpsgptfxwt` uniquement.
- Authentification : session émise par Mon Univers et autorisation `app_access`.
- Métadonnées, listes, favoris, dossiers et préférences : services centraux `app-records` et `app-preferences`.
- Fichiers vidéo appartenant à l'utilisateur : bucket privé `mon-univers`, chemin `<user_id>/mon-univers-tv/...`, opérations via `app-storage`.
- Recherche TMDB, YouTube et autres fournisseurs : Edge Functions centrales authentifiées, secrets conservés côté serveur et API officielles uniquement.
- Aucun stockage local persistant de fichiers ou de données métier. Un cache temporaire est possible s'il est reconstructible et ne devient jamais la source de vérité.

## État constaté le 8 décembre 2026

L'interface actuelle `index.html` utilise encore le projet Supabase autonome `rewjojndpvhabidkjbsj`. Ce projet contient les tables `profiles`, `library_items`, `library_folders`, `user_platforms`, `user_preferences`, `collections`, `collection_items` et `personal_videos`, toutes sans données selon l'inventaire réalisé. Le projet compte zéro utilisateur Auth, zéro objet Storage et un bucket privé `personal-videos` vide.

Deux fonctions Edge autonomes existent (`movie-search` et `video-search`). Elles sont actuellement configurées sans vérification JWT et avec CORS générique ; elles ne doivent pas être recopiées telles quelles en production centrale. Les clés TMDB et YouTube doivent rester dans les secrets du projet central et les fonctions centrales devront authentifier l'utilisateur et limiter les origines officielles.

Le code de l'interface contient une connexion mot de passe directe, un stockage IndexedDB des vidéos personnelles, des préférences et bibliothèques dans localStorage, ainsi que des appels directs aux fonctions du projet TV. Ces mécanismes sont des dépendances à remplacer avant de désactiver le projet autonome.

## Plan de raccordement

1. Enregistrer `mon-univers-tv` dans le registre central et attribuer uniquement les scopes nécessaires.
2. Adapter l'ouverture depuis Mon Univers pour transmettre la session centrale et confirmer un état applicatif « prêt ».
3. Déplacer les fonctions de recherche vers Mon Univers, sécuriser JWT/CORS et vérifier la disponibilité des secrets fournisseurs.
4. Remplacer les appels directs Supabase TV par les services centraux.
5. Remplacer les écritures métier IndexedDB/localStorage par `app-records`, `app-preferences` et `app-storage`. N'autoriser qu'un cache temporaire reconstructible.
6. Tester connexion, lecture/écriture, upload, lecture vidéo, suppression, permissions et expiration de session.
7. Vérifier qu'aucun appel ne vise l'ancien projet, puis seulement désactiver et supprimer ses ressources vides.

## Performance

Conserver l'interface statique si elle répond aux besoins : ne pas ajouter un framework lourd sans gain mesuré. Charger les modules à la demande, paralléliser les requêtes indépendantes, limiter les appels de démarrage, compresser les médias d'interface et utiliser des caches HTTP versionnés uniquement pour les ressources statiques publiques. Ne jamais mettre en cache une réponse privée ou un jeton.
