CASA FVG — prima versione personale (PWA)

COSA INCLUDE
- Ricerca per provincia, tipologia, prezzo massimo, superficie minima, condizione e tipo vendita.
- Ordinamento per prezzo, superficie e data.
- Preferiti salvati sul dispositivo.
- Inserimento manuale di annunci con link alla fonte.
- Collegamenti a portali immobiliari e ricerca mappa OpenStreetMap.
- Installazione come web app su iPhone (PWA).

IMPORTANTE SUI DATI
Gli immobili precaricati sono esempi dimostrativi, NON annunci reali. Questa versione NON scarica automaticamente annunci da Immobiliare.it, idealista, Casa.it, Tecnocasa o altri portali. Per ottenere annunci aggiornati e aggregarli legalmente occorrono feed/API autorizzati, accordi con portali/agenzie o fonti che consentano il riutilizzo. Non usare scraping contrario a termini o diritti dei siti.

COME PUBBLICARLA GRATIS CON GITHUB PAGES
1. Da un computer, crea un account su https://github.com/ (se non ne hai uno).
2. Crea un nuovo repository pubblico chiamato casa-fvg.
3. Carica TUTTI i file di questa cartella nella radice del repository: index.html, manifest.json, sw.js, icon.svg.
4. In GitHub apri Settings > Pages.
5. In "Build and deployment" seleziona "Deploy from a branch", branch "main", folder "/ (root)", poi Save.
6. Attendi la pubblicazione. GitHub mostrerà un indirizzo simile a https://TUONOME.github.io/casa-fvg/
7. Apri quell'indirizzo in Safari sul tuo iPhone.
8. Tocca Condividi (quadrato con freccia) > Aggiungi alla schermata Home > Aggiungi.
9. Avvia CASA FVG dalla nuova icona.

NOTA: per una PWA e il service worker serve HTTPS. GitHub Pages fornisce HTTPS. Dopo aggiornamenti può essere necessario chiudere e riaprire l'app o ricaricare la pagina.

COME USARLA
- Cerca: imposta i filtri e premi Cerca immobili.
- Preferiti: salva gli annunci che vuoi rivedere.
- Aggiungi immobile: copia titolo, prezzo, comune e link dell'annuncio originale.
- Portali: apri i siti per trovare nuove inserzioni.

LIMITI DELLA PRIMA VERSIONE
- I dati aggiunti e i preferiti restano nel browser di quel dispositivo; non sono sincronizzati tra iPhone e altri dispositivi.
- Non c'è ancora un database cloud, account, notifiche push o importazione automatica.
- La scheda mappa apre una ricerca OpenStreetMap per il comune, non una mappa con tutti i pin.
- Per pubblicarla su App Store serve un progetto nativo o un wrapper conforme alle regole Apple, oltre all'account Apple Developer e alla revisione Apple.
