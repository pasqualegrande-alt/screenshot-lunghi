# Screenshot lunghi

Web app che unisce più screenshot dell'iPhone, o una registrazione dello schermo, in un'unica immagine verticale.

- Riconosce da sola l'ordine, le parti sovrapposte e le barre fisse (barra di stato, intestazioni, barre in basso).
- Le giunzioni si correggono trascinando col dito, con le due immagini sovrapposte in trasparenza; le frecce ▲ ▼ ◀ ▶ spostano di un pixel (tenute premute scorrono sempre più veloci).
- Screenshot presi dal monitor spostati di lato o di larghezza diversa: lo spostamento laterale viene trovato da solo e il risultato viene tagliato alla parte comune.
- Ritaglio di intestazioni e barre che si ripetono (per esempio la barra con il nome del contatto nelle chat): automatico, oppure a mano con le linee da trascinare, le frecce per la rifinitura e la lente d'ingrandimento; il ritaglio diventa effettivo con «Applica ritaglio».
- Le immagini vengono elaborate sul telefono e non vengono caricate su nessun server.

## Installazione su iPhone

Apri il link in Safari → pulsante Condividi → **Aggiungi alla schermata Home**.
Si apre a tutto schermo come un'app e funziona anche senza rete.

## File

- `index.html`: tutta l'app (HTML, CSS e JavaScript, senza librerie esterne)
- `sw.js`: cache per l'uso offline. Cambiare `VERSION` quando si aggiorna l'app.
- `manifest.webmanifest`, `icons/`: installazione come app
- `fonts/`: Red Hat Display e Red Hat Text (SIL Open Font License)
