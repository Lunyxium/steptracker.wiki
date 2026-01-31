# Entwicklungs-Timeline

> Der "Goldene Faden" — Chronologischer Ablauf von der Idee bis zur fertigen App

---

## Übersicht

| Phase | Zeitraum | Inhalt |
|-------|----------|--------|
| 1 | Woche 1 | Planung & Setup |
| 2 | Woche 1-2 | Firebase & Authentifizierung |
| 3 | Woche 1 | UI-Design & Komponenten |
| 4 | Woche 2 | Schrittzähler-Integration |
| 5 | Woche 2 | GPS & Distanzberechnung |
| 6 | Woche 2 | Haptisches Feedback & Tagesziel |
| 7 | Woche 2 | Firestore-Synchronisation & History |
| 8 | Woche 3 | Testing & Bug-Fixing |
| 9 | Woche 3 | Dokumentation & Build |

---

## Phase 1: Planung & Setup

### Ideenfindung

Die Aufgabenstellung verlangte eine mobile App mit:
- Mindestens 2 Sensoren/Aktoren (einer von jedem Typ)
- Persistente Storage
- Authentifizierung

Nach einigem Überlegen fiel die Wahl auf eine **Schrittzähler-App**:
- **Pedometer** als Sensor → klarer Use Case
- **GPS** als zweiter Sensor → Distanzberechnung
- **Vibration** als Aktor → Feedback bei Zielerreichung
- **Firebase** als Backend → Auth + Datenbank in einem

### Framework-Entscheid

**React Native mit Expo** wurde gewählt weil:
- Schnelle Entwicklung (Hot Reload, kein nativer Build für jeden Test)
- Sensor-APIs bereits mitgeliefert (`expo-sensors`, `expo-location`, `expo-haptics`)
- Saubere Build-Pipeline (EAS Build in der Cloud)
- File-based Routing via `expo-router`

**TypeScript** war gesetzt für Typsicherheit und frühe Fehlererkennung.

### Screen-Planung

<div align="center"><img src="https://raw.githubusercontent.com/Lunyxium/steptracker/master/documentation/Screenshot_StepTracker.jpeg" width="35%"></div>

Vor dem Coden wurden die Screens auf Papier skizziert:

| Screen | Inhalt |
|--------|--------|
| **Login** | Email/Passwort, Registrierung, Remember Me |
| **Home** | Grosser Fortschrittsring, Schritte, Distanz, Kalorien |
| **History** | 7-Tage-Balkendiagramm mit täglichen Werten |
| **Settings** | Tagesziel anpassen, GPS und Vibration ein/aus, Logout |

Navigation: Login → (nach Auth) → Tab-Navigator

### Projekt-Setup

```powershell
npx create-expo-app steptracker --template blank-typescript
cd steptracker
npm install expo-router expo-sensors expo-location expo-haptics firebase
```

Von Anfang an mit klarer Ordnerstruktur gearbeitet:
- Screens in `app/`
- Logik in `hooks/`
- Firebase in `services/`
- Wiederverwendbare UI in `components/`

---

## Phase 2: Firebase & Authentifizierung

### Firebase-Projekt erstellen

Auf der Firebase Console:
1. Neues Projekt erstellt
2. Email/Password-Authentication aktiviert
3. Firestore im Production-Modus angelegt
4. Config-Werte in `.env` eingetragen

### Auth-System implementieren

Der `useAuth`-Hook wurde als React Context gebaut. Er kapselt:
- Login (`signInWithEmailAndPassword`)
- Registrierung (`createUserWithEmailAndPassword`)
- Logout (`firebaseSignOut`)
- Auth-State (`onAuthStateChanged`)

### Session-Persistenz

```typescript
auth = initializeAuth(app, {
  persistence: getReactNativePersistence(AsyncStorage),
});
```

Damit bleibt der User nach App-Neustart eingeloggt.

### Login-Screen

- Email/Passwort Formular
- Toggle zwischen Login und Registrierung
- "Remember Me" Checkbox (speichert Email in AsyncStorage)
- Error-Handling mit Alert-Dialogen

### Erstes Zwischenergebnis

Login/Registrierung funktionierte, Session blieb nach Neustart bestehen. Firebase Console zeigte die registrierten User korrekt an.

---

## Phase 3: UI-Design & Komponenten

### Design-System aufbauen

In `constants/theme.ts` wurde ein konsistentes Token-System erstellt:
- **Farben:** Dark Theme mit `#0f0f23` Hintergrund, `#4ade80` Grün-Akzent
- **Typography:** Skala von 12px bis 48px
- **Spacing:** 4px, 8px, 16px, 24px, 32px, 48px
- **Border-Radius:** 8px, 12px, 16px, 24px

Keine Magic Numbers mehr im Code.

### Basis-Komponenten

| Komponente | Funktion |
|------------|----------|
| `Button.tsx` | Variants (primary, secondary, danger), Loading-State |
| `Card.tsx` | Container mit Border und Padding |
| `ProgressRing.tsx` | SVG-Kreisfortschritt, berechnet `strokeDashoffset` |

