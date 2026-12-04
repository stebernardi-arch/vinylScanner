# Vinyl Scanner — progetto Android

Progetto Android nativo (Kotlin + Jetpack Compose), pronto da aprire in Android Studio.

## Funzioni incluse nel progetto
- Scanner barcode con fotocamera (CameraX + ML Kit).
- Ricerca del codice a barre nel database pubblico Discogs.
- Ricerca manuale per artista/titolo.
- Scheda release con artista, titolo, anno, etichetta, catalogo, formato, copertina e link Discogs.
- Collezione locale e wishlist.
- Valore stimato della collezione basato sui prezzi minimi disponibili restituiti da Discogs.
- Condivisione/esportazione del backup JSON.
- Preferenze locali e token Discogs facoltativo.

## Requisiti
- Android Studio recente (Ladybug o successivo).
- JDK 17 o 21.
- Android SDK 35.
- Connessione internet per le ricerche.

## Apertura e compilazione APK
1. Estrai lo ZIP.
2. Apri la cartella `VinylScanner` in Android Studio.
3. Attendi la sincronizzazione Gradle.
4. Seleziona Build > Build Bundle(s) / APK(s) > Build APK(s).
5. L'APK debug sarà in `app/build/outputs/apk/debug/app-debug.apk`.

## Discogs
L'app interroga l'API pubblica `https://api.discogs.com/database/search` e `https://api.discogs.com/releases/{id}`.
Il token personale Discogs è facoltativo per le ricerche pubbliche; può essere inserito nelle impostazioni.
Le valutazioni sono indicative: il prezzo minimo di un annuncio non equivale al valore di vendita realizzato.

## Nota
Questo archivio contiene il progetto sorgente, non un APK già compilato. Per produrre il file APK serve Android SDK/Gradle installato e una build eseguita in Android Studio.
