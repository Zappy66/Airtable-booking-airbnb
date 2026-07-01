# 6, 9, 10. Checklist opérationnelle & mode opératoire

## 6. Checklist d'implémentation manuelle

### Comptes à créer / vérifier
- [ ] Compte Airtable (plan vérifiant les limites de lignes/automations
      nécessaires à votre volumétrie — à contrôler selon le nombre
      d'unités × 365 jours pour `Availability`/`Rates`).
- [ ] Instance n8n déjà en place sur VPS — vérifier version à jour, accès
      HTTPS, webhook endpoint public accessible depuis l'extérieur.
- [ ] Compte Telegram + bot dédié (via @BotFather) pour les alertes.
- [ ] Accès admin au compte Lodgify existant.

### Clés API / accès à récupérer
- [ ] Clé API Lodgify (vérifier dans les paramètres du compte si le plan
      souscrit inclut l'accès API v2 — **hypothèse à valider**, certains
      plans Lodgify réservent l'API aux offres supérieures).
- [ ] Vérifier si des webhooks Lodgify sont disponibles pour votre plan
      (événements réservation créée/modifiée/annulée).
- [ ] URL(s) iCal export Airbnb (extranet hôte → Calendrier → Exporter le
      calendrier) pour chaque logement, à titre de source redondante en
      lecture seule.
- [ ] URL(s) iCal export Booking.com (extranet Pulse → Calendrier →
      Synchronisation calendrier) pour chaque logement, même usage.
- [ ] Clé API Airtable (Personal Access Token, scindé par base si possible,
      permissions minimales nécessaires).
- [ ] Token du bot Telegram + ID du chat/canal de destination.

### Bases et structures à créer
- [ ] Base Airtable dédiée (workspace séparé), avec les 12 tables du
      blueprint (`docs/airtable-blueprint.md`).
- [ ] Vues opérationnelles de base : arrivées du jour, départs du jour,
      ménages à faire, alertes critiques non résolues.
- [ ] Table de configuration technique minimale (ex. un enregistrement
      stockant `last_sync_timestamp` par workflow, si vous ne gérez pas ça
      via une variable n8n).

### Automatisations à activer (dans l'ordre)
- [ ] Workflow 1 – Import initial (une fois).
- [ ] Workflow 2 – Sync réservations (lecture).
- [ ] Workflow 3 – Sync disponibilités.
- [ ] Workflow 7 – Remontée des erreurs (avant tout le reste de la Phase 3).
- [ ] Workflow 9 – Logs d'exécution.
- [ ] Workflow 10 – Alertes Telegram/Email.
- [ ] Workflow 5 – Création tâches ménage.
- [ ] Workflow 6 – Gestion des annulations.
- [ ] Workflow 8 – Détection de conflits.
- [ ] Workflow 4 – Sync tarifs (lecture, puis écriture encadrée en Phase 3+).
- [ ] Workflow 11 – Reprise sur erreur.

### Tests à effectuer avant chaque bascule de phase
- [ ] Test d'import initial sur un sous-ensemble de logements (2-3) avant
      généralisation.
- [ ] Test de non-régression : créer une réservation test (si votre plan
      Lodgify le permet en sandbox), vérifier son apparition correcte dans
      Airtable en < 15 minutes.
- [ ] Test d'annulation : annuler une réservation test, vérifier la
      libération de la disponibilité et l'annulation de la tâche ménage.
- [ ] Test de panne : couper temporairement l'accès réseau du VPS n8n,
      vérifier que les workflows échouent proprement (alerte reçue) puis
      reprennent sans doublon au retour.
- [ ] Test de conflit : créer artificiellement un chevauchement de dates sur
      une même Unit (en données de test Airtable), vérifier la détection et
      l'alerte.
- [ ] Test de charge basique : simuler le volume mensuel réel de
      réservations pour valider les quotas API Lodgify/Airtable.

### Ordre conseillé d'exécution
1. Comptes et accès (Airtable, n8n, Telegram, clé Lodgify).
2. Création de la base Airtable (schéma complet).
3. Workflow 1 (import initial) en test puis en réel.
4. Workflows 2, 3, 7, 9, 10 (Phase 2 complète, lecture seule).
5. Observation 2 à 4 semaines, corrections.
6. Workflows 5, 6, 8, 11 (Phase 3, écritures internes encadrées).
7. Workflow 4 en lecture, puis en écriture validée manuellement.
8. Observation sur un cycle de réservation complet avant Phase 4.

---

## 10. Mode opératoire ultra concret

1. Ouvrez votre compte Lodgify → Paramètres → API : notez si une clé API est
   disponible et son périmètre exact.
2. Si aucune clé API n'est visible, contactez le support Lodgify pour
   confirmer si votre plan l'inclut ou nécessite une mise à niveau.
3. Créez un nouveau workspace Airtable dédié à ce projet (ne réutilisez pas
   une base existante).
4. Créez les 12 tables une par une en suivant `docs/airtable-blueprint.md`,
   dans cet ordre : Channels, Properties, Units, Guests, Listings,
   Reservations, Availability, Rates, Cleaning Tasks, Message Log, Sync Log,
   Errors/Alerts (cet ordre respecte les dépendances de liaison).
5. Dans Channels, créez 3 lignes de départ : "Airbnb", "Booking.com",
   "Direct", chacune avec son "Type de connectivité" renseigné honnêtement
   (ex. "Partenaire certifié via Lodgify").
6. Générez un Personal Access Token Airtable avec accès limité à cette seule
   base.
7. Connectez-vous à votre instance n8n, créez un credential Airtable avec ce
   token.
8. Créez un credential Lodgify (clé API) dans n8n.
9. Créez un bot Telegram via @BotFather, récupérez le token, ajoutez le bot
   à un canal/groupe dédié aux alertes techniques, récupérez le chat ID.
10. Créez un credential Telegram dans n8n.
11. Construisez le Workflow 1 (import initial) dans n8n en suivant le
    pseudo-code de `docs/n8n-blueprint.md`, testez-le sur 2-3 logements.
12. Vérifiez manuellement dans Airtable que les données créées sont
    correctes (adresses, capacités, liaisons Property→Unit).
13. Généralisez le Workflow 1 à l'ensemble du portefeuille.
14. Construisez le Workflow 7 (remontée d'erreurs) et le Workflow 10
    (alertes) avant tout autre workflow de synchro continue — c'est votre
    filet de sécurité.
15. Construisez le Workflow 9 (logs) en parallèle.
16. Construisez le Workflow 2 (sync réservations lecture), activez-le en
    mode "toutes les 10 minutes".
17. Laissez tourner 1 semaine en observant quotidiennement `Sync Log` et
    `Errors/Alerts`.
18. Construisez le Workflow 3 (sync disponibilités), même méthode
    d'observation.
19. Une fois 2 à 4 semaines stables : passez à la Phase 3 (Workflows 5, 6,
    8, 11) un par un, en observant après chaque ajout.
20. Abordez le Workflow 4 (tarifs) en dernier, en gardant le mode "validation
    manuelle" activé pendant au moins un mois avant d'envisager
    l'automatisation complète.
21. Ne touchez à rien côté Lodgify/Airbnb/Booking.com tant que vous n'avez
    pas une confiance mesurée (pas ressentie) dans la fiabilité de la
    chaîne.
