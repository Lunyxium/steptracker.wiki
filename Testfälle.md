# Testfälle

## Testumgebung

| Aspekt | Detail |
|--------|--------|
| **Gerät** | Samsung Galaxy (physisches Android-Gerät) |
| **Build** | Development Build via EAS |
| **Firebase** | Production-Modus mit Security Rules |

> **Hinweis:** Alle Sensor-Tests (Pedometer, GPS, Haptics) erfordern ein physisches Gerät. Emulatoren unterstützen diese Funktionen nicht.

---

## Testergebnisse

### T01 — Registrierung

| Aspekt | Detail |
|--------|--------|
| **Ziel** | Neuen Account erstellen |
| **Schritte** | 1. App öffnen → Login Screen<br>2. "Sign Up" wählen<br>3. Email + Passwort eingeben<br>4. "Sign Up" Button drücken |
| **Erwartung** | Account wird erstellt, Weiterleitung zum Home-Screen |
| **Ergebnis** | Account wurde erstellt. User landet auf Home-Screen. Firebase Auth zeigt neuen User in der Console. |
| **Status** | ✓ PASS |

---

### T02 — Login mit korrekten Credentials

| Aspekt | Detail |
|--------|--------|
| **Ziel** | Mit bestehendem Account einloggen |
| **Schritte** | 1. Email + Passwort eingeben<br>2. "Login" drücken |
| **Erwartung** | Weiterleitung zum Home-Screen |
| **Ergebnis** | Login erfolgreich. Home-Screen mit Schrittzähler wird angezeigt. |
| **Status** | ✓ PASS |

---

### T03 — Login mit falschen Credentials

| Aspekt | Detail |
|--------|--------|
| **Ziel** | Fehlerbehandlung bei falschem Passwort |
| **Schritte** | 1. Korrekte Email eingeben<br>2. Falsches Passwort eingeben<br>3. "Login" drücken |
| **Erwartung** | Fehlermeldung wird angezeigt, App bleibt auf Login-Screen |
| **Ergebnis** | Alert mit "auth/invalid-credential" Fehlermeldung erscheint. App bleibt auf Login-Screen. |
| **Status** | ✓ PASS |

---

### T04 — Session-Persistenz (App-Neustart)

| Aspekt | Detail |
|--------|--------|
| **Ziel** | User bleibt nach App-Neustart eingeloggt |
| **Schritte** | 1. Nach Login die App komplett schliessen (aus Recent Apps entfernen)<br>2. App wieder öffnen |
| **Erwartung** | User ist noch eingeloggt, wird direkt zum Home-Screen weitergeleitet |
| **Ergebnis** | User wurde direkt auf den Home-Screen geleitet ohne erneuten Login. AsyncStorage-basierte Auth-Persistenz funktioniert. |
| **Status** | ✓ PASS |

---

### T05 — Logout + Re-Login

| Aspekt | Detail |
|--------|--------|
| **Ziel** | Logout funktioniert, Re-Login möglich |
| **Schritte** | 1. Settings Tab öffnen<br>2. "Logout" drücken<br>3. Bestätigen<br>4. Erneut einloggen |
| **Erwartung** | Logout leitet zu Login, Re-Login funktioniert |
| **Ergebnis** | Logout erfolgreich, Weiterleitung zu Login. Erneuter Login funktionierte. "Remember Me" hatte die Email vorausgefüllt (wurde zuvor aktiviert). |
| **Status** | ✓ PASS |

---

### T06 — Schrittzähler auf physischem Gerät

