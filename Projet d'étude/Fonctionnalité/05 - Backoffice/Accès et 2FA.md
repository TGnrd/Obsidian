---
type: fonctionnalite
module: Backoffice
statut: a-cadrer
priorite: haute
difficulte: moyenne
tickets: [26, 37]
source: "CDC §15"
tags:
  - sentivo
  - backoffice
---

# Accès et 2FA

> [!abstract] Résumé
> Accès au backoffice réservé aux administrateurs avec authentification forte.

## Règles de gestion

- Accès uniquement pour les administrateurs autorisés.
- Authentification à deux facteurs obligatoire.
- Backoffice uniquement en anglais (voir [[i18n et RTL]]).

## Points à clarifier avec le client

> [!question] À valider au cadrage
> - Rôles distincts (admin, support, marketing) ou un seul profil ?
> - Journal d'audit des actions sensibles non prévu.
> - Méthode de 2FA : application TOTP, SMS, clé matérielle ?

## Liens

- [[Sécurité]]
- [[Connexion]]
- [[Gestion des produits]]
- Module : [[_Index Backoffice]]
