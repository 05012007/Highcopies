# Highcopies — boutique + administration

Aucune dépendance : il suffit de Node.js 16 ou plus.

## Démarrer
    ADMIN_USER=monnom ADMIN_PASSWORD='UnMotDePasseLong123' node server.js
Sous Windows (PowerShell) :
    $env:ADMIN_USER="monnom"; $env:ADMIN_PASSWORD="UnMotDePasseLong123"; node server.js

- Boutique : http://localhost:3000
- Administration : http://localhost:3000/admin

Sans ADMIN_PASSWORD, un mot de passe aléatoire est affiché dans la console au premier lancement.
Ces variables ne servent qu'à la création du compte (premier lancement). Ensuite, changez le mot de passe dans Admin > Compte.

## Mise en ligne (important)
- Placez le site derrière HTTPS (Nginx, Caddy, Cloudflare, ou un hébergeur Node.js) et lancez avec COOKIE_SECURE=1.
- Derrière un proxy, ajoutez TRUST_PROXY=1 pour que la limitation de tentatives utilise la vraie IP.
- Sauvegardez régulièrement le dossier `data/` (commandes, produits) et `uploads/` (images).

## Sécurité incluse
Mot de passe haché (scrypt), session par cookie HttpOnly + SameSite=Strict, jeton CSRF, blocage après 5 échecs de connexion
(15 min), limite de commandes par IP, validation de toutes les entrées côté serveur, images vérifiées (PNG/JPG/WEBP),
en-têtes CSP/anti-clickjacking, aucune donnée admin accessible sans session.
