FitProgress v5.2 - medie nutrizionali e progressione autoregolata

Contenuto: index.html, style.css, manifest.json.

Funzioni incluse:
- Timer recupero flottante: si apre solo su richiesta, non blocca la schermata, si può trascinare, ridurre e ridimensionare; il conteggio si basa sull'orario di fine.
- Diario nutrizione giornaliero: calorie, proteine, carboidrati, grassi, passi e tipo giorno ON/OFF.
- Medie giornaliere degli ultimi 7 giorni per calorie, proteine, carboidrati, grassi e passi.
- Progressione dei carichi basata sulle prestazioni registrate, non su incrementi automatici prestabiliti per settimana.
- Se, ad esempio, l'ultima seduta è 8/7/7 con RIR adeguato, il target successivo diventa 8/8/8 mantenendo il carico.
- Se tutte le serie raggiungono il limite alto del range e ogni serie ha RIR almeno 2, la seduta successiva propone l'incremento previsto (es. +2,5 kg) e riparte dal limite basso +1 (es. 7/7/7 per un range 6-8).
- Se il RIR è inferiore a 2 o non è stato inserito, non propone l'aumento; il carico resta invariato e il target si consolida.
- La dashboard Progressi distingue gli esercizi dei diversi allenamenti, anche quando hanno lo stesso nome.
- Salvataggio serie aggiornato per evitare duplicati della stessa serie quando la si salva più volte.
- Pulizia una tantum delle registrazioni e bozze delle settimane 2-8: prima salva una copia locale completa, mantiene peso e diario nutrizionale.

Nota sulla progressione:
I carichi delle settimane future non sono una tabella fissa da indovinare in anticipo. L'app propone il carico iniziale di riferimento e poi lo aggiorna in base ai risultati che registri. L'aumento è un suggerimento: usalo solo se la tecnica è pulita e il RIR corrisponde.

SICUREZZA DATI:
Al primo avvio, prima della pulizia, l'app salva una copia completa dei dati correnti nel localStorage con chiave fp_backup_before_week_cleanup. Nella scheda Altro puoi esportare i dati attuali e il backup originale pre-pulizia. Conserva una copia JSON fuori dal telefono.

Aggiornamento GitHub Pages:
1. Esporta prima un backup JSON dall'app attuale.
2. Estrai questo ZIP e sostituisci nel repository index.html, style.css e manifest.json.
3. Commit changes e attendi la pubblicazione GitHub Pages.
4. Apri l'app sullo stesso dispositivo/browser.
5. Dopo l'avvio, vai su Altro ed esporta il backup pre-pulizia conservato nell'app.

Non caricare file JSON personali in un repository GitHub pubblico.


FitProgress v5.3: progressione specifica per tipologia di esercizio, criteri RIR distinti, progressione del plank in secondi. Nessun aumento automatico legato al numero della settimana.

Progressione: 6-8 su tre serie segue la scala 7-6-6 → 7-7-6 → 7-7-7 → 8-7-7 → 8-8-7 → 8-8-8; al raggiungimento del top con RIR adeguato si aumenta il carico e si riparte da 7-6-6. Gli altri range seguono la propria progressione per serie. Il plank aumenta in secondi.