### Feature-Komponenten

| Komponente | Funktion |
|------------|----------|
| `StepCounter.tsx` | ProgressRing mit Schritten und Ziel in der Mitte |
| `StatsCard.tsx` | Einzelne Statistik-Karte (km, kcal) |
| `HistoryChart.tsx` | Einfaches Balkendiagramm für 7 Tage |

---

## Phase 4: Schrittzähler-Integration

> Dies war der **aufwändigste Teil** des Projekts — und auch der mit den meisten Überraschungen.

### Erster Versuch: Expo Go

Zuerst wurde versucht, den Pedometer in **Expo Go** zu testen.

**Problem:** Der Schrittzähler braucht die `ACTIVITY_RECOGNITION`-Permission. Diese Permission muss in der nativen Android-Konfiguration registriert sein. Expo Go hat diese Permission nicht — der Pedometer gab immer `{ available: false }` zurück.

### Lösung: Development Build via EAS

Nach Recherche in der Expo-Dokumentation wurde klar: Für native Permissions braucht man einen **Development Build**.

```powershell
npx expo install expo-dev-client
eas build --platform android --profile development
```

Der Build lief in der Expo-Cloud. Nach der Installation der APK auf dem Handy und dem Start via `npx expo start --dev-client` funktionierte der Permission-Dialog — und der Pedometer lieferte endlich Daten.

### Pedometer-Hook entwickeln

Der `usePedometer`-Hook durchlief mehrere Iterationen:

**Version 1** — `Pedometer.watchStepCount()` direkt als Subscription.
- Problem: Lieferte nur relative Schritte seit dem Subscribe, nicht seit Mitternacht.

**Version 2** — `Pedometer.getStepCountAsync()` für historische Schritte seit Mitternacht, kombiniert mit der Live-Subscription.
- Problem: Die Subscription zählte manchmal Schritte doppelt wenn das Handy bewegt wurde.

**Version 3 (final)** — Polling des Hardware Step Counters alle 5 Sekunden via `getStepCountAsync()`. Als Fallback: `watchStepCount()` mit einem **Rate-Filter** (max. 3 Steps/Sekunde).

### Race Condition beim App-Start

Ein weiteres Problem: Beim App-Start lud der Auto-Save-Mechanismus manchmal schneller als der Pedometer initialisiert war. Resultat: Firestore wurde mit 0 Schritten überschrieben.

**Fix:** 
- Auto-Save wird blockiert bis Firestore-Daten initial geladen sind
- "Rückwärts-Schutz" — Save überschreibt nie mit niedrigerem Wert

---

## Phase 5: GPS & Distanzberechnung

### Location-Hook

Der `useLocation`-Hook verwendet `Location.watchPositionAsync()` mit hoher Genauigkeit. Bei jeder Positionsänderung wird die Distanz zum vorherigen Punkt berechnet und kumuliert.

### Haversine-Formel

Für die Distanzberechnung wurde die **Haversine-Formel** in `utils/distance.ts` implementiert. Diese berechnet die Distanz zwischen zwei GPS-Koordinaten auf einer Kugeloberfläche.

### GPS-Sprung-Filter

Beim Testen fiel auf, dass GPS manchmal "springt". Das Gerät meldet plötzlich eine Position die 200m entfernt ist, obwohl man sich nicht bewegt hat.

**Lösung:** Distanzänderungen über 100m pro Update werden als Messfehler ignoriert.

### Fallback ohne GPS

Nicht jeder User will GPS aktiviert haben (Akku-Verbrauch). Deshalb:

```typescript
const stepEstimatedDistance = steps * 0.000762; // 76.2 cm pro Schritt
```

### GPS-Distanz wiederherstellen

Die GPS-Distanz ging bei Tab-Wechsel verloren (Hook Unmount → State Reset).

**Fix:** Distanz wird in Firestore mitgespeichert und beim Remount wiederhergestellt.

---

## Phase 6: Haptisches Feedback & Tagesziel

### Vibration bei Zielerreichung

`expo-haptics` bietet verschiedene Feedback-Typen:
- **Success:** Kräftiges Feedback für Zielerreichung
- **Light:** Subtiles Feedback für Button-Interaktionen

### Einmal-pro-Tag-Logik

Die Ziel-Vibration soll nur einmal pro Tag auslösen.

```typescript
const key = `goalReached_${getTodayString()}`; // "goalReached_2026-01-30"
const alreadyVibrated = await AsyncStorage.getItem(key);
if (!alreadyVibrated) {
  await Haptics.notificationAsync(NotificationFeedbackType.Success);
  await AsyncStorage.setItem(key, 'true');
}
```

### Settings-Screen

- Tagesziel konfigurierbar von 5'000 bis 20'000 in 1'000er-Schritten
- GPS und Vibration separat ein-/ausschaltbar
- Alle Settings werden sofort in Firestore gespeichert

