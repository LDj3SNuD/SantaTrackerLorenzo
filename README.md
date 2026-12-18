# Santa Tracker Lorenzo

App Android minimale che apre Google Santa Tracker dentro una WebView, senza barra degli indirizzi e senza lanciare Chrome.

## Limitazioni e sicurezza
- La navigazione principale è consentita soltanto a `https://santatracker.google.com`.
- I collegamenti che tentano di aprire altri domini, schemi esterni, finestre o download vengono bloccati.
- Le risorse secondarie necessarie al funzionamento della pagina (per esempio script, immagini e servizi Google) possono comunque essere caricate dalla pagina. Non sono pagine navigabili dall'utente.
- L'app non disabilita Chrome né controlla la navigazione nelle altre app del tablet.
- La compatibilità completa dipende anche dalle modifiche che Google può apportare a Santa Tracker.
