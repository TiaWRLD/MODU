# ADR-010: Supporto a macOS ARM64 e Linux x86_64

- **Stato:** Accepted

## Contesto

Lavoro su due macchine: un MacBook Air Apple Silicon e un PC desktop Linux
x86_64. L'editor deve comportarsi in modo coerente su entrambe, ed è il
mio strumento quotidiano.

## Alternative considerate

- **Solo macOS o solo Linux:** più semplice, ma non coprirebbe le mie due
  macchine.
- **Includere subito Windows:** allargherebbe l'utenza, ma moltiplica il
  lavoro di test e di integrazione di sistema in una fase in cui non lo uso. Sinceramente
  non ho interesse nel distribuire questa cosa su un'utenza ampia, devo prima di tutto usarlo io,
  se si allungassero troppo i tempi potrei decidere di prevedere momentaneamente il supporto esclusivo a 
  macOS ARM64 per poi riprendere lo sviluppo linux in futuro

## Decisione

Le uniche piattaforme supportate per ora sono macOS ARM64 e Linux x86_64.
Windows e altre architetture sono rimandate.

## Conseguenze

- La compatibilità va mantenuta fin dalla prima release, con CI su entrambe.
- Le estensioni con binari nativi vanno installate per piattaforma, non
  sincronizzate tra le macchine.
- Le differenze tra le webview (WebKit e WebKitGTK) vanno testate su
  entrambi i sistemi.
- Aggiungere Windows in futuro sarà possibile, ma non è un obiettivo ora.