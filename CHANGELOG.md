# Changelog

## v62

- Ogni pulsante di esportazione scarica solo quello che dice il suo nome.
  Soluzione, rami colorati ed etichette restano sullo schermo e non finiscono
  più nei file, qualunque casella sia accesa. I sei file escono identici a
  parità di labirinto.
- Bollini di partenza, arrivo e tappe proporzionali alla cella invece che a
  misura fissa, e semitrasparenti: prima su un labirinto piccolo erano più
  larghi del corridoio che dovevano indicare.

## v61

- La soluzione non viene più disegnata dentro i file esportati, tranne che nel
  file della soluzione.

## v60

- Riparata l'esportazione sulle griglie grandi. Oltre i 268 milioni di pixel il
  canvas del browser non produce più niente, e il salvataggio falliva in
  silenzio: su 200×200 servivano 355 milioni. Ora la scala scende quel tanto
  che basta a starci dentro e l'avviso dice a che misura è uscito il file.
- Nuovo pulsante SVG: vettoriale, nessun limite di dimensione.
- Nessuna esportazione fallisce più senza dire perché.

## v59

- Costruzione animata: il labirinto compare una diagonale per volta, dal fondo
  verso la camera. Spenta di default, con durata regolabile da 1 a 30 secondi e
  un pulsante per rifarla senza rigenerare.

## v58

- "Solo scale verso camera" viene rispettato anche dalla riparazione dei
  corridoi nascosti e dall'abbassamento a mano. Prima il vincolo nasceva
  nell'assegnazione delle quote e nessuno lo rimetteva dopo.

## v57

- I blocchi abbassati a mano si accendono in verde appena cliccati, prima che
  parta il calcolo, e restano segnati.

## v56

- Zoom e inquadratura non si spostano più a ogni rigenerazione.

## v55

- Comando per abbassare a mano il blocco che copre un corridoio, cliccandoci
  sopra. Funziona sul volume, non sul pavimento.

## v54

- La riparazione punta alla piena visibilità invece di fermarsi a un terzo di
  cella scoperta.

## v53

- La riparazione dei corridoi nascosti si rifà quando cambiano camera, altezza
  livello o bordi: era calcolata per una camera sola e muovendola non valeva
  più.

## v52

- Partenza, arrivo e tappe si riportano in proporzione quando cambiano colonne
  e righe.

## v51

- Riparazione mirata dei corridoi nascosti: misura quali celle del percorso
  sono coperte e abbassa il blocco che le copre, senza toccare il resto del
  terreno.
