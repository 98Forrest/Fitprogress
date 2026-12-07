FitProgress v5 - aggiornamento

Contenuto: index.html, style.css, manifest.json.

Aggiornamenti:
- Diario nutrizione giornaliero: calorie, proteine, carboidrati, grassi, passi e tipo giorno ON/OFF.
- Timer recupero aggiornato: calcolo tramite orario di fine, quindi resta corretto anche se Safari va in background.
- Pulizia una tantum delle registrazioni e bozze delle settimane 2-8.

SICUREZZA DATI:
Al primo avvio, prima della pulizia, l'app salva automaticamente una copia completa dei dati correnti nel localStorage con chiave fp_backup_before_week_cleanup. Conserva inoltre peso e diario nutrizionale. Nella scheda Altro puoi esportare sia i dati attuali sia il backup originale pre-pulizia.

Aggiornamento GitHub Pages:
1. Prima di sostituire i file, esporta anche il backup attuale dalla vecchia app.
2. Sostituisci index.html, style.css e manifest.json nel repository.
3. Commit changes e attendi la pubblicazione GitHub Pages.
4. Apri l'app sullo stesso dispositivo/browser. La pulizia una tantum avviene al primo avvio della nuova versione.
5. Vai su Altro e scarica il backup originale pre-pulizia per conservarlo anche fuori dal telefono.

Non caricare file JSON di backup personali in un repository GitHub pubblico.
