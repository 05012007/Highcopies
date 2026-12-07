# HIGHCOPIES

### Boutique de vêtements en ligne

HIGHCOPIES est une boutique en ligne spécialisée dans la vente de vêtements et de mode streetwear, avec une administration sécurisée pour gérer les produits et les commandes.

## Fonctionnalités

### Côté client
- Présentation des produits par catégorie
- Affichage des prix et du stock
- Photos des produits
- Commande directe sur le site (nom, téléphone, adresse, taille, quantité)
- Numéro de commande remis au client
- Interface adaptée aux téléphones et ordinateurs
- Navigation simple et rapide

### Côté administration
- Connexion sécurisée par identifiant et mot de passe
- Liste des commandes avec recherche et filtre par statut
- Changement du statut des commandes (nouvelle, confirmée, expédiée, livrée, annulée)
- Ajout, modification, masquage et suppression des produits
- Envoi des photos des produits
- Suivi du stock et du chiffre d'affaires
- Changement du mot de passe

## Règles de fonctionnement

- Le client renseigne son nom, son téléphone, son adresse, la taille et la quantité
- Le prix total est calculé par le serveur
- Maximum 20 articles par commande et 10 commandes par heure pour un même visiteur
- Le stock diminue à chaque commande et revient si la commande est annulée
- Une commande annulée ne peut pas être rouverte
- Supprimer un produit ne supprime pas les commandes déjà passées
- Images acceptées : PNG, JPG, WEBP (2 Mo maximum)

## Sécurité

- Mot de passe chiffré (scrypt)
- Session par cookie sécurisé, expiration au bout de 8 heures
- Protection contre les attaques CSRF
- Blocage 15 minutes après 5 échecs de connexion
- Vérification de toutes les données côté serveur
- Les dossiers `data/` et `uploads/` ne sont jamais publiés sur GitHub

## Technologies utilisées

- HTML5
- CSS3
- JavaScript
- Node.js
- GitHub (code source)

## Installation

```bash
ADMIN_USER=monnom ADMIN_PASSWORD='UnMotDePasseLong123' node server.js
```

- Boutique : http://localhost:3000
- Administration : http://localhost:3000/admin

## Publication

Site hébergé sur un hébergeur Node.js (Render, Railway, Fly.io ou VPS) avec HTTPS.
Variables à définir : `ADMIN_USER`, `ADMIN_PASSWORD`, `COOKIE_SECURE=1`, `TRUST_PROXY=1`.
Sauvegarde régulière des dossiers `data/` et `uploads/`.

## Contact

HIGHCOPIES
Commandes via le site.

© 2026 HIGHCOPIES
