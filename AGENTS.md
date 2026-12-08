# Règles obligatoires — Mon Univers TV

Lire intégralement `ARCHITECTURE-CENTRALE.md` et `REGLE-GENERALE-MON-UNIVERS.md` avant toute intervention.

Mon Univers TV est l'un des sept outils fonctionnels pilotés par Mon Univers. Son slug central est `mon-univers-tv`. Il ne possède aucun projet Supabase, compte, stockage métier, sauvegarde ou session autonome.

- Projet Supabase unique : `lsvfgknxxbhpsgptfxwt`.
- Registre et autorisations centraux : `managed_apps`, `app_access`, scopes minimaux.
- Fichiers personnels : bucket privé unique `mon-univers`, préfixe utilisateur/application, via `app-storage`.
- Bibliothèque, favoris, dossiers et préférences : services centraux `app-records` et `app-preferences`.
- Recherche catalogue et vidéo : fonctions centrales authentifiées ; secrets fournisseurs côté serveur.
- IndexedDB et localStorage ne peuvent servir que de cache temporaire/reconstructible, jamais de stockage métier.
- Ne pas supprimer l'ancien projet TV avant d'avoir migré les fonctions utiles, remplacé tous les appels clients et testé le nouveau parcours.
- GitHub + Cloudflare uniquement. Pas de Vercel ni Netlify.
- AFCC Céramique est hors périmètre absolu.
