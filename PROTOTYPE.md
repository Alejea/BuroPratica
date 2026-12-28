# Prototipo 0.1 / Prototype 0.1

Il file [index.html](index.html) è una demo interattiva in italiano, senza dipendenze esterne. Scaricalo e aprilo in un browser, anche da smartphone. Il codice è pronto per GitHub Pages, ma la pubblicazione deve ancora essere attivata nelle impostazioni della repository.

Funzioni: ricerca per parole chiave; filtri ISEE/SFL/ADI; sei percorsi con checklist e avanzamento; collegamenti alle fonti INPS; ritorno e azzeramento delle spunte. Nessun account, analytics, backend o salvataggio dei dati. Le spunte si perdono ricaricando la pagina; i link istituzionali richiedono internet.

**Limiti:** non calcola ISEE, non determina l'ammissibilità, non accede alle pratiche, non prevede date di pagamento; tutti i percorsi sono bozze orientative in attesa di revisione editoriale indipendente.

## Pubblicazione / Deployment
Aprire Settings → Pages nella repository, selezionare **Deploy from a branch**, ramo **main** e cartella **/(root)**, quindi Save. La demo è statica, senza build o dipendenze; `.nojekyll` disattiva la trasformazione Jekyll. Il link sarà indicato da GitHub Pages dopo la pubblicazione. Verificare che si apra e testare ricerca e checklist prima di diffonderlo.

## Verifica tecnica
Eseguire `node prototype.test.cjs` dalla radice con Node.js. Test su DOM simulato: elenco, filtri, ricerca, apertura, selezione, mantenimento spunte durante navigazione, reset, nessun risultato e link. Test visivo su browser reale e dispositivi mobili ancora da eseguire (browser locale non avviabile nel primo ambiente). Nessuna dichiarazione di conformità WCAG.

## English
Download index.html and open it locally in a browser. Vanilla HTML, CSS and JavaScript. No server, personal data processing or benefit decision. Six Italian draft procedures with official links. Run node prototype.test.cjs for logic smoke tests. Real-device accessibility and rendering testing remain open. No live deployment yet.
