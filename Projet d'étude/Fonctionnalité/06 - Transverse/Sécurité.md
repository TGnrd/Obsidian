---
type: fonctionnalite
module: Transverse
statut: a-cadrer
priorite: haute
difficulte: elevee
tickets: [36, 38, 46, 48]
source: "CDC §17"
tags:
  - sentivo
  - transverse
---

# Sécurité

> [!abstract] Résumé
> Exigences de sécurité applicables à toute la plateforme.

## Règles de gestion

- Chiffrement des données utilisateur, en particulier le paiement.
- Gestion de sessions sécurisée (authentification, autorisation).
- Protection contre injection SQL, XSS et CSRF.
- Certificats SSL pour toutes les communications.
- Tests de sécurité réguliers avant et après livraison.
- Conformité PCI-DSS pour le paiement, sauvegarde et plan de reprise (ticket 48).

## Points à clarifier avec le client

> [!question] À valider au cadrage
> - RGPD : registre, durées de conservation, droits des personnes. Le CDC n'en parle pas explicitement, les modalités du projet l'exigent.
> - Détection de fraude (ticket 46) : déléguée au prestataire de paiement ?

## Liens

- [[Checkout]]
- [[Moyens de paiement]]
- [[Connexion]]
- [[Accès et 2FA]]
- Module : [[_Index Transverse]]
