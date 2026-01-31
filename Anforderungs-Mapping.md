<html>
<body>
<!--StartFragment--><html><head></head><body><div align="center"><h1>Anforderungs-Mapping</h1>
<p>Die Aufgabenstellung des Moduls 335 verlangt:</p>
<ul>
<li><strong>2 Sensoren/Aktoren</strong> (mindestens einer von jedem Typ)</li>
<li><strong>1 persistente Storage</strong></li>
<li><strong>1 Authentifizierung</strong></li>
</ul>
<hr>
<h2>Übersicht</h2>

Anforderung | Komponente | Library | Datei
-- | -- | -- | --
Sensor 1 | Schrittzähler | expo-sensors | hooks/usePedometer.ts
Sensor 2 | GPS/Location | expo-location | hooks/useLocation.ts
Aktor | Vibration | expo-haptics | services/notifications.ts
Storage | Firestore | firebase/firestore | services/firestore.ts
Auth | Email/Passwort | firebase/auth | hooks/useAuth.tsx


<h3>Session-Persistenz</h3>
<pre><code class="language-typescript">// services/firebase.ts
auth = initializeAuth(app, {
  persistence: getReactNativePersistence(AsyncStorage),
});
</code></pre>
<p>Der Auth-Token wird in AsyncStorage gespeichert. Der User bleibt nach App-Neustart eingeloggt.</p>
<h3>Remember Me</h3>
<p>Die "Remember Me"-Checkbox speichert nur die Email-Adresse (nicht das Passwort):</p>
<pre><code class="language-typescript">if (rememberMe) {
  await AsyncStorage.setItem('remembered_email', email);
  await AsyncStorage.setItem('remember_me', 'true');
}
</code></pre>
<p>Beim nächsten Login-Besuch wird die Email automatisch vorausgefüllt.</p>
<h3>Routing</h3>
<p><code>app/index.tsx</code> prüft den Auth-State:</p>
<pre><code class="language-typescript">useEffect(() =&gt; {
  if (!loading) {
    if (user) {
      router.replace('/(tabs)');  // → Home
    } else {
      router.replace('/login');   // → Login
    }
  }
}, [user, loading]);
</code></pre>
<hr>
<p>[[← Technische Übersicht|Technische-Übersicht]] | [[Weiter: Firebase-Struktur →|Firebase-Struktur]]</p></div></body></html><!--EndFragment-->
</body>
</html>