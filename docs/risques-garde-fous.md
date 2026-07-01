# 7. Risques et garde-fous / Ce qui est réellement possible ou non

## 7.1 Risques principaux et garde-fous associés

| Risque | Garde-fou |
|---|---|
| Double réservation | Workflow 8 (détection de conflit) systématique + zéro automatisation d'annulation sans validation humaine |
| Perte de webhook silencieuse | Polling de sécurité toujours actif en parallèle des webhooks (jamais 100% webhook) |
| Tarif erroné poussé vers les OTA | Bornes de delta strictes (Workflow 4), validation manuelle en Phase 3, jamais de correction automatique d'une anomalie détectée |
| Panne VPS n8n | Supervision infra externe (uptime monitoring), procédure de mode dégradé manuel documentée (Phase 4) |
| Alerte non vue | Double canal (Telegram + email pour les alertes `Critical`) |
| Dérive de schéma Airtable non contrôlée (champs ajoutés à la volée) | Documentation vivante du schéma (ce dossier), revue avant toute modification de structure en production |
| Dépendance à un seul channel manager | Abstraction de normalisation dans n8n (Workflow 2/3/4) pour limiter le couplage si un changement de fournisseur est nécessaire en Phase 5 |
| RGPD | Registre de traitement, minimisation des données conservées, accès Airtable restreint par rôle, durée de conservation définie pour `Guests`/`Message Log` |
| Boucle de reprise infinie | Plafond strict de tentatives (Workflow 11), jamais de rejeu automatique d'une erreur de validation métier |
| Changement de certification/API du connecteur OTA | Veille active sur les communications du fournisseur, environnement de test si disponible avant montée de version |

## 7.2 Ce qui est réellement possible / ce qui ne l'est pas

### Ce qu'Airtable peut faire
- Stocker et relier proprement logements, réservations, clients, tâches,
  tarifs, logs.
- Servir d'interface opérationnelle quotidienne (vues, formulaires,
  automatisations internes simples).
- Déclencher des workflows n8n via `Airtable Trigger` sur changement de
  champ.
- Restituer un historique et un audit complet si la discipline
  d'idempotence est respectée.

### Ce qu'Airtable ne peut pas faire
- Se connecter nativement et légitimement à Airbnb ou Booking.com sans
  passer par une API tierce autorisée.
- Garantir une cohérence transactionnelle stricte en cas d'écritures
  concurrentes à très haute fréquence (ce n'est pas un SGBD transactionnel).
- Gérer un volume de lignes illimité sans coût ni ralentissement (les tables
  `Availability`/`Rates`/`Sync Log` peuvent devenir volumineuses — prévoir
  archivage).

### Ce que n8n peut faire
- Orchestrer des appels API programmés/événementiels, avec retries,
  transformations, logique conditionnelle complexe.
- Servir de couche d'abstraction/normalisation entre le format d'un
  fournisseur externe et le schéma interne Airtable.
- Envoyer des alertes multi-canaux, gérer des files de traitement, exécuter
  des sous-workflows réutilisables.

### Ce que n8n ne peut pas faire
- Créer un accès API à Airbnb ou Booking.com qui n'existe pas — n8n consomme
  des API, il n'en crée pas l'autorisation d'accès.
- Garantir un temps réel absolu (dépend de la fréquence de polling/webhook
  et de la disponibilité du fournisseur en amont).

### Ce que Booking.com permet selon ses API partenaires
- Une **Connectivity API** avec des permissions par type de connexion
  (contenu d'annonce, ARI, réservations), accessible uniquement aux
  **Connectivity Providers certifiés**.
- Un export/import **iCal** disponible côté extranet (Pulse), en lecture
  seule côté disponibilité, sans détail de réservation ni tarif, avec une
  latence non garantie.
- Aucun accès self-service pour un développeur ou hébergeur individuel non
  certifié. *(Étiqueté hypothèse basée sur l'état public connu du programme
  partenaire — à reconfirmer périodiquement auprès de Booking.com.)*

### Ce que Airbnb permet selon ses API partenaires
- Un programme **Software Connectivity Partners**, réservé à des éditeurs
  certifiés (PMS/channel managers), pas à des hébergeurs individuels.
- Un export/import **iCal** natif dans l'extranet hôte, mêmes limites que
  Booking.com (lecture seule, disponibilité uniquement, latence non
  garantie de quelques heures).
- Aucun accès self-service documenté pour un tiers non certifié. *(Même
  étiquette hypothèse que ci-dessus.)*

### Ce qui nécessite un connecteur tiers
- Toute lecture/écriture de réservations, tarifs ou disponibilités
  directement avec Airbnb/Booking.com (au-delà de l'iCal en lecture seule).
- Tout accès à la messagerie native des plateformes.
- Toute évolution vers un remplacement de Lodgify : le nouveau fournisseur
  doit lui-même être certifié Airbnb ET Booking.com (à vérifier au cas par
  cas, ce dossier ne recommande aucun fournisseur précis de façon ferme).

### Ce qui ne doit pas être automatisé sans validation humaine
- Le premier mois de push tarifaire automatisé (Phase 3) — validation
  manuelle systématique avant montée en confiance.
- Toute résolution de conflit de réservation détecté (Workflow 8) — le choix
  de quelle réservation honorer reste une décision humaine, jamais
  automatique.
- Toute décision de changer de channel manager (Phase 5) — jamais déclenchée
  automatiquement par un score de "stabilité", toujours une décision
  humaine sur preuve.
- Toute suppression réelle de données `Reservations`/`Guests` — préférer
  systématiquement un changement de statut à une suppression physique.
