# ADR-002: Rust come core applicativo

- **Stato:** Accepted

## Contesto

Il core gestisce filesystem, workspace, configurazione, processi, eventi e
ciclo di vita delle estensioni. Serve un linguaggio affidabile e performante
per codice di sistema, e per me Rust è anche un obiettivo di apprendimento
esplicito.

## Alternative considerate

- **TypeScript/Node nel backend:** più rapido da scrivere per me, ma meno
  efficiente, con un runtime in più e nessun apprendimento low level.
- **C/C++:** prestazioni e controllo massimi, ma sicurezza della memoria a
  carico mio e tooling di build più scomodo.
- **Go:** semplice e ottimo per i processi, ma integrazione con Tauri meno
  naturale e meno adatto al lavoro a basso livello che voglio imparare.

## Decisione

Il core è scritto in Rust. Ai plugin di terze parti non è permesso caricare
codice nativo nel processo principale.

## Conseguenze

- Sicurezza della memoria garantita dal compilatore, senza garbage collector.
- Curva di apprendimento ripida (ownership, borrowing, lifetimes), da mettere
  in conto nei tempi del progetto.
- Il confine tra core Rust e UI TypeScript richiede un'API di comunicazione
  (IPC) ben definita.
- Il core resta privo di logica specifica dei linguaggi: quella vive nelle
  estensioni.