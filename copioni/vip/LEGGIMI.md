# Copioni dei VIP del quartiere

I 129 VIP già scritti (13-16 novembre), copiati il 18/12 dalla pagina «Tutti i reel VIP» (cartella `dati/`):

- `specs.json`: un copione per VIP (testo della voce, scene con le parole-guida, tema, didascalia, domanda finale);
- `nomi.json`: dai nomi interni (`voci:<slug>`, `musica:<file>`, `<pool>:<n>`) ai file stabili del magazzino;
- `parole.json`: i tempi di ogni parola della voce;
- `kit.json`: nomi e colori delle pagine; `materiali.json`: l'elenco dei materiali di ogni VIP.

Li usa `macchina/vip/hf/produci_vip.py` (repository `da-vicino-macchina`) per rimontarli su HyperFrames senza spesa:
voce, musica, foto ed effetti sono già qui, nelle cartelle `voci/`, `musica/`, `immagini/` ed `effetti/`.
