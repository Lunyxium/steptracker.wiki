<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Build und Deployment</h1>
<h2>Expo Go vs. Development Build</h2>
<h3>Das Problem</h3>
<p>Während der Entwicklung stellte sich heraus, dass <strong>Expo Go</strong> (die Standard-Entwicklungsumgebung von Expo) für dieses Projekt <strong>nicht ausreicht</strong>.</p>
<p>Der Schrittzähler benötigt die <code>ACTIVITY_RECOGNITION</code>-Permission. Diese Permission:</p>
<ul>
<li>Muss in der nativen Android-Konfiguration registriert sein</li>
<li>Erfordert einen Runtime-Permission-Dialog (Android 10+)</li>
<li>Ist in Expo Go <strong>nicht verfügbar</strong></li>
</ul>
<p>Der Pedometer gab in Expo Go immer <code>{ available: false }</code> zurück.</p>
<h3>Die Lösung: Development Build</h3>
<p>Ein <strong>Development Build</strong> via EAS (Expo Application Services) erzeugt eine eigene App mit allen nötigen nativen Permissions. Diese App verhält sich wie eine normale installierte App, kann aber trotzdem mit dem lokalen Development Server verbunden werden (Hot Reload, Live Logs).</p>
<hr>
<h2>Voraussetzungen</h2>

Tool | Version | Installation
-- | -- | --
Node.js | >= 18 | nodejs.org
npm | (mit Node) | -
EAS CLI | latest | npm install -g eas-cli
Expo Account | - | npx expo register (kostenlos)


<pre><code class="language-powershell"># OTA-Update (sofort live)
eas update --branch production --message "Bug-Fix: XYZ"

# Neuer Build (Store-Review nötig)
eas build --platform android --profile production
</code></pre>
<hr>
<p>[[← Testfälle]] | [[Weiter: Entwicklungs-Timeline →|Entwicklungs-Timeline]]</p></body></html><!--EndFragment-->
</body>
</html># Build und Deployment

## Expo Go vs. Development Build

### Das Problem

Während der Entwicklung stellte sich heraus, dass **Expo Go** (die Standard-Entwicklungsumgebung von Expo) für dieses Projekt **nicht ausreicht**.

Der Schrittzähler benötigt die `ACTIVITY_RECOGNITION`-Permission. Diese Permission:
- Muss in der nativen Android-Konfiguration registriert sein
- Erfordert einen Runtime-Permission-Dialog (Android 10+)
- Ist in Expo Go **nicht verfügbar**

Der Pedometer gab in Expo Go immer `{ available: false }` zurück.

### Die Lösung: Development Build

Ein **Development Build** via EAS (Expo Application Services) erzeugt eine eigene App mit allen nötigen nativen Permissions. Diese App verhält sich wie eine normale installierte App, kann aber trotzdem mit dem lokalen Development Server verbunden werden (Hot Reload, Live Logs).

---

## Voraussetzungen