---

## Phase 7: Firestore-Synchronisation & History

### Auto-Save Mechanismus

Der `useStepData`-Hook verwaltet die Firestore-Synchronisation:
- Alle 30 Sekunden werden aktuelle Werte gespeichert
- Dokument-ID ist das Datum (`YYYY-MM-DD`)
- `setDoc(..., { merge: true })` für sichere Updates

### Offline-Persistenz

```typescript
db = initializeFirestore(app, {
  localCache: persistentLocalCache(),
});
```

Daten sind auch ohne Internet verfügbar. Bei Reconnect synchronisiert Firestore automatisch.

### History-Feature

Der History-Screen:
- Lädt die letzten 7 Tage aus Firestore
- Zeigt sie als Balkendiagramm an (proportional zum höchsten Wert)
- Listet darunter die Detailwerte pro Tag

---

## Phase 8: Testing & Bug-Fixing

### Testdurchführung

Alle Tests auf einem Samsung Galaxy mit dem Development Build. Die 10 Testfälle decken ab:
- Auth (Registrierung, Login, Logout, Session-Persistenz)
- Schrittzähler
- Firestore-Sync
- Tab-Navigation
- Settings-Persistenz

→ Details: [[Testfälle]]

### Gefundene und behobene Bugs

| Bug | Problem | Lösung |
|-----|---------|--------|
| False Positives | Handy aufheben = Schritte | Rate-Filter (max. 3/sec) |
| Firestore-Überschreiben | Auto-Save mit 0 | Rückwärts-Schutz |
| GPS-Distanz weg | Tab-Wechsel Reset | Aus Firestore wiederherstellen |
| Doppelte Vibration | Mehrfach am Tag | AsyncStorage-Flag |

---

## Phase 9: Dokumentation & Build

### Preview-APK erstellen

```powershell
eas build --platform android --profile preview
```

Der Preview-Build erzeugt eine standalone APK die ohne Development Server funktioniert.

### EAS Secrets Problem

Nach dem ersten Preview-Build funktionierte die APK nicht — Firebase-Fehler beim Login.

**Ursache:** Die `.env` Datei ist in `.gitignore`. EAS baut in der Cloud und hat keinen Zugriff darauf.

**Lösung:** EAS Secrets setzen

```powershell
eas secret:create --name EXPO_PUBLIC_FIREBASE_API_KEY --value "..." --scope project
# ... für alle Firebase-Variablen
```

Danach neuer Build — funktioniert.

→ Details: [[Build und Deployment|Build-und-Deployment]]

### GitHub Repository

Code auf GitHub gepusht mit:
- `.gitignore` für `node_modules/`, `.env`, Build-Artefakte
- `.env.example` als Template
- Dokumentation im Wiki

### Technische Dokumentation

Diese Wiki-Dokumentation wurde erstellt mit allen technischen Details, Anforderungs-Mapping, Firebase-Struktur, Testfällen und Build-Anleitung.

---

## Zusammenfassung der Learnings

| Phase | Wichtigste Erkenntnis |
|-------|----------------------|
| 1 | Klare Ordnerstruktur von Anfang an spart Refactoring |
| 2 | Session-Persistenz braucht AsyncStorage in React Native |
| 3 | Design Tokens → konsistentes Styling ohne Magic Numbers |
| 4 | Expo Go reicht nicht — Development Build nötig für native Permissions |
| 5 | Haversine-Formel + Sprung-Filter für realistische GPS-Distanzen |
| 6 | Einmal-pro-Tag-Logik via AsyncStorage-Flag |
| 7 | Offline-Persistenz + Race-Condition-Schutz beim Auto-Save |
| 8 | Physisches Gerät zwingend nötig für Sensor-Tests |
| 9 | EAS Secrets für Cloud-Builds mit Firebase |

---

## Zeitaufwand (geschätzt)

| Phase | Stunden |
|-------|---------|
| Planung & Setup | 4 |
| Firebase & Auth | 6 |
| UI-Design | 5 |
| Schrittzähler | 8 |
| GPS | 4 |
| Haptics & Ziel | 2 |
| Firestore & History | 5 |
| Testing & Bugs | 4 |
| Doku & Build | 4 |
| **Total** | **~42 Stunden** |

***

Natürlich gibt es auch jetzt in der 1.0 Version noch Bugs aber diejenigen die den Gebrauch der App unterbrochen oder verhindert haben wurden ausgemerzt.
Zum Beispiel verschwindet kurz die Schrittzahl wenn man die App verlässt und sie wieder öffnet, aber durch den Reload der Datenbank bei Firebase oder auch das wechseln des Tabs in der App werden diese Zahlen schnell wieder angezeigt.

Am Ende steht da nun ein starkes Gerüst für eine App welche man ohne Probleme weiterentwickeln könnte oder auch für iOS anpassen könnte um es für weitere User bereit zu stellen.


***

[[← Build und Deployment|Build-und-Deployment]] | [[Zurück zur Übersicht|Home]]