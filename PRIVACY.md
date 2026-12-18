# Privacy di BureauTrans

BureauTrans traduce sul dispositivo Windows. Il motore elabora testo e documenti localmente e non li invia a Stefano Lupano o a un servizio di traduzione remoto. L’app non richiede un account BureauTrans e non include strumenti pubblicitari o di analisi del comportamento.

## Dati sul dispositivo

- La finestra comunica con un servizio locale su 127.0.0.1. Una chiave temporanea conservata nella sessione della finestra autorizza l’accesso alla coda. La chiave viene anche conservata nel profilo Windows durante il funzionamento, per riaprire l’app. La finestra usa Microsoft Edge con profilo dedicato, se disponibile, oppure il browser predefinito.
- Per elaborare i file, BureauTrans ne conserva una copia di lavoro nel profilo Windows. La copia dell’originale viene rimossa dopo una traduzione riuscita. Se il lavoro viene interrotto, può rimanere fino alla pulizia. I risultati, i nomi dei file e lo stato dei lavori possono restare nella coda. Il periodo predefinito è di otto ore dalla creazione. La pulizia avviene durante l’esecuzione o al successivo avvio.
- Puoi eliminare i lavori dalla coda. Le copie salvate separatamente, la cronologia del browser e gli eventuali backup o file sincronizzati restano sotto il tuo controllo. La cancellazione ordinaria non garantisce la sovrascrittura dei dati.
- Impostazioni, glossario e registri diagnostici sono locali. I dati di lavoro non hanno una cifratura aggiuntiva specifica dell’app. Proteggi il profilo Windows e il disco, in particolare su PC condivisi.

## Servizi esterni e contatti

Microsoft gestisce installazione, aggiornamenti ed eventuali dati diagnostici di Windows e del browser secondo la [propria informativa](https://privacy.microsoft.com/privacystatement). L’assistenza su GitHub è facoltativa e soggetta alla [privacy di GitHub](https://docs.github.com/site-policy/privacy-policies/github-general-privacy-statement).

Per domande sulla privacy contatta Stefano Lupano tramite [il profilo dello sviluppatore](https://github.com/lupanostefano). Evita di pubblicare dati personali o documenti nelle segnalazioni.

