# Lese-App

Eine Offline-Lese-App für Android (Pixel 3a / LineageOS), wie ein kleiner Kindle.

- Bücherregal mit Fortschritt in %
- Merkt sich die Seite
- Hell- und Dunkelmodus, Schriftgröße
- Kapitelübersicht
- Eigene Bücher als `.md` oder `.txt` importieren

## APK herunterladen

**https://github.com/Ben340089/lese-app/releases/latest/download/LeseApp.apk**

GitHub baut die App bei jeder Änderung automatisch neu (siehe Reiter *Actions*).

## Neue Bücher mitliefern

Eine `.md`-Datei in `app/src/main/assets/books/` legen. Format:

```
# Titel des Buchs
## Untertitel

# Kapitel 1 – Name
Text …

# Kapitel 2 – Name
Text …
```
