# Fiumi a confronto

Esercitazione 3, Una visione di insieme.

Il grafico confronta 72 fiumi selezionati dai 100 record di `rivers_world - Data.csv`. La selezione esclude sistemi composti, duplicati, record ambigui e il Red River of the North. Il foglio Description di `rivers_world.xlsx` indica le unità e riporta come fonte [List of river systems by length](https://en.wikipedia.org/wiki/List_of_river_systems_by_length).

Lo sketch carica `assets/rivers_cerchi.csv` e disegna un cerchio per riga. Il diametro indica la fascia di lunghezza in km. Il colore indica la fascia di portata media in m³/s. Al passaggio del mouse compare l'elenco dei paesi associati al fiume nel CSV.

Aprire `index.html` con Live Preview. La pagina carica p5.js 1.11.11 dal collegamento indicato nell'HTML per usare `preload()` e `loadTable()` come nell'esempio a lezione.
