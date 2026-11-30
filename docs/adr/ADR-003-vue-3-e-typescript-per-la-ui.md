# ADR-003: Vue 3 e TypeScript per la UI

- **Stato:** Accepted

## Contesto

Tauri permette di usare qualunque framework web per l'interfaccia. Uso già
Vue e Nuxt, quindi posso concentrare l'apprendimento su Rust invece che
imparare allo stesso tempo anche un nuovo framework frontend.

## Alternative considerate

- **React:** ecosistema più ampio, ma non lo conosco bene.
- **Svelte / Solid:** più leggeri, ma richiederebbero di imparare un nuovo
  framework in parallelo a Rust.
- **JavaScript senza TypeScript:** meno attrito iniziale, ma la tipizzazione
  è importante per l'API dei plugin e per i tipi condivisi con il core.

## Decisione

Vue 3 con TypeScript e Vite per la UI.

## Conseguenze

- Partenza rapida sulla parte che già conosco.
- Un ecosistema TypeScript condivisibile con l'SDK dei plugin.
- La UI gira in una webview: la reattività e la gestione di file grandi
  vanno misurate, non date per scontate.