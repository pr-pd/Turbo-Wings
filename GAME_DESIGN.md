# Turbo Wings — Design del gioco

## Idea
Aereo cartoon visto da dietro, che vola sui 4 assi (su, giù, sinistra, destra). Percorso di ~1:30 minuti verso una pista di atterraggio. Stile ispirato ai cartoni animati per bambini (colori vivaci, linee spesse, personaggio con espressioni), con personaggi e design originali.

## Meccaniche

| Elemento | Comportamento |
|---|---|
| Vita | 0-100%. Sotto 75% fumo nero crescente dai motori. A 0% caduta e schianto. |
| Mongolfiere | Anello sotto la mongolfiera: +100 punti. Urtare il pallone: −8% vita. |
| Chiavi inglesi | Con paracadute, scendono lentamente. +25% vita (o +20 punti se già al 100%). |
| Uccelli | Stormo a V che oscilla lateralmente. −50 punti. |
| Temporali | Due zone (circa 15500-24500 e 35500-44500 unità di distanza). Pioggia, cielo scuro, fulmini con avviso di 0,9 s. Colpito: 5 s di velocità ridotta, motore a scatti, fumo bianco. |
| **Cannoni** | Due cannoni sulle ali, cadenza ~7 colpi/s, colpi dritti davanti con mirino. Uccelli 1 colpo (+30), palazzi 3 colpi (+150), montagne 6 colpi (+200). Distrutti diventano macerie senza collisione. |
| Montagne / palazzi | −40% vita, rimbalzo. Si possono sorvolare (quota max 620). |
| Terreno | Fuori pista −30% vita e rimbalzo. |
| Pista | Dopo 54000 unità. Lunga 3800, larga 280. Velocità di avvicinamento ridotta, anelli guida azzurri. |
| **Pista mancata** | Superata la fine pista in volo: allarme rosso, parte un missile cartoon da un lanciatore a fine pista (visibile in lontananza), mirino sull'aereo, impatto con slow motion e esplosione in aria, palla di fuoco a cartone, onde d'urto, detriti (ali, deriva, tettuccio, motori) con scie di fumo e stelle. Schermata finale "BOOM! PISTA MANCATA". |
| **Restart** | Pulsante ↺ (o tasto `R`) in ogni momento: torna alla schermata iniziale con le istruzioni. A fine partita: "Gioca ancora" o "Istruzioni". |
| Freno | A terra: frena e apre il paracadute. Senza freno la pista non basta. |
| **Turbo (overburn)** | Velocità ×1,55, anelli ×1,5 (150), fiamme grandi e linee di velocità. Consuma 38/s, si ricarica 15/s (4/s se tenuto premuto), si blocca a 0 fino a 25. Disattivato nell'avvicinamento. |
| **Capriola laterale** | 0,65 s di rotazione completa + scatto laterale. Invulnerabile agli urti. Anello in capriola +50, ostacolo schivato +25. Ricarica 1,8 s. |

## Parametri da regolare (in `index.html`)
- `R0`, `RLEN`, `RW`: distanza della pista, lunghezza e larghezza.
- `STORMS`: zone di temporale.
- Velocità base `700` e riduzione in avvicinamento (`230`) nella funzione `update`.
- Danni nelle chiamate a `hurt(...)`.
- Turbo: `1.55` (moltiplicatore), `38` (consumo), `15` (ricarica).
- Capriola: `.65` (durata), `1.8` (ricarica), `330` (scatto laterale).
- Attrito a terra e potenza del freno nel ramo `st==='roll'`.

## Idee future
- Più livelli (notte, neve, mare) e piste diverse.
- Aerei sbloccabili con colori e abilità diversi.
- Pickup di carburante per il turbo.
- Classifica online.
