# ADR-001: Tauri 2 come framework desktop

- **Stato:** Accepted

## Contesto

Voglio un editor nativo, leggero e cross-platform (macOS ARM64, Linux x86_64),
in forte contrasto con le IDE JetBrains che uso oggi. Conosco già Vue e
TypeScript e voglio sfruttarli per la UI, mentre il resto dell'applicazione
deve poter essere scritto in Rust.

## Alternative considerate

- **Electron:** ecosistema enorme e comportamento uniforme tra piattaforme,
  ma include un intero Chromium (consumo di RAM e dimensione del binario) e
  non mi avvicina a Rust e al low level.
- **Qt / GTK native:** molto leggeri, ma richiederebbero di abbandonare Vue e
  il know-how web che ho già.
- **Editor interamente nativo (es. GPU rendering in Rust):** massimo controllo
  e prestazioni, ma complessità troppo alta per un primo progetto Rust.

## Decisione

Uso Tauri 2: backend in Rust, UI in una webview fornita dal sistema operativo.

## Conseguenze

- Binari piccoli e consumo di memoria contenuto.
- Il backend Rust è un punto d'ingresso naturale per imparare programmazione
  di sistema.
- La webview differisce per piattaforma (WebKit su macOS, WebKitGTK su Linux):
  possibili differenze di rendering e di prestazioni da verificare fin dal
  primo prototipo, soprattutto con file grandi.
- Dipendo dalla maturità e dal ritmo di sviluppo di Tauri 2.