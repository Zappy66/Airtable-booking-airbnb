# 11. Exemples techniques

Tous les identifiants, montants et payloads ci-dessous sont **fictifs**,
donnés à titre d'illustration de structure — à adapter au format réel
retourné par l'API Lodgify une fois consultée (Phase 0).

## 11.1 Structure JSON d'un enregistrement Airtable — `Reservations`

```json
{
  "id": "recAbC123XYZ",
  "fields": {
    "Référence": "RES-000482",
    "sys_external_id": "HMXYZ123",
    "Channel": ["recChannelAirbnb01"],
    "Listing": ["recListing2B01"],
    "Guest": ["recGuestJDupont01"],
    "Date d'arrivée": "2026-08-10",
    "Date de départ": "2026-08-15",
    "Nb voyageurs": 3,
    "Statut réservation": "Confirmée",
    "Montant total": 620.00,
    "Devise": "EUR",
    "Date de réservation": "2026-06-20",
    "Conflit détecté": false,
    "sys_sync_hash": "a1b2c3d4e5f6...",
    "sys_source": "Poll",
    "sys_last_synced_at": "2026-07-01T08:03:00.000Z"
  }
}
```

## 11.2 Mapping réservation OTA → Airtable

Exemple de payload brut simplifié tel que renvoyé par une API de channel
manager (structure générique inspirée des API de type Lodgify — **à valider
avec la documentation réelle une fois l'accès obtenu**) :

```json
{
  "id": "HMXYZ123",
  "property_id": "88213",
  "room_type_id": "2B",
  "source": "Airbnb",
  "status": "Booked",
  "arrival": "2026-08-10",
  "departure": "2026-08-15",
  "guests": 3,
  "total_amount": 620.00,
  "currency": "EUR",
  "created_at": "2026-06-20T14:22:00Z",
  "guest": {
    "name": "Jean Dupont",
    "email": "jean.dupont@mail.com",
    "phone": "+33612345678",
    "country": "FR"
  }
}
```

Fonction de normalisation (pseudo-code, exécutée dans un nœud `Function`
n8n) :

```js
function normalize(booking) {
  return {
    sys_external_id: booking.id,
    channel: mapSourceToChannel(booking.source), // "Airbnb" -> record Channels
    listing_key: `${booking.property_id}_${booking.room_type_id}`,
    checkin: booking.arrival,
    checkout: booking.departure,
    guests_count: booking.guests,
    status: mapStatus(booking.status), // "Booked" -> "Confirmée"
    total_amount: booking.total_amount,
    currency: booking.currency,
    booking_date: booking.created_at,
    guest: {
      full_name: booking.guest.name,
      email: booking.guest.email?.toLowerCase(),
      phone: booking.guest.phone,
      country: booking.guest.country
    }
  };
}

function mapStatus(externalStatus) {
  const map = {
    "Booked": "Confirmée",
    "Tentative": "En attente",
    "Cancelled": "Annulée",
    "Declined": "Annulée"
  };
  return map[externalStatus] || "En attente"; // jamais de statut inconnu silencieux -> à logguer en Warning si non mappé
}
```

**Stratégie de normalisation** : toute valeur non reconnue (statut inconnu,
devise absente) doit déclencher un `Warning` dans `Errors/Alerts` plutôt
qu'un mapping par défaut silencieux — évite les faux positifs de statut
"Confirmée" par défaut.

## 11.3 Mapping logement OTA → Airtable

```json
{
  "property_id": "88213",
  "name": "Villa Les Oliviers - Appartement 2B",
  "address": "12 rue des Lilas, 06000 Nice, France",
  "max_guests": 4,
  "bedrooms": 2,
  "bathrooms": 1,
  "channels": [
    { "source": "Airbnb", "external_listing_id": "38492017" },
    { "source": "Booking.com", "external_listing_id": "9911223" }
  ]
}
```

Décomposition en enregistrements Airtable :

```json
// Properties
{ "Nom propriété": "Villa Les Oliviers", "Adresse": "12 rue des Lilas, 06000 Nice, France", "Pays": "France" }

// Units
{ "Nom unité": "Appartement 2B", "Property": ["recProperty01"], "Capacité max": 4, "Nb chambres": 2, "Nb salles de bain": 1 }

// Listings (une par canal)
{ "Unit": ["recUnit2B01"], "Channel": ["recChannelAirbnb01"], "sys_external_id": "38492017" }
{ "Unit": ["recUnit2B01"], "Channel": ["recChannelBooking01"], "sys_external_id": "9911223" }
```

## 11.4 Exemple de payload n8n — appel HTTP Request vers l'API du channel manager

```json
{
  "method": "GET",
  "url": "https://api.lodgify.com/v2/reservations/bookings",
  "qs": {
    "updatedSince": "{{ $json.last_sync_timestamp }}",
    "limit": 100
  },
  "headers": {
    "X-ApiKey": "={{ $credentials.lodgifyApi.apiKey }}"
  }
}
```

## 11.5 Exemple de payload — écriture Airtable (upsert réservation)

```json
{
  "resource": "record",
  "operation": "upsert",
  "table": "Reservations",
  "matchingColumns": ["sys_external_id", "Channel"],
  "fields": {
    "sys_external_id": "HMXYZ123",
    "Channel": ["recChannelAirbnb01"],
    "Statut réservation": "Confirmée",
    "Date d'arrivée": "2026-08-10",
    "Date de départ": "2026-08-15",
    "sys_sync_hash": "a1b2c3d4e5f6...",
    "sys_last_synced_at": "2026-07-01T08:03:00.000Z"
  }
}
```

## 11.6 Exemple de payload — alerte Telegram (conflit détecté)

```json
{
  "chat_id": "-1002345678901",
  "parse_mode": "Markdown",
  "text": "🔴 *Conflit de réservation détecté*\nUnit: Appartement 2B\nRES-000482 (Airbnb) chevauche RES-000491 (Booking.com)\nDu 10/08 au 15/08\nhttps://airtable.com/appXXXX/tblYYYY/recAbC123XYZ"
}
```

## 11.7 Exemple de clé d'idempotence

```js
const idempotencyKey = sha256(`${channel_id}_${external_id}`);
const syncHash = sha256(JSON.stringify(normalizedPayloadSortedKeys));
```

- `idempotencyKey` : identifie l'enregistrement de façon stable pour éviter
  toute création en double.
- `syncHash` : détecte si le contenu a réellement changé depuis la dernière
  synchro, pour éviter des écritures "no-op".
