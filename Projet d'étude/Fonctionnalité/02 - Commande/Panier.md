---
type: fonctionnalite
module: Commande
statut: a-cadrer
priorite: haute
difficulte: moyenne
tickets: [15, 16]
source: "CDC §8"
tags:
  - sentivo
  - commande
---

# Panier

> [!abstract] Résumé
> Récapitulatif des services ajoutés, avec durée, quantité et total en temps réel.

## Règles de gestion

- Pour chaque service : nom, durée d'abonnement (menu déroulant), quantité (si facturé par utilisateur ou appareil), prix unitaire et total.
- Modification de la quantité et suppression directement depuis le panier.
- Total recalculé à chaque changement, taxes comprises (promotions prises en compte si elles existent).
- Accessible aux utilisateurs connectés ou non, avec un rappel pour se connecter ou créer un compte.
- CTA « Passer à la caisse » ; poursuite possible en invité.
- Service devenu indisponible : mention « Indisponible », total ajusté, retrait ou remplacement obligatoire avant paiement.

## Points à clarifier avec le client

> [!question] À valider au cadrage
> - Persistance du panier d'un visiteur non connecté, et fusion avec le panier du compte à la connexion.
> - Calcul des taxes : TVA selon le pays, autoliquidation B2B intracommunautaire ? Clientèle internationale.
> - Les promotions sont renvoyées en [[Promotions et codes de réduction]] : le total n'en tient pas compte en V1.

## Liens

- Précédent : [[Page produit SaaS]]
- Suivant : [[Checkout]]
- Module : [[_Index Commande]]
