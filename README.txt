UNSER SPEISEPLAN - INSTALLATION

1. Alle Dateien dieses ZIP entpacken und direkt in ein oeffentliches GitHub-Repository speiseplan hochladen.
2. Settings > Pages > Deploy from a branch > main > /(root) aktivieren.
3. https://wollestardust.github.io/speiseplan/ in Safari aufrufen.
4. API URL und sb_publishable_... eingeben, dann mit Supabase Auth E-Mail und Passwort anmelden.
5. Auf dem iPhone Safari Teilen > Zum Home-Bildschirm hinzufuegen.
6. Auf dem iPhone der Ehefrau dieselbe URL und denselben Publishable Key eingeben, aber mit ihrem Viewer-Konto anmelden.

WICHTIG: Nie sb_secret_, service_role oder Datenbankpasswort in die App eintragen.
Face-ID-Passkey-Login ist noch nicht implementiert; iPhone Passwort-Autofill mit Face ID kann genutzt werden.
Die Anwendung ist oeffentlich gehostet, aber Datenzugriffe werden von Supabase Auth + RLS geschuetzt.
Aenderungen der Wochenplaene werden per Aktualisieren neu geladen.
Onlineverbindung fuer Daten erforderlich; offline wird nur die App-Oberflaeche geladen.
