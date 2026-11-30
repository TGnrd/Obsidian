---
type: fonctionnalite
module: Compte utilisateur
statut: a-cadrer
priorite: haute
difficulte: moyenne
tickets: [22, 38]
source: "CDC §12"
tags:
  - sentivo
  - compte
---

# Moyens de paiement

> [!abstract] Résumé
> Gestion des cartes enregistrées pour les abonnements.

## Règles de gestion

- Ajouter une carte (nom, numéro, expiration, CVV), la supprimer, définir une carte par défaut.
- Modifications sensibles : demande du mot de passe actuel.
- Données stockées et traitées de façon conforme PCI-DSS.

## Points à clarifier avec le client

> [!question] À valider au cadrage
> - Ne stocker aucune donnée carte : utiliser des jetons fournis par Stripe ou PayPal.
> - Carte expirée avant un renouvellement : notification ?

## Liens

- [[Checkout]]
- [[Gestion des abonnements]]
- [[Sécurité]]
- Module : [[_Index Compte]]
