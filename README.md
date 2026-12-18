# Santa Tracker Lorenzo

App Android minimale che apre Google Santa Tracker dentro una WebView, senza barra degli indirizzi e senza lanciare Chrome.

## Limitazioni e sicurezza
- La navigazione principale è consentita soltanto a `https://santatracker.google.com`.
- I collegamenti che tentano di aprire altri domini, schemi esterni, finestre o download vengono bloccati.
- Le risorse secondarie necessarie al funzionamento della pagina (per esempio script, immagini e servizi Google) possono comunque essere caricate dalla pagina. Non sono pagine navigabili dall'utente.
- L'app non disabilita Chrome né controlla la navigazione nelle altre app del tablet.
- La compatibilità completa dipende anche dalle modifiche che Google può apportare a Santa Tracker.

## Come ottenere l'APK
Il progetto include una GitHub Action che compila automaticamente l'APK:
1. Crea un repository GitHub vuoto.
2. Carica in quel repository tutti i file di questa cartella.
3. Apri la scheda **Actions** e attendi il completamento di **Build Santa Tracker APK**.
4. Apri l'esecuzione completata e scarica l'artefatto `SantaTrackerLorenzo-debug-apk`.
5. Estrai `app-debug.apk` e trasferiscilo sul tablet Lenovo. Aprilo per installarlo; Android potrebbe chiedere di autorizzare l'installazione da quella sorgente.

Per una distribuzione personale sul tablet è sufficiente la build debug. Non è una versione pubblicata sul Play Store.
