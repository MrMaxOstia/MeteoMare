# MeteoMare Android (prototipo 1.0)

App Android WebView con mappa OpenStreetMap/Leaflet, previsioni Open-Meteo, ricerca località e preferiti salvati sul dispositivo.

## Compilazione online senza SDK sul PC
1. Crea un repository GitHub e carica **il contenuto** di questo archivio nella radice del repository, inclusa la cartella `.github`.
2. Apri **Actions** > **Compila APK Android** > **Run workflow**.
3. A compilazione completata, scarica l'artefatto **MeteoMare-APK**, estrai lo ZIP e installa `app-debug.apk` sul telefono.
4. Il file è un APK di debug, non destinato alla pubblicazione sul Play Store.

## Limiti importanti
- Necessaria connessione Internet. Mappa Leaflet da CDN, tile OpenStreetMap e API Open-Meteo.
- L'animazione e le frecce rappresentano il vento del **punto selezionato**, non un campo meteorologico spaziale come Windy.
- Il selettore di livelli è dimostrativo: non mostra ancora raster meteo geografici.
- I dati marini possono non essere disponibili su terra o in aree non coperte.
- Previsioni non adatte come unico supporto alla navigazione.
- Licenze, condizioni d'uso e limiti delle API e delle tile vanno verificati prima di un uso pubblico su larga scala.
