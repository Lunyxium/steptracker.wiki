<html>
<body>
<!--StartFragment--><html><head></head><body><h1>StepTracker — Dokumentation</h1>
<blockquote>
<p><strong>Kompetenznachweis Modul 335</strong> — Mobile-Applikation realisieren</p>
</blockquote>
<hr>
<h2>Projekt auf einen Blick</h2>

Aspekt | Details
-- | --
App-Typ | Hybrid (Cross-Platform)
Framework | React Native + Expo SDK 54
Sprache | TypeScript 5.9.2
Backend | Firebase (Auth + Firestore)
Zielplattform | Android (physisches Gerät)


<hr>
<h2>Quick Links</h2>
<ul>
<li><a href="https://github.com/Lunyxium/steptracker">GitHub Repository</a></li>
<li><a href="https://github.com/Lunyxium/steptracker/tree/master/APK">APK Download</a></li>
<li><a href="https://console.firebase.google.com/">Firebase Console</a></li>
<li><a href="https://expo.dev/">Expo Dashboard</a></li>
</ul>
<hr>
<h2>Autor</h2>
<p><strong>Matt</strong> — Applikationsentwicklung EFZ (Erwachsenenbildung)<br>
TESTEX, Schweiz</p>
<p>Modul 335 — Januar 2026</p></body></html><!--EndFragment-->
</body>
</html># StepTracker — Dokumentation

> **Kompetenznachweis Modul 335** — Mobile-Applikation realisieren

---

## Projekt auf einen Blick

| Aspekt | Details |
|--------|---------|
| **App-Typ** | Hybrid (Cross-Platform) |
| **Framework** | React Native + Expo SDK 54 |
| **Sprache** | TypeScript 5.9.2 |
| **Backend** | Firebase (Auth + Firestore) |
| **Zielplattform** | Android (physisches Gerät) |

---

## Anforderungen erfüllt

| Anforderung | Implementierung | Status |
|-------------|-----------------|--------|
| **Sensor 1** | Schrittzähler (Pedometer) | ✓ |
| **Sensor 2** | GPS / Location | ✓ |
| **Aktor** | Haptisches Feedback (Vibration) | ✓ |
| **Persistente Storage** | Firebase Firestore + Offline-Cache | ✓ |
| **Authentifizierung** | Firebase Auth (Email/Passwort) | ✓ |

---

## Screenshots

| Login | Home | History | Settings |
|-------|------|---------|----------|
| ![Login](https://raw.githubusercontent.com/Lunyxium/steptracker/master/documentation/mockup-login.png) | ![Home](https://raw.githubusercontent.com/Lunyxium/steptracker/master/documentation/mockup-home.png) | ![History](https://raw.githubusercontent.com/Lunyxium/steptracker/master/documentation/mockup-history.png) | ![Settings](https://raw.githubusercontent.com/Lunyxium/steptracker/master/documentation/mockup-settings.png) |

---

## Dokumentations-Übersicht

### Technische Dokumentation

| Seite | Beschreibung |
|-------|--------------|
| [[Technische Übersicht](https://claude.ai/chat/Technische-%C3%9Cbersicht)](Technische-Übersicht) | Framework, Libraries, Architektur, Dateistruktur |
| [[Anforderungs-Mapping](https://claude.ai/chat/Anforderungs-Mapping)](Anforderungs-Mapping) | Detaillierte Beschreibung aller Sensoren, Aktoren und Services |
| [[Firebase-Struktur](https://claude.ai/chat/Firebase-Struktur)](Firebase-Struktur) | Collections, Dokumente, Security Rules, Setup-Anleitung |

### Testing & Deployment

| Seite | Beschreibung |
|-------|--------------|
| [[Testfälle](https://claude.ai/chat/Testf%C3%A4lle)](Testfälle) | 10 dokumentierte Tests mit Ergebnissen |
| [[Build und Deployment](https://claude.ai/chat/Build-und-Deployment)](Build-und-Deployment) | Development Build, APK-Erstellung, EAS Secrets, Play Store |

### Projektablauf

| Seite | Beschreibung |
|-------|--------------|
| [[Entwicklungs-Timeline](https://claude.ai/chat/Entwicklungs-Timeline)](Entwicklungs-Timeline) | Chronologischer Ablauf von der Idee bis zur fertigen App |

---

## Quick Links

- [[GitHub Repository](https://github.com/Lunyxium/steptracker)](https://github.com/Lunyxium/steptracker)
- [[APK Download](https://github.com/Lunyxium/steptracker/tree/master/APK)](https://github.com/Lunyxium/steptracker/tree/master/APK)
- [[Firebase Console](https://console.firebase.google.com/)](https://console.firebase.google.com)
- [[Expo Dashboard](https://expo.dev/)](https://expo.dev)

---

## Autor

**Matt** — Applikationsentwicklung EFZ (Erwachsenenbildung)  
TESTEX, Schweiz

Modul 335 — Januar 2026