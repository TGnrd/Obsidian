---
type: fonctionnalite
module: Backoffice
statut: a-cadrer
priorite: haute
difficulte: elevee
tickets: [27, 43, 44, 45, 50, 53]
source: "CDC §15"
tags:
  - sentivo
  - backoffice
---

# Gestion des produits

> [!abstract] Résumé
> CRUD des services SaaS et des catégories dans le backoffice.

## Règles de gestion

- Liste en tableau triable par colonne, avec sélection multiple et suppression groupée.
- Page de détail, de création et de modification (nom, description, catégorie, prix, durée d'abonnement…).
- Suppression avec confirmation.
- Gestion des catégories (ticket 50), statut de disponibilité, alerte sur les services indisponibles (ticket 45).
- Versionnement des mises à jour de services (ticket 44).
- Pagination paramétrable : nombre d'éléments par page (voir [[Pagination]]).

## Points à clarifier avec le client

> [!question] À valider au cadrage
> - Le CDC parle de « quantité disponible » alors que le SaaS n'a pas de stock : remplacer par un statut de disponibilité ?
> - Suppression d'un produit déjà commandé : archivage plutôt que suppression physique.
> - Modélisation des prix multiples (mensuel, annuel, par utilisateur, par appareil).

## Liens

- [[Page produit SaaS]]
- [[Page catégorie]]
- [[Personnalisation de l'accueil]]
- [[Accès et 2FA]]
- Module : [[_Index Backoffice]]
