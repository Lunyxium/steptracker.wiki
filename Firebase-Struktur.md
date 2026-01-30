<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Firebase-Struktur</h1>
<h2>Übersicht</h2>
<p>StepTracker verwendet zwei Firebase-Dienste:</p>
<ul>
<li><strong>Firebase Authentication</strong> — Email/Passwort Login</li>
<li><strong>Cloud Firestore</strong> — Datenbank mit Offline-Persistenz</li>
</ul>
<hr>
<h2>Firebase-Projekt einrichten</h2>
<h3>1. Projekt erstellen</h3>
<ol>
<li><a href="https://console.firebase.google.com/">Firebase Console</a> öffnen</li>
<li>"Projekt hinzufügen" klicken</li>
<li>Projektname eingeben (z.B. "steptracker")</li>
<li>Google Analytics deaktivieren (nicht benötigt)</li>
<li>Projekt erstellen</li>
</ol>
<h3>2. Authentication aktivieren</h3>
<ol>
<li>Im Seitenmenü: <strong>Build → Authentication</strong></li>
<li>"Erste Schritte" klicken</li>
<li>Tab "Sign-in method"</li>
<li><strong>Email/Passwort</strong> aktivieren</li>
</ol>
<h3>3. Firestore erstellen</h3>
<ol>
<li>Im Seitenmenü: <strong>Build → Firestore Database</strong></li>
<li>"Datenbank erstellen" klicken</li>
<li><strong>Production-Modus</strong> wählen (nicht Test-Modus!)</li>
<li>Standort wählen (z.B. <code>europe-west6</code> für Schweiz)</li>
</ol>
<h3>4. Web-App registrieren</h3>
<ol>
<li>Projektübersicht → Zahnrad → "Projekteinstellungen"</li>
<li>Scrollen zu "Deine Apps"</li>
<li>Web-App hinzufügen (&lt;/&gt; Icon)</li>
<li>App-Name eingeben, Firebase Hosting nicht aktivieren</li>
<li><strong>Config-Werte kopieren</strong> → in <code>.env</code> eintragen</li>
</ol>
<hr>
<h2>Collections &amp; Dokumente</h2>
<pre><code>Firestore Database
│
└── users (Collection)
    │
    └── {userId} (implizites Dokument)
        │
        ├── steps (Subcollection)
        │   │
        │   ├── 2026-01-28 (Document)
        │   │   ├── steps: 4821
        │   │   ├── distance: 3.7
        │   │   ├── calories: 193
        │   │   ├── goalReached: false
        │   │   ├── date: "2026-01-28"
        │   │   └── updatedAt: Timestamp
        │   │
        │   ├── 2026-01-29 (Document)
        │   │   └── ...
        │   │
        │   └── 2026-01-30 (Document)
        │       └── ...
        │
        └── settings (Subcollection)
            │
            └── preferences (Document)
                ├── dailyGoal: 7000
                ├── gpsEnabled: true
                └── vibrationEnabled: true
</code></pre>
<h3>Designentscheide</h3>

Entscheid | Begründung
-- | --
Subcollections statt Arrays | Skaliert besser, einfachere Queries
Datum als Document-ID | Garantiert ein Dokument pro Tag, keine Duplikate
merge: true bei Updates | Überschreibt nur geänderte Felder
User-ID als Parent | Natürliche Datenisolation pro User


<p>Für ein Schulprojekt oder eine kleine Nutzerbasis völlig ausreichend.</p>
<h3>Blaze Plan (Pay-as-you-go)</h3>
<p>Bei Skalierung auf mehr User. Preise:</p>
<ul>
<li>Firestore Read: $0.06 / 100'000</li>
<li>Firestore Write: $0.18 / 100'000</li>
<li>Auth: Kostenlos bis 50'000/Monat</li>
</ul>
<hr>
<p>[[← Anforderungs-Mapping]] | [[Weiter: Testfälle →|Testfälle]]</p></body></html><!--EndFragment-->
</body>
</html># Firebase-Struktur

## Übersicht

StepTracker verwendet zwei Firebase-Dienste:
- **Firebase Authentication** — Email/Passwort Login
- **Cloud Firestore** — Datenbank mit Offline-Persistenz

---

## Firebase-Projekt einrichten

### 1. Projekt erstellen

