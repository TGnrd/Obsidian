---
type: fonctionnalite
module: Catalogue
statut: a-cadrer
priorite: haute
difficulte: moyenne
tickets: [50, 11]
source: "CDC §5"
tags:
  - sentivo
  - catalogue
---

# Page catégorie

> [!abstract] Résumé
> Point d'accès au catalogue d'une catégorie (EDR, XDR, SOC) avec la liste de ses services.

## Règles de gestion

- Image principale de la catégorie avec nom en surimpression, puis description.
- Produits en liste verticale sur mobile, en grille sur desktop.
- Pour chaque produit : nom, prix, mention « Stock épuisé » (grisé) si indisponible.
- Tri : produits prioritaires (ordre du backoffice), puis produits non priorisés, puis produits épuisés.
- Liste paginée (voir [[Pagination]]).

## Points à clarifier avec le client

> [!question] À valider au cadrage
> - « Stock épuisé » n'a pas de sens pour du SaaS (la page produit parle de « Service momentanément indisponible ») : harmoniser le vocabulaire.
> - Quel prix afficher dans la liste quand il existe plusieurs modèles (mensuel, annuel, par utilisateur) ?

## Liens

- [[Page d'accueil]]
- [[Page produit SaaS]]
- [[Gestion des produits]]
- [[Pagination]]
- Module : [[_Index Catalogue]]
