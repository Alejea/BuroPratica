# Prototipo 0.1 / Prototype 0.1

Il file [index.html](index.html) è una demo interattiva in italiano, senza dipendenze esterne. Scaricalo e aprilo in un browser, anche da smartphone. **[Demo online](https://buropratica.steepbrine256.chatgpt.site)**: copia pubblicata tramite ChatGPT Sites del prototipo 0.1. GitHub resta la sorgente principale; aggiornamenti futuri della demo richiedono una nuova pubblicazione. GitHub Pages rimane un'opzione separata non attivata.

Funzioni: ricerca per parole chiave; filtri ISEE/SFL/ADI; sei percorsi con checklist e avanzamento; collegamenti alle fonti INPS; ritorno e azzeramento delle spunte. Nessun account, analytics, backend o salvataggio dei dati. Le spunte si perdono ricaricando la pagina; i link istituzionali richiedono internet.

**Limiti:** non calcola ISEE, non determina l'ammissibilità, non accede alle pratiche, non prevede date di pagamento; tutti i percorsi sono bozze orientative in attesa di revisione editoriale indipendente.

## Pubblicazione alternativa su GitHub Pages / Alternative deployment
Aprire Settings → Pages nella repository, selezionare **Deploy from a branch**, ramo **main** e cartella **/(root)**, quindi Save. La demo è statica, senza build o dipendenze; `.nojekyll` disattiva la trasformazione Jekyll. Il link sarà indicato da GitHub Pages dopo la pubblicazione. Verificare che si apra e testare ricerca e checklist prima di diffonderlo.

## Verifica tecnica
Eseguire `node prototype.test.cjs` dalla radice con Node.js. Test su DOM simulato: elenco, filtri, ricerca, apertura, selezione, mantenimento spunte durante navigazione, reset, nessun risultato e link. Test visivo su browser reale e dispositivi mobili ancora da eseguire (browser locale non avviabile nel primo ambiente). Nessuna dichiarazione di conformità WCAG.

## English
Download index.html and open it locally in a browser. Vanilla HTML, CSS and JavaScript. No server, personal data processing or benefit decision. Six Italian draft procedures with official links. Run node prototype.test.cjs for logic smoke tests. Real-device accessibility and rendering testing remain open. Live demo: https://buropratica.steepbrine256.chatgpt.site. This is a separately published snapshot, not automatically synced with GitHub.
