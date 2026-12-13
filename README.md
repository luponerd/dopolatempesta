# Dopo la Tempesta — versione online

Questa è la versione **giocabile online** di Dopo la Tempesta, servita da GitHub Pages:
<https://luponerd.github.io/dopolatempesta/>

## Cos'è questo repository

È **solo il pacchetto pubblicato**, non la copia di sviluppo: qui non ci sono i documenti,
gli strumenti, le versioni archiviate né la storia delle modifiche. Il repository di
sviluppo vive altrove e contiene tutto il resto.

## Cosa contiene

```text
index.html                     # la pagina: canvas, HUD, pulsanti, intro
style.css                      # tutti gli stili
game.js                        # logica di gioco
finale.html                    # il finale, aperto in un iframe da game.js
battaglia-prototipo-v196.html  # la battaglia campale, aperta in un iframe
music/                         # audio e immagini (voci comprese)
```

## Come si aggiorna

Non si modifica niente da qui. I file sono copie **byte per byte** dei sorgenti di
sviluppo, e si pubblicano con lo strumento del repository di sviluppo:

```bash
python3 tools/pubblica.py               # cosa cambierebbe online (sola lettura)
python3 tools/pubblica.py --browser     # pubblica dal browser (senza credenziali)
python3 tools/pubblica.py --verifica    # controlla i file serviti da Pages
```

`index.html` è la pagina di sviluppo `dopo-la-tempesta.html`: cambia solo il nome, perché
GitHub Pages serve `index.html` sulla radice.

Se un file qui dentro non serve più, viene tolto: questo repository è uno specchio del
pacchetto, non un archivio.

## Salvataggi

Il gioco salva nel `localStorage` del browser. Nessun dato lascia il computer: non ci sono
account, server né tracciamenti.
