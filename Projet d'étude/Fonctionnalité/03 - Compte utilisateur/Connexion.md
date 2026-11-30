---
type: fonctionnalite
module: Compte utilisateur
statut: a-cadrer
priorite: haute
difficulte: moyenne
tickets: [36]
source: "CDC §11"
tags:
  - sentivo
  - compte
---

# Connexion

> [!abstract] Résumé
> Authentification des utilisateurs ayant confirmé leur inscription.

## Règles de gestion

- E-mail et mot de passe.
- Erreurs : mot de passe incorrect (lien vers [[Mot de passe oublié]]), compte non confirmé (inviter à vérifier ses e-mails ou contacter le support).
- Redirection vers la page privée demandée avant la connexion.
- Option « Se souvenir de moi » ; session expirée ou déconnexion manuelle : reconnexion obligatoire.

## Points à clarifier avec le client

> [!question] À valider au cadrage
> - Préciser « mot de passe incorrect » révèle qu'un compte existe : message générique plus sûr.
> - Limitation des tentatives et verrouillage temporaire non prévus.
> - 2FA pour les clients non prévue (seulement pour les admins).

## Liens

- [[Inscription]]
- [[Mot de passe oublié]]
- [[Accès et 2FA]]
- Module : [[_Index Compte]]
