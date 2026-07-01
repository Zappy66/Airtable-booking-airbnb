# 5. Plan de migration par phases

Règle transverse à toutes les phases : **on ne retire jamais un connecteur
certifié (Lodgify aujourd'hui) tant que son remplaçant n'a pas été validé en
double-run réel**. Chaque phase a un rollback explicite pour ne jamais rester
bloqué.

---

## Phase 0 — Audit

**Objectif** : cartographier précisément l'existant avant de toucher à quoi
que ce soit.

**Prérequis** : accès admin au compte Lodgify, accès aux extranets
Airbnb/Booking.com.

**Tâches** :
- Lister tous les logements actifs (Properties/Units), avec leurs IDs
  Airbnb/Booking.com visibles.
- Vérifier le plan d'abonnement Lodgify et son périmètre API (endpoints
  disponibles, quotas, webhooks disponibles ou non).
- Identifier le volume mensuel de réservations (dimensionne la fréquence de
  polling n8n).
- Recenser les automatisations déjà existantes (emails automatiques, règles
  de tarification dans Lodgify) pour ne rien perdre à la migration.
- Vérifier les CGU Airbnb/Booking.com applicables (rien à casser côté
  conformité).

**Critères de validation** : document d'inventaire complet (logements,
volumétrie, périmètre API réel) partagé et validé.

**Risques** : sous-estimer le périmètre réel de l'API Lodgify (fonctionnalité
supposée disponible mais en fait payante/absente).

**Rollback** : aucune action technique engagée, phase sans risque.

---

## Phase 1 — Airtable back-office seulement

**Objectif** : Airtable devient un miroir en lecture, sans aucune écriture
vers Lodgify/OTA. Zéro risque opérationnel.

**Prérequis** : Phase 0 validée, base Airtable créée avec le schéma complet
(`docs/airtable-blueprint.md`), instance n8n opérationnelle.

**Tâches** :
- Créer les 12 tables Airtable avec champs et relations.
- Développer et tester le Workflow 1 (import initial) en environnement de
  test/sandbox si possible, sinon directement en lecture sur les données
  réelles (aucune écriture externe).
- Créer manuellement quelques vues opérationnelles de base.

**Critères de validation** : la base Airtable reflète fidèlement (au moins)
tous les logements existants, sans doublon, sans donnée manquante critique.

**Risques** : erreurs de mapping (adresses, capacités) si les données
Lodgify sont elles-mêmes incohérentes — corriger la source avant de
répliquer.

**Rollback** : supprimer/vider la base Airtable, aucun impact sur Lodgify.

---

## Phase 2 — Lecture seule OTA (via Lodgify)

**Objectif** : Airtable reçoit en continu les réservations, disponibilités et
tarifs depuis Lodgify — toujours en lecture seule, aucune écriture externe.

**Prérequis** : Phase 1 validée, Workflows 2 et 3 développés et testés.

