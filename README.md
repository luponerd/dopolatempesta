# Dopo la Tempesta — versione online

Questa repository contiene **solo il gioco pubblicato**, con i file separati:

| File | Contenuto |
|---|---|
| `index.html` | struttura della pagina: canvas, HUD, pulsanti touch, intro, messaggi |
| `style.css` | tutti gli stili |
| `game.js` | logica di gioco |
| `music/` | audio e immagini (mp3, jpg, png, webp) |

Non è la copia di sviluppo: quella tiene anche `DOCS/`, `tools/`, `versions/` e i
salvataggi di lavoro. Qui arrivano solo i file necessari a giocare, così la pagina resta
leggera e ogni pezzo si può leggere o correggere da solo.

## Pubblicazione di un aggiornamento

Dalla copia di sviluppo, cartella `dopo_la_tempesta/`:

1. `dopo-la-tempesta.html` → caricato come `index.html`;
2. `style.css` e `game.js` → caricati così come sono;
3. eventuali asset nuovi → caricati in `music/`.

GitHub Pages ripubblica da solo in circa un minuto: il sito è
<https://luponerd.github.io/dopolatempesta/>.

Per una versione "tutto in un file" da portare offline si usa
`tools/build_single.py` nella copia di sviluppo: non va caricata qui, perché
duplicherebbe lo stesso codice.