| Aspekt | Detail |
|--------|--------|
| **Ziel** | Pedometer zählt Schritte in Echtzeit |
| **Schritte** | 1. App öffnen<br>2. Permission erlauben (falls Dialog erscheint)<br>3. Einige Schritte im Raum gehen |
| **Erwartung** | Schrittzahl erhöht sich, ProgressRing füllt sich proportional |
| **Ergebnis** | Permission-Dialog erschien beim ersten Start. Nach dem Erlauben wurden Schritte gezählt. Der ProgressRing aktualisierte sich proportional zum Tagesziel (Standard: 10'000). |
| **Status** | ✓ PASS |

---

### T07 — Firestore-Sync nach Schritten

| Aspekt | Detail |
|--------|--------|
| **Ziel** | Schritte werden in Firestore gespeichert |
| **Schritte** | 1. Schritte sammeln<br>2. Mindestens 30 Sekunden warten<br>3. Firebase Console öffnen → Firestore |
| **Erwartung** | Schritte sind unter `users/{uid}/steps/{date}` gespeichert |
| **Ergebnis** | Nach ca. 30 Sekunden wurde der aktuelle Schrittwert in Firestore aktualisiert. Felder `steps`, `distance`, `calories`, `goalReached` und `updatedAt` waren korrekt befüllt. |
| **Status** | ✓ PASS |

---

### T08 — Schritte nach App-Neustart laden

| Aspekt | Detail |
|--------|--------|
| **Ziel** | Gespeicherte Schritte werden beim Start geladen |
| **Schritte** | 1. App schliessen<br>2. In Firebase Console den Schrittwert notieren<br>3. App wieder öffnen |
| **Erwartung** | App zeigt mindestens den Firestore-Wert an |
| **Ergebnis** | App startete und lud den Firestore-Wert als Baseline. Der Schrittzähler zeigte den gespeicherten Wert und zählte neue Schritte darauf weiter. Kein Datenverlust. |
| **Status** | ✓ PASS |

---

### T09 — Tab-Wechsel behält Daten

| Aspekt | Detail |
|--------|--------|
| **Ziel** | Daten bleiben bei Tab-Navigation erhalten |
| **Schritte** | 1. Auf Home einige Schritte sammeln<br>2. Zu History wechseln<br>3. Zurück zu Home |
| **Erwartung** | Schritte und Distanz bleiben erhalten |
| **Ergebnis** | Werte blieben nach Tab-Wechsel erhalten. Die GPS-Distanz wurde aus Firestore wiederhergestellt (war anfangs ein Bug, wurde gefixt). |
| **Status** | ✓ PASS |

---

### T10 — Settings persistent

| Aspekt | Detail |
|--------|--------|
| **Ziel** | Einstellungen werden in Firestore gespeichert |
| **Schritte** | 1. Tagesziel auf 7'000 ändern<br>2. GPS deaktivieren<br>3. App schliessen und neu öffnen |
| **Erwartung** | Settings-Werte sind nach Neustart noch da |
| **Ergebnis** | Tagesziel war nach Neustart weiterhin 7'000 (nicht der Default 10'000). GPS-Toggle war deaktiviert. Werte korrekt in Firestore `settings/preferences` gespeichert. |
| **Status** | ✓ PASS |

---

## Zusammenfassung

| Kategorie | Tests | Bestanden |
|-----------|-------|-----------|
| Authentication | T01, T02, T03, T04, T05 | 5/5 |
| Pedometer | T06 | 1/1 |
| Firestore Sync | T07, T08, T10 | 3/3 |
| Navigation | T09 | 1/1 |
| **Total** | **10** | **10/10** |

Alle Tests wurden erfolgreich bestanden.

---

## Gefundene und behobene Bugs

Während der Entwicklung und des Testens wurden folgende Bugs gefunden und behoben:

| Bug | Problem | Lösung |
|-----|---------|--------|
| **False Positives** | Handy aufheben vom Tisch wurde als Schritte gezählt | Rate-Filter implementiert (max. 3 Steps/Sekunde) |
| **Firestore-Überschreiben** | Auto-Save überschrieb Firestore manchmal mit 0 | Rückwärts-Schutz: Speichere nie einen niedrigeren Wert |
| **GPS-Distanz verschwindet** | Bei Tab-Wechsel wurde die Distanz zurückgesetzt | Distanz aus Firestore wiederherstellen beim Remount |
| **Doppelte Vibration** | Ziel-Vibration konnte mehrfach am Tag auslösen | AsyncStorage-Flag pro Tag (`goalReached_YYYY-MM-DD`) |
| **EAS Build ohne Firebase** | APK konnte sich nicht bei Firebase einloggen | EAS Secrets für Cloud-Builds setzen |

→ Details zum EAS-Bug: [[Build und Deployment|Build-und-Deployment]]

---

[[← Firebase-Struktur]] | [[Weiter: Build und Deployment →|Build-und-Deployment]]