1. [[Firebase Console](https://console.firebase.google.com/)](https://console.firebase.google.com) öffnen
2. "Projekt hinzufügen" klicken
3. Projektname eingeben (z.B. "steptracker")
4. Google Analytics deaktivieren (nicht benötigt)
5. Projekt erstellen

### 2. Authentication aktivieren

1. Im Seitenmenü: **Build → Authentication**
2. "Erste Schritte" klicken
3. Tab "Sign-in method"
4. **Email/Passwort** aktivieren

### 3. Firestore erstellen

1. Im Seitenmenü: **Build → Firestore Database**
2. "Datenbank erstellen" klicken
3. **Production-Modus** wählen (nicht Test-Modus!)
4. Standort wählen (z.B. `europe-west6` für Schweiz)

### 4. Web-App registrieren

1. Projektübersicht → Zahnrad → "Projekteinstellungen"
2. Scrollen zu "Deine Apps"
3. Web-App hinzufügen (</> Icon)
4. App-Name eingeben, Firebase Hosting nicht aktivieren
5. **Config-Werte kopieren** → in `.env` eintragen

---

## Collections & Dokumente

```
Firestore Database
│
└── users (Collection)
    │
    └── {userId} (implizites Dokument)
        │
        ├── steps (Subcollection)
        │   │
        │   ├── 2026-01-28 (Document)
        │   │   ├── steps: 4821
        │   │   ├── distance: 3.7
        │   │   ├── calories: 193
        │   │   ├── goalReached: false
        │   │   ├── date: "2026-01-28"
        │   │   └── updatedAt: Timestamp
        │   │
        │   ├── 2026-01-29 (Document)
        │   │   └── ...
        │   │
        │   └── 2026-01-30 (Document)
        │       └── ...
        │
        └── settings (Subcollection)
            │
            └── preferences (Document)
                ├── dailyGoal: 7000
                ├── gpsEnabled: true
                └── vibrationEnabled: true
```

### Designentscheide

| Entscheid | Begründung |
|-----------|------------|
| **Subcollections statt Arrays** | Skaliert besser, einfachere Queries |
| **Datum als Document-ID** | Garantiert ein Dokument pro Tag, keine Duplikate |
| **`merge: true` bei Updates** | Überschreibt nur geänderte Felder |
| **User-ID als Parent** | Natürliche Datenisolation pro User |

---

## Datenmodelle

### DayEntry (Täglicher Eintrag)

```typescript
interface DayEntry {
  id: string;           // Document-ID = Datum
  date: string;         // "2026-01-28" (ISO-Format)
  steps: number;        // Schritte seit Mitternacht
  distance: number;     // Distanz in km
  calories: number;     // Geschätzte Kalorien
  goalReached: boolean; // Tagesziel erreicht?
  updatedAt: Date;      // Letztes Update
}
```

### Settings (Benutzereinstellungen)

```typescript
interface Settings {
  dailyGoal: number;       // 5000-20000
  gpsEnabled: boolean;     // GPS-Tracking aktiv?
  vibrationEnabled: boolean; // Vibration bei Ziel?
}
```

---

## Security Rules

```javascript
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {

    // Benutzer können nur ihre eigenen Daten lesen/schreiben
    match /users/{userId}/{document=**} {
      allow read, write: if request.auth != null 
                         && request.auth.uid == userId;
    }

    // Alles andere blockieren
    match /{document=**} {
      allow read, write: if false;
    }
  }
}
```

### Was diese Rules bewirken

| Regel | Effekt |
|-------|--------|
| `request.auth != null` | Nur authentifizierte User |
| `request.auth.uid == userId` | User kann nur eigene Daten zugreifen |
| `{document=**}` | Gilt für alle Subcollections |
| Fallback `if false` | Alles andere ist blockiert |

### Rules deployen

```bash
# Firebase CLI installieren
npm install -g firebase-tools

# Einloggen
firebase login

# Projekt initialisieren (nur Firestore Rules)
firebase init firestore

# Rules deployen
firebase deploy --only firestore:rules
```

Oder direkt in der Firebase Console unter **Firestore → Rules** bearbeiten.

---

## CRUD-Operationen

### Schritte speichern

```typescript
// services/firestore.ts
export async function saveStepData(
  userId: string,
  date: string,
  data: Omit<DayEntry, 'id' | 'updatedAt'>
): Promise<void> {
  const docRef = doc(db, 'users', userId, 'steps', date);
  await setDoc(docRef, {
    ...data,
    updatedAt: Timestamp.now(),
  }, { merge: true });
}
```

### Schritte laden

```typescript
export async function getStepData(
  userId: string, 
  date: string
): Promise<DayEntry | null> {
  const docRef = doc(db, 'users', userId, 'steps', date);
  const docSnap = await getDoc(docRef);

  if (docSnap.exists()) {
    return { id: docSnap.id, ...docSnap.data() };
  }
  return null;
}
```

### History laden (letzte N Tage)

```typescript
export async function getStepHistory(
  userId: string, 
  limitCount: number = 30
): Promise<DayEntry[]> {
  const stepsRef = collection(db, 'users', userId, 'steps');
  const q = query(
    stepsRef, 
    orderBy('updatedAt', 'desc'), 
    limit(limitCount)
  );
  const snapshot = await getDocs(q);
  
  return snapshot.docs.map(doc => ({
    id: doc.id,
    ...doc.data()
  }));
}
```

### Settings speichern

```typescript
export async function saveSettings(
  userId: string, 
  settings: Settings
): Promise<void> {
  const docRef = doc(db, 'users', userId, 'settings', 'preferences');
  await setDoc(docRef, settings, { merge: true });
}
```

---

## Offline-Persistenz

Firestore ist mit lokalem Cache konfiguriert:

```typescript
// services/firebase.ts
import { persistentLocalCache } from 'firebase/firestore';

db = initializeFirestore(app, {
  localCache: persistentLocalCache(),
});
```

### Was das bedeutet

| Szenario | Verhalten |
|----------|-----------|
| **Online** | Daten werden sofort synchronisiert |
| **Offline** | Daten werden lokal gespeichert |
| **Reconnect** | Lokale Änderungen werden automatisch hochgeladen |
| **App-Neustart** | Gecachte Daten sind sofort verfügbar |

Die App funktioniert auch ohne Internetverbindung. Der User merkt keinen Unterschied — Firestore handhabt die Synchronisation im Hintergrund.

---

## Umgebungsvariablen

### .env Datei (lokal)

```env
EXPO_PUBLIC_FIREBASE_API_KEY=AIzaSy...
EXPO_PUBLIC_FIREBASE_AUTH_DOMAIN=steptracker-xyz.firebaseapp.com
EXPO_PUBLIC_FIREBASE_PROJECT_ID=steptracker-xyz
EXPO_PUBLIC_FIREBASE_STORAGE_BUCKET=steptracker-xyz.appspot.com
EXPO_PUBLIC_FIREBASE_MESSAGING_SENDER_ID=123456789
EXPO_PUBLIC_FIREBASE_APP_ID=1:123456789:web:abc123
```

> Das `EXPO_PUBLIC_`-Prefix ist wichtig — nur so werden die Variablen zur Build-Zeit eingebunden.

### EAS Secrets (für Cloud Builds)

Für EAS Builds in der Cloud müssen die Secrets separat gesetzt werden:

```bash
eas secret:create --name EXPO_PUBLIC_FIREBASE_API_KEY --value "..." --scope project
eas secret:create --name EXPO_PUBLIC_FIREBASE_AUTH_DOMAIN --value "..." --scope project
# ... für alle Variablen
```

→ Details dazu: [[Build und Deployment|Build-und-Deployment]]

---

## Firebase-Kosten

### Spark Plan (kostenlos)

| Ressource | Limit |
|-----------|-------|
| Firestore Reads | 50'000 / Tag |
| Firestore Writes | 20'000 / Tag |
| Firestore Deletes | 20'000 / Tag |
| Auth Verifications | 50'000 / Monat |
| Storage | 1 GB |

Für ein Schulprojekt oder eine kleine Nutzerbasis völlig ausreichend.

### Blaze Plan (Pay-as-you-go)

Bei Skalierung auf mehr User. Preise:
- Firestore Read: $0.06 / 100'000
- Firestore Write: $0.18 / 100'000
- Auth: Kostenlos bis 50'000/Monat

---

[[← Anforderungs-Mapping]] | [[Weiter: Testfälle →|Testfälle]]