---
type: fonctionnalite
module: Commande
statut: a-cadrer
priorite: haute
difficulte: elevee
tickets: [17, 30]
source: "CDC §9"
tags:
  - sentivo
  - commande
---

# Checkout

> [!abstract] Résumé
> Tunnel de commande en plusieurs étapes : identification, adresse, paiement.

## Règles de gestion

- Étape 1 : connexion, inscription rapide ou poursuite en invité.
- Étape 2 : adresse de facturation (prénom, nom, adresse 1 et 2, ville, région, code postal, pays, mobile), nouvelle ou enregistrée.
- Étape 3 : paiement (nom sur la carte, numéro, expiration, CVV), nouvelle carte ou carte enregistrée, via un prestataire sécurisé (Stripe ou PayPal).
- Étape 4 : [[Confirmation]].

## Points à clarifier avec le client

> [!question] À valider au cadrage
> - Les champs carte sont décrits comme un formulaire à saisir : en pratique ils doivent être hébergés par le prestataire de paiement (PCI-DSS). Le CVV ne doit jamais être stocké.
> - Mode invité : le CDC dit qu'il devra créer un compte « plus tard » pour gérer ses abonnements, ce qui est contradictoire avec des abonnements récurrents.
> - Pas de champs B2B (raison sociale, numéro de TVA) alors que les clients sont des entreprises.
> - Authentification forte des paiements (3-D Secure) et gestion des échecs non évoquées.
> - « Livraison » n'a pas de sens pour du SaaS : adresse de facturation uniquement.

## Liens

- Précédent : [[Panier]]
- Suivant : [[Confirmation]]
- [[Moyens de paiement]]
- [[Carnet d'adresses]]
- [[Sécurité]]
- Module : [[_Index Commande]]