**Tâches** :
- Activer le polling programmé (réservations, disponibilité).
- Activer les webhooks Lodgify si le plan les permet.
- Mettre en place le Workflow 7 (remontée d'erreurs) et 9 (logs) dès cette
  phase — la supervision doit précéder toute automatisation plus poussée.
- Faire tourner en parallèle de Lodgify pendant au moins 2 à 4 semaines pour
  comparer manuellement la cohérence des données (spot-check).

**Critères de validation** : sur un échantillon représentatif de réservations
(ex. 100% pendant 2 semaines), 0 divergence non expliquée entre Lodgify et
Airtable ; latence de synchro mesurée et documentée (ex. < 15 min en
moyenne).

**Risques** : quotas API Lodgify dépassés si le polling est trop fréquent ;
webhooks manqués silencieusement sans le filet de sécurité du polling —
**toujours garder le polling actif même si les webhooks fonctionnent**
(le webhook est une optimisation de latence, pas la seule source de vérité).

**Rollback** : désactiver les workflows n8n de lecture ; aucun impact sur
Lodgify ni sur les OTA, Airtable redevient simplement obsolète mais inoffensif.

---

## Phase 3 — Synchronisations partielles

**Objectif** : introduire des écritures **encadrées** — ménage, statuts
internes, et tarifs/disponibilité *proposés* mais validés par un humain (ou
par des garde-fous stricts) avant tout push vers Lodgify.

**Prérequis** : Phase 2 stable depuis au moins 4 semaines sans incident
majeur ; Workflows 4, 5, 6, 8, 10, 11 développés.

**Tâches** :
- Activer la création automatique de tâches ménage (Workflow 5) — impact
  purement interne, faible risque.
- Activer la gestion des annulations (Workflow 6).
- Activer la détection de conflits (Workflow 8) — lecture seule sur les
  réservations, alerte uniquement.
- Activer le push de tarifs (Workflow 4) en mode **validation manuelle
  obligatoire** au départ (chaque ligne "À pousser" est revue par vous avant
  déclenchement), puis passage progressif à l'automatisation avec garde-fous
  stricts (bornes de delta) une fois la confiance établie.
- Mettre en place la reprise sur erreur (Workflow 11).

**Critères de validation** : aucune double réservation générée par le
système sur toute la durée de la phase ; les pushs tarifaires automatisés
(une fois activés) ne produisent aucun écart anormal détecté a posteriori.

**Risques** : sur-automatiser trop vite le push tarifaire avant d'avoir
confiance dans les garde-fous ; volume de validations manuelles devenant
ingérable si mal dimensionné (prévoir un seuil clair de bascule vers
l'automatisation encadrée).

**Rollback** : repasser le Workflow 4 en lecture seule (désactivation du
déclencheur d'écriture) sans toucher au reste ; les autres workflows de cette
phase sont indépendants et peuvent être désactivés individuellement.

---

## Phase 4 — Bascule opérationnelle encadrée

**Objectif** : Airtable + n8n pilotent le quotidien opérationnel réel
(ménage, alertes, tarification, suivi client) ; Lodgify reste néanmoins la
passerelle OTA de fait, toujours actif et supervisé.

**Prérequis** : Phase 3 stable sur au moins un cycle de réservation complet
(idéalement une haute saison), aucune alerte `Critical` non résolue en
suspens de manière chronique.

**Tâches** :
- Basculer les équipes (ménage, accueil) sur les vues Airtable comme source
  d'information quotidienne principale.
- Automatiser entièrement le push tarifaire dans les bornes validées en
  Phase 3.
- Mettre en place un tableau de bord de supervision (vue `Errors/Alerts`
  critiques + `Sync Log` échecs) consulté quotidiennement.
- Documenter une procédure de "mode dégradé manuel" (que faire si n8n ou
  Lodgify tombe en panne) — saisie manuelle directement dans Lodgify comme
  filet de sécurité ultime.

**Critères de validation** : zéro incident client (double réservation, tarif
erroné publié) sur la durée de la phase ; temps de détection d'une anomalie
< 30 minutes en pratique (mesuré, pas supposé).

**Risques** : dépendance opérationnelle forte à n8n/Airtable — une panne VPS
impacte directement l'exploitation ; prévoir une supervision de l'infra
elle-même (uptime du VPS, de n8n).

**Rollback** : reprendre la gestion quotidienne directement dans Lodgify (les
équipes doivent rester formées à cette alternative tant que la Phase 5 n'est
pas engagée) ; désactiver les écritures automatiques n8n sans perdre
l'historique Airtable.

---

## Phase 5 — Retrait de Lodgify (si et seulement si la stack est stable)

**Objectif** : retirer Lodgify **uniquement** si un remplaçant certifié
Airbnb + Booking.com a été choisi, intégré et validé en double-run — ou si
la décision est prise d'accepter une connectivité réduite (iCal seul) en
connaissance de cause.

**Prérequis explicite et bloquant** : un connecteur de remplacement
**certifié** doit être en place et avoir tourné en parallèle de Lodgify
pendant au moins un cycle de réservation complet, avec 0 divergence non
expliquée. Sans cette condition, cette phase **ne doit pas être engagée** —
ce n'est pas une option de confort, c'est un garde-fou dur.

**Tâches** (si le prérequis est rempli) :
- Migrer les mappings `Listings` (sys_external_id) vers le nouveau
  connecteur.
- Adapter les Workflows 1 à 4 aux endpoints du nouveau fournisseur (la
  couche de normalisation dans n8n limite l'impact si elle a été bien conçue
  dès la Phase 2).
- Désactiver progressivement Lodgify canal par canal (jamais d'un coup sur
  l'ensemble du portefeuille).
- Conserver l'abonnement Lodgify actif en lecture seule pendant une période
  tampon (ex. 1 mois) en cas de besoin de rollback d'urgence.

**Critères de validation** : un cycle complet de réservations traité
uniquement par le nouveau connecteur sans incident, sur l'ensemble du
portefeuille.

**Risques** : ce point est le plus sensible du dossier. Un changement de
connecteur OTA implique une recertification, une période de double
connectivité potentiellement complexe côté Airbnb/Booking.com (risque de
conflit si les deux connecteurs sont actifs simultanément sur le même
listing), et un risque réel de découvrir tardivement une limitation non
documentée du nouveau fournisseur.

**Rollback** : réactiver pleinement Lodgify (resté en lecture seule pendant
la période tampon), désactiver le nouveau connecteur.
