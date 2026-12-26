# kouzinti-auth

Page publique de réinitialisation du mot de passe **Kouzinti** (كوزينتي), hébergée sur GitHub Pages.

- Reçoit les liens email Supabase Auth (`type=recovery`), affiche le formulaire
  « Nouveau mot de passe » (français / arabe) et appelle `PUT /auth/v1/user`
  avec le jeton de récupération et la clé *publishable* publique du projet.
- Gère aussi les liens de confirmation d'email (`type=signup`) par un message.
- Aucune dépendance, aucun build : un seul `index.html`.
- Le jeton est retiré de l'URL dès le chargement et n'est jamais journalisé.

Configuration Supabase requise (dashboard → Authentication → URL Configuration) :

- **Site URL** : `https://hbloook.github.io/kouzinti-auth/`
- **Redirect URLs** : `https://hbloook.github.io/kouzinti-auth/` et
  `https://hbloook.github.io/kouzinti-auth/**`