| Tool | Version | Installation |
|------|---------|--------------|
| Node.js | >= 18 | [[nodejs.org](https://nodejs.org/)](https://nodejs.org) |
| npm | (mit Node) | - |
| EAS CLI | latest | `npm install -g eas-cli` |
| Expo Account | - | `npx expo register` (kostenlos) |

Zusätzlich benötigt:
- Firebase-Projekt mit Email/Password Auth und Firestore
- Physisches Android-Gerät (Pedometer funktioniert nicht im Emulator)
- PC und Gerät im gleichen WLAN (für Development Server)

---

## Lokale Entwicklung

### 1. Repository klonen und Dependencies installieren

```powershell
git clone https://github.com/Lunyxium/steptracker.git
cd steptracker
npm install
```

### 2. Firebase konfigurieren

`.env` Datei im Projekt-Root erstellen (aus `.env.example` kopieren):

```env
EXPO_PUBLIC_FIREBASE_API_KEY=<dein-api-key>
EXPO_PUBLIC_FIREBASE_AUTH_DOMAIN=<project-id>.firebaseapp.com
EXPO_PUBLIC_FIREBASE_PROJECT_ID=<project-id>
EXPO_PUBLIC_FIREBASE_STORAGE_BUCKET=<project-id>.appspot.com
EXPO_PUBLIC_FIREBASE_MESSAGING_SENDER_ID=<sender-id>
EXPO_PUBLIC_FIREBASE_APP_ID=<app-id>
```

Die Werte findest du in der [[Firebase Console](https://console.firebase.google.com/)](https://console.firebase.google.com) unter Projekteinstellungen → Web-App.

### 3. Development Build erstellen

```powershell
# Dev Client installieren (einmalig)
npx expo install expo-dev-client

# Bei EAS einloggen
eas login

# Development Build erstellen (läuft in der Expo-Cloud)
eas build --platform android --profile development
```

Der Build dauert ca. 10-15 Minuten. Nach Abschluss erhältst du einen Download-Link für die APK.

### 4. APK auf Gerät installieren

- QR-Code scannen, oder
- APK herunterladen und via USB/ADB installieren, oder
- Download-Link auf dem Gerät öffnen

### 5. Development Server starten

```powershell
npx expo start --dev-client
```

In der installierten StepTracker-App den Server auswählen (oder QR-Code scannen). Hot Reload und Live Logs funktionieren jetzt.

---

## APK erstellen

### Preview Build (für Abgabe / Testing)

```powershell
eas build --platform android --profile preview
```

Erzeugt eine standalone `.apk` die **ohne Development Server** funktioniert. Ideal für:
- Abgabe an Dozenten
- Interne Verteilung
- Testing ohne PC-Verbindung

### Production Build (für Play Store)

```powershell
eas build --platform android --profile production
```

Erzeugt ein signiertes `.aab` (Android App Bundle) für den Google Play Store. Google generiert daraus optimierte APKs für jedes Gerät.

---

## EAS Build-Profile

Die Build-Profile sind in `eas.json` definiert:

```json
{
  "build": {
    "development": {
      "developmentClient": true,
      "distribution": "internal",
      "android": { "buildType": "apk" }
    },
    "preview": {
      "distribution": "internal",
      "android": { "buildType": "apk" }
    },
    "production": {
      "autoIncrement": true
    }
  }
}
```

| Profil | Zweck | Output | Dev Server |
|--------|-------|--------|------------|
| `development` | Entwicklung mit Hot Reload | APK | Ja |
| `preview` | Test-APK für Abgabe | Standalone APK | Nein |
| `production` | Play Store Release | Signiertes AAB | Nein |

---

## EAS Secrets — Wichtig für Cloud-Builds

### Das Problem

Nach dem ersten Preview-Build funktionierte die APK nicht. Beim Login erschien:

```
Error: Firebase: Error (auth/api-key-not-valid.-please-pass-a-valid-api-key.)
```

### Ursache

Die `.env` Datei ist in `.gitignore` — **richtig so**, aus Sicherheitsgründen.

Aber: EAS baut in der Cloud, zieht den Code aus Git, und die `.env` ist nicht dabei. Alle Firebase-Werte fallen auf die Placeholder-Strings in `services/firebase.ts` zurück:

```typescript
const firebaseConfig = {
  apiKey: process.env.EXPO_PUBLIC_FIREBASE_API_KEY || 'PLACEHOLDER_API_KEY',
  // ...
};
```

### Die Lösung: EAS Secrets

EAS Secrets sind Umgebungsvariablen die sicher in der Expo-Cloud gespeichert werden und bei jedem Build verfügbar sind.

```powershell
# Alle Firebase-Variablen als Secrets setzen
eas secret:create --name EXPO_PUBLIC_FIREBASE_API_KEY --value "AIzaSy..." --scope project
eas secret:create --name EXPO_PUBLIC_FIREBASE_AUTH_DOMAIN --value "steptracker-xyz.firebaseapp.com" --scope project
eas secret:create --name EXPO_PUBLIC_FIREBASE_PROJECT_ID --value "steptracker-xyz" --scope project
eas secret:create --name EXPO_PUBLIC_FIREBASE_STORAGE_BUCKET --value "steptracker-xyz.appspot.com" --scope project
eas secret:create --name EXPO_PUBLIC_FIREBASE_MESSAGING_SENDER_ID --value "123456789" --scope project
eas secret:create --name EXPO_PUBLIC_FIREBASE_APP_ID --value "1:123456789:web:abc123" --scope project
```

### Secrets überprüfen

```powershell
eas secret:list
```

### Nach dem Fix

Neuen Build erstellen:

```powershell
eas build --platform android --profile preview
```

Jetzt hat die APK Zugriff auf die Firebase-Credentials.

> **Hinweis:** Firebase API Keys sind "by design" öffentlich — die eigentliche Security kommt von den Firestore Rules und Firebase Auth. Trotzdem sollten sie nicht auf GitHub gepusht werden.

---

## Android Permissions

In `app.json` sind folgende Permissions deklariert:

```json
"permissions": [
  "android.permission.ACTIVITY_RECOGNITION",
  "android.permission.ACCESS_FINE_LOCATION",
  "android.permission.ACCESS_COARSE_LOCATION",
  "android.permission.VIBRATE"
]
```

| Permission | Zweck | Runtime-Request |
|------------|-------|-----------------|
| `ACTIVITY_RECOGNITION` | Schrittzähler | Ja (Android 10+) |
| `ACCESS_FINE_LOCATION` | GPS-Tracking | Ja |
| `ACCESS_COARSE_LOCATION` | GPS-Fallback | Ja |
| `VIBRATE` | Haptisches Feedback | Nein (automatisch) |

Die Runtime-Permission-Dialoge werden beim ersten Zugriff auf den jeweiligen Sensor angezeigt.

---

## Play Store Publikation (theoretisch)

### Schritt 1: Google Play Developer Account

- Registrierung unter [[play.google.com/console](https://play.google.com/console)](https://play.google.com/console)
- Einmalige Gebühr: **$25 USD**
- Identitätsverifizierung erforderlich (kann mehrere Tage dauern)

### Schritt 2: App im Play Console erstellen

- App-Name, Sprache, Kategorie ("Gesundheit & Fitness")
- Store-Listing: Beschreibung, Screenshots, Icons
- Content-Rating Fragebogen ausfüllen
- Datenschutzerklärung-URL (Pflicht bei Gesundheitsdaten)

### Schritt 3: Production Build erstellen

```powershell
eas build --platform android --profile production
```

### Schritt 4: AAB hochladen

- Play Console → Release → Production → "Create new release"
- AAB-Datei hochladen
- Release Notes schreiben
- Review starten

### Schritt 5: Review-Prozess

- Dauer: wenige Stunden bis 7 Tage (bei Erstveröffentlichung länger)
- Prüfung: Datenschutz, Malware-Scan, Policy-Compliance
- Bei Health-Apps: zusätzliche Prüfung der Permissions

### Updates nach Veröffentlichung

| Methode | Wann verwenden |
|---------|---------------|
| **EAS Update** (OTA) | JavaScript-Änderungen, Bug-Fixes, UI-Updates. Sofort live, kein Store-Review. |
| **Neuer Build** | Native Änderungen (neue Permissions, SDK-Upgrade). Erfordert Store-Review. |

```powershell
# OTA-Update (sofort live)
eas update --branch production --message "Bug-Fix: XYZ"

# Neuer Build (Store-Review nötig)
eas build --platform android --profile production
```

---

[[← Testfälle]] | [[Weiter: Entwicklungs-Timeline →|Entwicklungs-Timeline]]