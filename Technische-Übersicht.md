<html>
<body>
<!--StartFragment--><html><head></head><body>
<div align="center"><h1>Technische Übersicht</h1>
<h2>Framework &amp; App-Typ</h2>
<p>StepTracker ist eine <strong>Hybrid-App</strong> (Cross-Platform), entwickelt mit <strong>React Native</strong> und dem <strong>Expo-Framework</strong>. Die App läuft nativ auf Android und iOS, wird aber mit TypeScript/JavaScript entwickelt.  
(Hinweis: App wurde nur auf Android getestet, sollte aber durch ReactNative und einen sauberen Build auch auf iOS Smartphones funktionieren)</p>
<h3>Warum Expo?</h3>
<p>Expo wurde gewählt weil es:</p>
<ul>
<li>Eine schnelle Entwicklung ermöglicht (Hot Reload, kein nativer Build für jeden Test)</li>
<li>Die Sensor-APIs bereits mitliefert (<code>expo-sensors</code>, <code>expo-location</code>, <code>expo-haptics</code>)</li>
<li>Eine saubere Build-Pipeline bietet (EAS Build in der Cloud)</li>
<li>File-based Routing via <code>expo-router</code> unterstützt</li>
</ul>
<hr>
<h2>Tech Stack</h2>

Technologie | Version | Zweck
-- | -- | --
React Native | 0.81.5 | UI-Framework für native Mobile-Apps
Expo SDK | 54 | Build-Tools, Sensor-APIs, Routing
TypeScript | 5.9.2 | Typsichere Entwicklung
Firebase JS SDK | 12.8.0 | Backend (Auth + Datenbank)
Node.js | >= 18 | Entwicklungsumgebung


<hr>
<h2>Navigation Flow</h2>
</div><pre><code>
   ┌──────────────┐
   │   App Start  │
   └──────┬───────┘
          │
          ▼
   ┌──────────────┐     ┌──────────────┐
   │ Auth Check   │───▶│ Login Screen │
   │ (index.tsx)  │ No  │              │
   └──────┬───────┘     └──────┬───────┘
          │ Yes                │
          ▼                    │ Success
   ┌──────────────────────────────────────┐
   │            Tab Navigator             │
   │  ┌────────┬─────────┬────────────┐   │
   │  │  Home  │ History │  Settings  │   │
   │  │        │         │            │   │
   │  └────────┴─────────┴────────────┘   │
   └──────────────────────────────────────┘
</code></pre><div align="center">
<p>Der Tab-Navigator ist nur nach erfolgreicher Authentifizierung erreichbar. <code>app/index.tsx</code> prüft den Auth-State via <code>onAuthStateChanged</code> und leitet entsprechend weiter.</p>
<hr>
<p>[[← Zurück zur Übersicht|Home]] | [[Weiter: Anforderungs-Mapping →|Anforderungs-Mapping]]</p></div></body></html><!--EndFragment-->
</body>
</html>