# GPS Tracker - Mobile App

GPS tracking PWA that records the device's location, speed, and accuracy while offline, then syncs the data to Firebase Firestore when online.

## Purpose

Allow a user to start/stop a tracking session on a mobile device. During a session the app captures geolocation points, stores them locally in IndexedDB via Dexie, and uploads them in batches to Firebase when the user chooses to sync.

## Repository

- **Path**: `/data/OpenBot/Agents/agent-6a96c86c-8a55-4b2c-85bb-8673d4281200/gpstracker`
- **Remote**: `https://github.com/wernerjr/gpstracker`
- **Type**: Create React App PWA
- **Primary language**: TypeScript

## Stack

| Layer | Technology |
|-------|------------|
| Framework | React 18.3 + react-scripts 5.0.1 |
| Routing | react-router-dom 6.28 |
| Styling | CSS modules. styled-components 6.1 is listed in package.json and not imported in src/ |
| Local storage | IndexedDB via Dexie 4.0 |
| Backend / sync | Firebase 11 (Firestore) |
| Offline cache | Custom service worker (`public/service-worker.js`) |
| Tests | Jest 29 + Testing Library |
| Icons | react-icons, @heroicons/react |

## Entry points

- `src/index.tsx` - React root render.
- `src/App.tsx` - Router, providers, and offline banner.
- `public/index.html` - PWA shell.
- `public/service-worker.js` - Caches `/`, `/index.html`, `/offline.html`, and build assets.

## Project structure

```
src/
├── App.tsx                     # Routes and top-level providers
├── index.tsx                   # React bootstrap
├── constants/
│   ├── index.ts                # GPS_CONFIG, ACCURACY_THRESHOLDS, BATCH_SIZE
│   └── messages.ts             # User-facing error/confirm messages
├── contexts/
│   ├── TrackingContext.tsx     # Geolocation watch, speed stats, save interval
│   ├── SyncContext.tsx         # Sync state and syncData()
│   └── ToastContext.tsx        # Toast notifications
├── hooks/
│   ├── useSyncManagement.ts    # Paginated unsynced records, delete, sync UI
│   └── useToast.ts             # Toast helper
├── pages/
│   ├── Tracker/                # Main tracking screen
│   └── SyncPage/               # Review and sync pending records
├── components/
│   ├── TrackingButton/         # Start/stop tracking
│   ├── SaveIntervalControl/    # Interval between saved points
│   ├── SpeedCard/              # Current / avg / max speed cards
│   ├── LocationCard/           # Current coordinates and accuracy
│   ├── UpdateButton/           # Check for app updates
│   ├── SyncHeader/             # Sync page header actions
│   ├── SyncRecord/             # Single pending record row
│   ├── ConfirmDialog/          # Delete confirmation
│   ├── Toast/                  # Toast UI
│   ├── Header/                 # App navigation header
│   ├── Button/                 # Reusable button
│   └── ErrorBoundary/          # Global error boundary
├── services/
│   ├── firebase.ts             # Firebase app + Firestore init (offline persistence enabled)
│   ├── localDatabase.ts        # Dexie schema and CRUD for `locations`
│   └── syncService.ts          # Batch upload to Firestore
├── types/
│   ├── common.ts               # LocationData, LocationRecord, SyncResult, etc.
│   ├── sync.ts                 # SyncRecord, SyncState
│   ├── environment.d.ts        # Env var types
│   └── declarations.d.ts       # Module declarations
└── utils/
    ├── events.ts               # Custom event helpers for new-location notifications
```

## Data model

### Local record (`LocationRecord` in `src/types/common.ts`)

```ts
interface LocationRecord {
  id?: number;          // Dexie auto-increment key
  guid: string;         // Session UUID
  trackingId?: string;  // Optional external tracking id
  latitude: number;
  longitude: number;
  accuracy: number;
  speed: number;        // km/h (converted from m/s)
  timestamp: number;    // epoch ms from Geolocation API
  synced: number;       // 0 = pending, 1 = synced
}
```

### Firestore document (`locations` collection)

The app writes documents with these fields (see `src/services/syncService.ts`):

- `guid`
- `trackingId` (nullable)
- `latitude`
- `longitude`
- `accuracy`
- `speed`
- `timestamp`

## Configuration

Environment variables (`.env`):

```bash
REACT_APP_FIREBASE_API_KEY=
REACT_APP_FIREBASE_AUTH_DOMAIN=
REACT_APP_FIREBASE_PROJECT_ID=        # required; app throws if missing
REACT_APP_FIREBASE_STORAGE_BUCKET=
REACT_APP_FIREBASE_MESSAGING_SENDER_ID=
REACT_APP_FIREBASE_APP_ID=
```

### Runtime constants (`src/constants/index.ts`)

- `GPS_CONFIG.SAVE_INTERVAL` - default 5000 ms.
- `GPS_CONFIG.HIGH_ACCURACY` - true.
- `GPS_CONFIG.TIMEOUT` - 5000 ms.
- `GPS_CONFIG.MAX_AGE` - 0 ms.
- `ACCURACY_THRESHOLDS.EXCELLENT` - 10 m.
- `ACCURACY_THRESHOLDS.GOOD` - 30 m.
- `BATCH_SIZE` - 500 records per Firestore batch write.

## User flows

### Start tracking

1. User taps **Iniciar** on `/`.
2. `TrackingContext.startTracking()` checks geolocation permission.
3. On grant, it creates a new session `guid`, resets speed stats, and calls `navigator.geolocation.watchPosition()`.
4. Each position update updates UI speed/location and, if the save interval has elapsed, writes a `LocationRecord` to IndexedDB with `synced: 0`.

### Stop tracking

1. User taps **Parar**.
2. `stopTracking()` clears the geolocation watch and resets state.

### Review and sync pending records

1. User navigates to `/sync`.
2. `useSyncManagement` loads the first page (20 items) of unsynced records.
3. Scroll/click loads more pages.
4. Tapping **Sincronizar** calls `syncLocations()`, which uploads all pending records in `BATCH_SIZE` batches and marks them `synced: 1`.
5. Records can be deleted individually or all at once.

## Offline behavior

- A red offline banner is shown when `navigator.onLine` is false.
- Dexie stores records locally.
- Firebase Firestore has IndexedDB persistence enabled (`enableIndexedDbPersistence`).
- The service worker caches the shell and falls back to `/offline.html`.

## Security rules

`firestore.rules` currently allows all reads/writes for development only:

```
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    match /{document=**} {
      allow read, write: if true;
    }
  }
}
```

## Available scripts

```bash
npm start      # Dev server
npm run build  # Production build
npm test       # Jest once
npm run test:watch
npm run test:coverage
```

## Assumptions and open questions

- The app expects to run in a browser/PWA context with `navigator.geolocation` available.
- `trackingId` is optional on the saved point and is not set in `TrackingContext`; no external tracking id input UI exists.
- Firestore rules are intentionally permissive for development and must be hardened before production.
- No authentication layer is implemented yet.
