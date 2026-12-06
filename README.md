# ✈️ Turbo Wings

Gioco arcade 2.5D in un unico file HTML (canvas, nessuna dipendenza, nessun build).
Pilota un aeroplanino cartoon, passa negli anelli delle mongolfiere, evita ostacoli e temporali e atterra sulla pista.

## Come si gioca

| Azione | Tastiera | Touch |
|---|---|---|
| Muovi (su, giù, sinistra, destra) | Frecce / WASD | Stick virtuale: tocca la metà sinistra dello schermo e trascina (compare dove appoggi il dito) |
| **Turbo (overburn)** | `Shift` (tieni premuto) | Pulsante TURBO |
| **Capriola laterale** | `Q` / `E`, `X`, doppio tocco `←` `→` | Pulsante CAPRIOLA |
| **Freno + paracadute** (a terra) | `Spazio` o `↓` | Pulsante FRENO |
| Pausa / Suono | `P` / `M` | Pulsanti in basso a sinistra |
| Parti / riparti | `Invio` | Pulsante |

### Regole
- **Vita:** scende con gli urti. Sotto il 75% il motore fa fumo nero, sempre più denso. A 0% l'aereo si schianta.
- **Anelli** sotto le mongolfiere: +100 punti. Con il turbo +150, con la capriola +50 di stile.
- **Chiavi inglesi** col paracadute: riparano il 25% di vita (se sei già al 100% danno 20 punti).
- **Stormi di uccelli:** −50 punti.
- **Montagne e palazzi:** −40% di vita. **Terreno fuori pista:** −30%.
- **Temporali:** compare una colonna gialla di avviso, poi cade il fulmine. Se ti colpisce per 5 secondi perdi velocità, il motore va a scatti ed esce fumo bianco.
- **Turbo:** più veloce, ma consuma il serbatoio (si ricarica da solo). Si spegne da solo nell'avvicinamento alla pista.
- **Capriola:** per ~0,6 s sei invulnerabile e scatti di lato. Schivare un ostacolo in capriola dà +25 punti. Ricarica 1,8 s.
- **Atterraggio:** scendi sulla pista (aiutati con gli anelli azzurri), poi premi **FRENO**: si apre il paracadute. Se superi la fine pista perdi vita. 1-3 stelle in base alla vita residua.

**Da telefono:** il layout si adatta allo schermo (anche molto largo come l'iPhone in orizzontale) e HUD, stick e pulsanti si ingrandiscono automaticamente. Per toglierti la barra del browser su iPhone: Condividi → *Aggiungi a schermata Home*, poi apri il gioco dall'icona.

**Da telefono (comandi):** gioca in orizzontale (in verticale compare un avviso per ruotare). Il tasto ⛶ attiva lo schermo intero. A terra, tirando lo stick verso il basso si frena.

## Giocare in locale

Basta aprire `index.html` nel browser. In alternativa:

```bash
python3 -m http.server 8000
# poi apri http://localhost:8000
```

## Pubblicare su GitHub Pages

1. Crea un repository e carica questi file sul branch `main`.
2. Vai in **Settings → Pages → Build and deployment → Source** e scegli **GitHub Actions**.
3. Ad ogni push su `main` il workflow `.github/workflows/pages.yml` pubblica il gioco su `https://<utente>.github.io/<repo>/`.

(In alternativa: Source = *Deploy from a branch*, branch `main`, cartella `/ (root)`.)

## Indicizzazione
Il gioco non vuole essere indicizzato: `index.html` ha i meta `robots` con `noindex, nofollow` e c'è un `robots.txt` che blocca i crawler. (Il `robots.txt` funziona solo se il sito è alla radice del dominio, ad esempio `utente.github.io`; per un repository di progetto vale il meta tag.)

## Struttura

```
index.html                    # tutto il gioco (HTML + CSS + JS)
GAME_DESIGN.md                # design del gioco e parametri da regolare
.github/workflows/pages.yml   # deploy automatico su GitHub Pages
robots.txt                    # blocca i crawler
LICENSE                       # MIT
```

## Note tecniche
- Rendering canvas 2D con proiezione prospettica semplice (camera dietro l'aereo); tutta la grafica è disegnata con codice, niente immagini.
- Audio sintetizzato con WebAudio.
- Il record si salva in `localStorage`.
- Il font [Fredoka](https://fonts.google.com/specimen/Fredoka) viene caricato da Google Fonts; se non disponibile si usa un font di sistema.

## Licenza
MIT, vedi [LICENSE](LICENSE).
