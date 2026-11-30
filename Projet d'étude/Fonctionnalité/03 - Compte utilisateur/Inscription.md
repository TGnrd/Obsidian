---
type: fonctionnalite
module: Compte utilisateur
statut: a-cadrer
priorite: haute
difficulte: moyenne
tickets: [18, 39]
source: "CDC §10"
tags:
  - sentivo
  - compte
---

# Inscription

> [!abstract] Résumé
> Création de compte avec confirmation par e-mail.

## Règles de gestion

- Formulaire : nom complet, e-mail valide, mot de passe (8 caractères minimum, majuscules, minuscules, chiffres, caractères spéciaux).
- Validation côté client et côté serveur, erreurs claires par champ.
- E-mail de confirmation avec lien unique valable 24 h.
- Avant confirmation : navigation possible, gestion de compte limitée.
- Après clic sur le lien : connexion automatique.

## Points à clarifier avec le client

> [!question] À valider au cadrage
> - Lien expiré : renvoi d'un nouvel e-mail ?
> - Consentement CGU et RGPD absent du formulaire.
> - Règle de mot de passe : privilégier la longueur plutôt que la complexité imposée ?
> - « Crypté avant l'envoi » : HTTPS suffit en transport, le hachage se fait côté serveur.

## Liens

- [[Connexion]]
- [[Checkout]]
- [[Sécurité]]
- Module : [[_Index Compte]]
