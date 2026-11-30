---
type: index
tags:
  - sentivo
  - index
---

# Sentivo : fonctionnalités de la plateforme

Liste des fonctionnalités issue du cahier des charges v1.0 (plateforme e-commerce de solutions de sécurité SaaS : SOC, EDR, XDR). Chaque note reprend les règles du CDC, les tickets du backlog et les points à clarifier.

## Modules

- [[_Index Catalogue|Catalogue]] : Pages publiques de découverte des services SaaS. (4 notes)
- [[_Index Commande|Commande]] : Parcours d'achat : panier, checkout, confirmation. (3 notes)
- [[_Index Compte|Compte utilisateur]] : Inscription, connexion et gestion du compte client. (8 notes)
- [[_Index Support|Support]] : Contact et assistance via formulaire et chatbot. (2 notes)
- [[_Index Backoffice|Backoffice]] : Outil d'administration réservé à l'équipe Sentivo. (5 notes)
- [[_Index Transverse|Transverse]] : Exigences communes à toutes les interfaces. (7 notes)
- [[_Index V2|Hors périmètre V1]] : Fonctionnalités du CDC écartées ou reportées (à valider au cadrage). (4 notes)

## Légende des propriétés

| Propriété | Valeurs |
|---|---|
| `statut` | `a-cadrer` (défaut, avant la réunion de cadrage), `V1`, `V2`, `hors-perimetre` |
| `priorite` | `haute`, `moyenne`, `basse` |
| `difficulte` | reprend le backlog du CDC : `faible`, `moyenne`, `elevee` |
| `tickets` | numéros du backlog du CDC (§16) |
| `source` | section du cahier des charges |

> [!tip] Après le cadrage
> Passer le `statut` de chaque note à `V1`, `V2` ou `hors-perimetre` selon le périmètre validé avec le client.

## Vues dynamiques (plugin Dataview)

```dataview
TABLE module, statut, priorite, difficulte, tickets
FROM #sentivo
WHERE type = "fonctionnalite"
SORT module ASC, priorite ASC
```

```dataview
LIST
FROM #sentivo
WHERE type = "fonctionnalite" AND statut = "a-cadrer"
SORT module ASC
```
