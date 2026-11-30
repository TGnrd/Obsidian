---
type: fonctionnalite
module: Catalogue
statut: a-cadrer
priorite: haute
difficulte: elevee
tickets: [9, 10, 12]
source: "CDC §7"
tags:
  - sentivo
  - catalogue
---

# Recherche et filtres

> [!abstract] Résumé
> Recherche avancée par facettes avec tri, accessible depuis l'en-tête.

## Règles de gestion

- Facettes : titre, description, caractéristiques techniques, prix min/max, catégories, « uniquement services disponibles ».
- Priorité de correspondance (titre et description) : exacte, un caractère de différence, commence par, contient.
- Tri ascendant ou descendant par prix, nouveauté, disponibilité.
- Facettes et tris basés sur les propriétés des services définies dans le backoffice, mises à jour en temps réel.
- Résultats en moins de 100 ms, y compris pendant des modifications du backoffice.

## Points à clarifier avec le client

> [!question] À valider au cadrage
> - Ordre des règles discutable : « commence par » semble plus pertinent qu'« un caractère de différence ».
> - 100 ms mesurés où (serveur, réseau compris) et sur quel volume de produits ? Impact sur le choix technique (moteur de recherche dédié ou non).
> - Le prix filtré dépend du modèle tarifaire : sur quelle base comparer mensuel et annuel ?

## Liens

- [[Page catégorie]]
- [[Page produit SaaS]]
- [[Gestion des produits]]
- [[Performance]]
- [[Pagination]]
- Module : [[_Index Catalogue]]
