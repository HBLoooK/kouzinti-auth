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

## Durcissement 2026-12-27 (audit sécurité, finding L3)

- **Fragment uniquement** : les jetons/`type` ne sont lus que dans le fragment
  (`#...`) de l'URL. La query string (`?...`) est entièrement ignorée pour les
  jetons (elle fuit dans les logs/historique, et un `?access_token=` fabriqué ne
  peut plus écraser ni remplacer le vrai fragment Supabase).
- **URL nettoyée avant analyse** : le fragment est capturé, puis fragment et
  query string sont retirés via `history.replaceState` *avant* tout parsing.
- **Fragment malformé** (ex. `%` invalide) : `try/catch` autour du décodage,
  page d'erreur honnête FR/AR (« Lien illisible »), jamais de page blanche ni
  de jeton laissé dans la barre d'adresse.
- **CSP** (meta) : `default-src 'none'; script-src 'unsafe-inline';
  style-src 'unsafe-inline'; connect-src https://qbtqdobyhlegnepoilqg.supabase.co;
  base-uri 'none'; form-action 'none'`. `style-src 'unsafe-inline'` est requis
  par le `<style>` inline de cette page monofichier (zéro ressource externe).
  `frame-ancestors` est ignoré dans une CSP meta (directive header uniquement)
  et GitHub Pages ne permet pas d'en-têtes personnalisés : protection
  anti-clickjacking non disponible sur cet hébergement.
  `referrer: no-referrer` conservé.
- **Logout après usage** : après un reset réussi (et après vérification d'une
  confirmation), appel best-effort `POST /auth/v1/logout?scope=local` avec le
  jeton du lien email, pour révoquer cette session ponctuelle sans déconnecter
  l'application ni les autres sessions. Un échec du logout ne bloque jamais
  l'écran de succès (le mot de passe est déjà défini ; le jeton expire seul).
- **Confirmation email vérifiée** : un fragment `type=signup`/`email` seul ne
  prouve rien (fabricable). La page affiche « Vérification en cours… », appelle
  `GET /auth/v1/user` et n'affiche « Email confirmé ✓ » que si le serveur
  renvoie `email_confirmed_at`/`confirmed_at`. Sinon messages honnêtes FR/AR :
  pas encore confirmé / vérification impossible. `type=email_change`, non
  distinguable côté client d'un changement en attente, affiche « Lien reçu ».

Vérification locale (2026-12-27, fragments factices, fetch/DOM stubés, aucun
appel réseau) : 25/25 tests — recovery valide, `%` malformé, jeton en query
seule ignoré, query+fragment → le fragment gagne, logout `scope=local` après
succès (échec sans impact), confirmation vérifiée/non confirmée/invalide,
CSP/no-referrer/zéro ressource externe/`textContent` uniquement.

## État de déploiement

**Non déployé au 2026-12-27** : le correctif ci-dessus est dans la source
`auth-page/` du workspace, mais aucun identifiant de push GitHub n'est
disponible dans cet environnement (`gh` non authentifié, pas de clone avec
credentials, pas de `~/.git-credentials`). La page en ligne
https://hbloook.github.io/kouzinti-auth/ sert donc encore l'ancienne version.

Étape de déploiement (compte HBLoooK, dépôt public `HBLoooK/kouzinti-auth`,
branche `main`, fichiers à la racine) : remplacer `index.html` et `README.md`
à la racine du dépôt par ceux de `auth-page/`, commit + push sur `main`
(ou upload via l'interface web GitHub), attendre la publication GitHub Pages,
puis vérifier que la page en ligne contient `parseFragment` et la meta CSP.
