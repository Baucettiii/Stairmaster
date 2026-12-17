# Stairmaster

**[Apri Stairmaster](https://baucettiii.github.io/Stairmaster/)**

Generatore di labirinti isometrici in un file solo. Si può usare dal link qui
sopra oppure scaricare [`stairmaster.html`](stairmaster.html) e aprirlo con un
doppio clic: niente installazione, niente server, niente connessione. Tutto il
programma sta dentro quel file, e scaricato funziona anche senza rete.

Il labirinto nasce su più livelli collegati da scale, disegnato in proiezione
isometrica. Serve a produrre immagini da stampare, da risolvere a mano o da dare
in pasto a un modello grafico che ci disegni sopra una scena.

## Cosa sa fare

**Il labirinto.** Griglia fino a 200×200, fino a 40 livelli di quota, tortuosità
regolabile, cortili lasciati vuoti fra i corridoi, piazzole larghe, sagoma
caricata da immagine per ritagliarlo in una forma qualsiasi. Partenza, arrivo e
fino a tre tappe si piazzano cliccando sul disegno.

**I corridoi nascosti.** In isometrico un blocco vicino e alto può coprire il
corridoio dietro, e una soluzione che passa dietro un muro non si legge. Il
programma misura quali celle sono coperte e abbassa il blocco che le copre
finché la strada buona è tutta in vista, senza toccare il resto del terreno.
Dove non ci arriva da solo c'è il comando per abbassare a mano il blocco che
dà fastidio, cliccandoci sopra.

**Le esportazioni.** PNG su fondo bianco o trasparente, SVG vettoriale senza
limiti di risoluzione, e quattro file separati e perfettamente sovrapponibili:
solo la soluzione, solo i rami colorati, solo le superfici calpestabili, solo la
grana del terreno. Ogni pulsante scarica esattamente quello che dice, qualunque
cosa sia accesa sullo schermo.

**La costruzione animata.** Il labirinto può comparire una diagonale per volta,
dal fondo verso la camera, per farne dei filmati.

## Formati e stampa

La tela si può vincolare ad A4 verticale o orizzontale con un margine a scelta,
oppure lasciare libera. Sulle griglie molto grandi il PNG supera il limite di
dimensione del canvas dei browser: in quel caso la scala si riduce da sola
quel tanto che basta, e l'avviso in basso dice a che misura è uscito il file.
Per la stampa grande conviene comunque l'SVG, che non ha nessun limite.

## Versioni

La versione è scritta in alto a sinistra nel pannello. `stairmaster.html` è
sempre l'ultima; le precedenti stanno nei tag di questo repository.

Il cambiamenti di ogni versione sono in [CHANGELOG.md](CHANGELOG.md).

## Licenza

Apache 2.0, vedi [LICENSE](LICENSE).
