# Schrittzähler – Android-App

Zählt Schritte auch im Hintergrund (Hardware-Schrittsensor + Dauerdienst mit Benachrichtigung).
Große Schrift, große Tasten, drei einfache Bildschirme: Heute, Woche, Einstellungen.

## APK bauen (eine der beiden Möglichkeiten)

### A) Mit Android Studio (am einfachsten)
1. Android Studio installieren (kostenlos, developer.android.com/studio).
2. Ordner `Schrittzaehler` öffnen („Open“) und warten, bis die Synchronisierung fertig ist.
3. Menü **Build > Build Bundle(s) / APK(s) > Build APK(s)**.
4. Die Datei liegt danach in `app/build/outputs/apk/debug/app-debug.apk`.

### B) Ohne Installation, über GitHub
1. Kostenloses Konto auf github.com anlegen, neues Repository erstellen.
2. Den gesamten Inhalt dieses Ordners hochladen (auch den versteckten Ordner `.github`).
3. Reiter **Actions > APK bauen > Run workflow**. Nach ca. 3–5 Minuten die Datei
   **Schrittzaehler-APK** herunterladen (ZIP, darin `app-debug.apk`).

## Auf dem Handy installieren
1. APK aufs Handy schicken (E-Mail, USB, Cloud) und antippen.
2. Android fragt nach „Unbekannte Apps installieren“ – für die Quell-App erlauben.
3. App öffnen und die Fragen zu **Körperliche Aktivität** und **Benachrichtigungen** mit „Zulassen“ beantworten.
4. Unter **Einstellungen > Dauerbetrieb** die Akku-Schonung ausschalten.

## Wenn das Zählen im Hintergrund aussetzt
Manche Hersteller (Xiaomi, Huawei, Oppo, Samsung) beenden Apps aggressiv. Dann in den
Handy-Einstellungen für die App: Akku auf „Nicht eingeschränkt“ stellen und „Autostart“ erlauben.
Schritte gehen trotzdem nicht verloren: Der Schrittsensor zählt weiter und die App holt
beim nächsten Öffnen alles nach.

## Technik in Kürze
- `StepService` (Vordergrunddienst, Typ „health“) liest `TYPE_STEP_COUNTER` und speichert Tageswerte.
- `BootReceiver` startet den Dienst nach dem Einschalten des Handys.
- `assets/index.html` ist die gesamte Oberfläche (WebView). Ohne Schrittsensor zählt sie über den Bewegungssensor, nur bei offener App.
- Debug-APK, mit dem Debug-Schlüssel signiert: zum Installieren auf eigenen Geräten ausreichend, nicht für den Play Store.
