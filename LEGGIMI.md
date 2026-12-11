# Heliophobia Press — sito

## Avvio

Installa Hugo (versione 0.146 o successiva), poi dentro questa cartella:

    hugo server -D

Apri http://localhost:1313 — si aggiorna da solo mentre scrivi.

Per generare il sito da pubblicare:

    hugo

Il risultato finisce in `public/`.

## Scrivere un articolo

    hugo new editoriali/nome-del-pezzo.md

Il file nasce in `content/editoriali/`. In cima c'è il front matter:

    ---
    title: "Titolo"
    date: 2026-09-16
    autore: "Nome"
    firma: "Testo della firma in fondo al pezzo"
    draft: true
    ---

Togli `draft: true` quando è pronto. Con `draft: true` il pezzo si
vede solo in locale (`hugo server -D`), non online.

## Immagini

Mettile in `static/img/`. Nel markdown:

    ![](/img/nomefile.jpg)

Occupano automaticamente tutta la larghezza del foglio bianco,
sbordando oltre i margini del testo.

## Cosa modificare, e dove

- **Colori, larghezze, misura del testo** → le variabili in cima a
  `static/css/main.css`. Sono tutte lì, prime venti righe.
- **Voci della barra verde** → le sezioni `[[menu.main]]` in `hugo.toml`.
- **Marchio in testata** → l'SVG dentro `layouts/baseof.html`.
- **Foto per la firma** → mettila in `static/img/` e aggiungi a `hugo.toml`:

      [params]
        foto = "/img/tuafoto.jpg"

## Struttura

    layouts/baseof.html   testata nera + barra verde + piede
    layouts/home.html     pagina iniziale
    layouts/page.html     singolo articolo
    layouts/section.html  elenco di una sezione
    static/css/main.css   tutto lo stile
    content/              i testi

## Nota sul font

Il sito usa Archivo. Com'e' stato scelto, come sono tarati corpo,
interlinea e misura, e perche' le 80 colonne non ci sono piu':
vedi **Carattere, misura e interlinea** piu sotto.

## La griglia

Il corpo del testo (Archivo) tiene in media ottanta
caratteri esatti. Il font si rimpicciolisce con lo schermo in modo che
le ottanta colonne ci stiano sempre, fino a un minimo leggibile.

La griglia non si vede, ma regge tutto: ogni margine verticale e' un
multiplo esatto di `--riga`. **Se aggiungi stili tuoi, rispetta questa
regola** o il ritmo verticale va fuori fase.

### Immagini

Occupano sempre trentadue righe, cioe' una schermata intera, e tutta
la larghezza del foglio bianco. Sono ritagliate al centro, non scalate:
il formato dell'originale non conta, l'ingombro sulla pagina e' sempre
lo stesso.

    ![](/img/foto.jpg)

Se l'originale e' molto alto o molto stretto, il ritaglio mangia
parecchio: conviene preparare le immagini gia' panoramiche, indicativamente
tre volte piu' larghe che alte.

### Separatore manuale

Dove vuoi dichiarare tu la fine di una schermata:

    {{</* schermata "fine scheda" */>}}

L'etichetta e' facoltativa.

### Le manopole

In cima a `main.css`:

    --corpo      dimensione del testo (si adatta allo schermo)
    --riga       altezza di una riga: tutto il ritmo dipende da questa
    --schermata  righe per schermata (32): e' anche l'altezza delle immagini
    --colonne    larghezza del testo (80ch = 80 caratteri)

## I tre inchiostri del foglio

    nero     #16160F   testo e titoli: la struttura
    indaco   #2B2A8C   grassetto: l'enfasi
    arancio  #FF4A1C   link: quello su cui si clicca

Tre segnali, tre funzioni. Se aggiungi un quarto colore al foglio,
verifica prima che stia dicendo una cosa che gli altri tre non dicono.

I titoli restano neri di proposito: sono gia' distinti da maiuscoletto,
spaziatura e aria sopra. Colorarli toglierebbe all'indaco il significato
di "qui c'e' un accento" per ridurlo a decorazione.

## Metterlo su GitHub

Il repo pubblico contiene i sorgenti, non il sito compilato: ci pensa
GitHub a ricostruirlo a ogni push, con il flusso in
`.github/workflows/pages.yml`.

    git init
    git add .
    git commit -m "Primo commit"
    git branch -M main
    git remote add origin https://github.com/TUONOME/NOMEREPO.git
    git push -u origin main

Poi, una volta sola, su GitHub:

1. Settings > Pages > Source: scegli **GitHub Actions** (non "Deploy from
   a branch"). Senza questo passaggio il flusso gira e fallisce in fondo.
2. Sempre in Settings > Pages, metti il dominio in "Custom domain" e
   salva. **Fallo prima di toccare il DNS**, non dopo: dichiararlo qui
   per primo impedisce a chiunque altro di rivendicare quel nome su
   Pages.
3. Solo adesso, su Porkbun, i record DNS. Poi torna qui e spunta
   "Enforce HTTPS" (compare dopo qualche minuto, quando Let's Encrypt
   ha emesso il certificato).

Il flusso prende l'indirizzo del sito da GitHub, non da `hugo.toml`:
finche' il dominio non e' attivo il sito funziona su nome.github.io, e
quando lo attivi passa al dominio da solo. Non devi cambiare niente.

### Le bozze

Se vuoi tenere un pezzo fuori dal sito senza spostarlo di repo, mettigli
nel front matter:

    draft: true

Hugo lo ignora in compilazione. Resta pero' visibile nel repo: se la
bozza deve essere davvero privata, quella e' la ragione per tenerla
nell'altro repo.

Per vederla in locale mentre ci lavori:

    hugo server -D

## Sfondo

Il piano di mogano del tavolo su cui sta la macchina da scrivere:
`static/img/mogano.png`, un tassello da 512 px ripetuto, 64 KB. Nero
pieno con la fibra appena accennata. E' un'immagine ferma, non
un'animazione.

La fibra e' costruita con sole sinusoidi di frequenza intera: qualunque
cosa fatta cosi' si richiude da sola ai bordi del tassello, quindi la
ripetizione non ha giuntura. Con una fotografia di legno non si
potrebbe, e la giunta si vedrebbe a ogni ripetizione. Verificato: su una
pagina alta 1400 px il salto di luminosita' piu' forte fra due righe
vale 2,5 su 255, e cade dove c'e' una fibra, non sul bordo del tassello.

Si rigenera con `legno.py`. I due parametri che contano sono `forza`
(quanto la fibra schiarisce verso il mogano) e `pori_forza` (quanto
scuriscono i trattini). Alzandoli si vede di piu', ma da li' in poi
comincia a vedersi anche la ripetizione.

Lo sfondo si vede nei margini laterali, dietro la testata e sotto il
piede: il foglio bianco e' opaco e copre il centro. Su telefono il
foglio arriva ai bordi e non si vede quasi niente.

Prima c'era una grana neutra, `grana-piu.png`. Il file e' rimasto nel
repo ma non lo usa piu' nessuno.

## Carattere, misura e interlinea

Archivo, da Google Fonts. Prima era Anonymous Pro, monospaziato.

Il corpo e' `clamp(12.5px, 1.95vw, 14.7px)`. I 14,7 px non sono una
riduzione: Archivo ha la x molto piu' grande, e 14,7 px di Archivo si
leggono come i 17 di Anonymous Pro. A parita' di altezza della x il
confronto e' onesto; il corpo nominale, da un carattere all'altro, non
vuol dire niente.

`--riga` e' `--corpo * 1.19`, cioe' 17,5 px a corpo pieno. Era 23,3.
Regge perche' Archivo ha le code corte: ascendente della d piu'
discendente della p fanno 1,72 volte l'altezza della x, cioe' 13,3 px,
che dentro 17,5 ci stanno con margine. Era la misura decisiva: fra
quaranta caratteri provati, Archivo ha le code piu' corte dopo un solo
monospaziato.

### Le 80 colonne: tre larghezze, come sul carrello

Su una macchina da scrivere il carrello tiene 80 colonne, ma i fermi del
margine stanno piu' dentro, e il blocco battuto e' piu' stretto. Le 80
colonne sono la capacita' della macchina, non la lunghezza della riga.
Il sito fa lo stesso, con tre larghezze annidate:

    --colonne   la carta, 80 colonne del monospaziato
    --testo     il blocco battuto, 80 caratteri medi di Archivo
    --rientro   quanto i fermi stanno dentro: (colonne - testo) / 2
    --margine   dal bordo della carta all'inizio del carrello
    --bordo     dal blocco battuto al bordo della carta

A corpo pieno: carta 832 px, carrello 706, blocco battuto 494.

`--colonne` e' `--corpo * 48` perche' il monospaziato avanza di 0,6 em:
80 x 0,6 = 48. `--testo` e' `--corpo * 33.6` perche' un testo italiano in
Archivo avanza in media 0,42 em: 80 x 0,42 = 33,6.

**Le 80 colonne restano verificabili.** Un blocco di codice e' largo
esattamente `--colonne`: ottanta caratteri ci stanno da bordo a bordo,
l'ottantunesimo sborda. C'e' un righello nell'articolo di esempio.
Per questo `pre` torna a `box-sizing: content-box`: il padding deve
stare fuori dalle ottanta colonne, non mangiarsele.

`--bordo` e' la misura con cui sborda tutto cio' che deve toccare la
carta: immagini a schermata intera, immagini al vivo, didascalie. Dove
nel CSS vedi `--bordo` e non `--margine`, e' per quello.

Su schermo stretto `--rientro` va a zero: il foglio e' gia' stretto
quanto lo schermo, e rientrare ancora lascerebbe un filo di testo.


### Perche' il blocco e' piu' stretto della carta

Un testo italiano in Archivo occupa il 23% in meno di Anonymous Pro a
parita' di leggibilita'. Alla larghezza di prima la riga avrebbe tenuto
centoventi caratteri, troppi per una lettura lunga.

Invece di stringere la carta ho stretto il blocco battuto e lasciato
crescere il bianco intorno. Il foglio resta sugli 832 px come prima,
quindi la testata e la macchina da scrivere in fondo, che sono tarate
sulla larghezza del foglio, non si sono mosse di un pixel.

Ne' `--margine` ne' `--rientro` sono multipli di riga, ed e' voluto:
solo i margini **verticali** devono cadere sulla griglia. Il padding del
foglio e' `calc(var(--riga) * 2) var(--bordo)` — verticale sulla
griglia, orizzontale libero.

### Giustificato

`text-align: justify` con `hyphens: auto`. **Le due cose vanno insieme**:
senza sillabazione il giustificato apre buchi fra le parole, e in
italiano le parole sono lunghe. La lingua la dichiara `<html lang="it">`,
cosi' il browser spezza secondo le regole italiane.

Titoli, didascalie e firma restano allineati a sinistra: su poche parole
il giustificato non ha niente da distribuire e si limita a sgangherare.

### Righe per schermata

`--schermata` e' passato da 24 a 32. Con la riga piu' bassa servono piu'
righe per fare la stessa altezza: 32 x 17,5 = 560 px, come prima erano
24 x 23,3 = 559.

## Immagini

Tre disposizioni. In tutte e tre l'altezza e' un numero intero di righe,
cosi' il testo sotto resta in fase con la griglia di base.

**Schermata intera.** Una normale immagine markdown: `![](/img/x.jpg)`.
Larga quanto il foglio, alta 24 righe, ritagliata al centro. Prepara
immagini panoramiche, circa 3:1.

**Mezza schermata.** Larga uguale, alta 12 righe: taglia la pagina a meta'
invece di riempirla.

    {{< mezza src="/img/x.jpg" >}}Didascalia{{< /mezza >}}

**Al vivo con testo intorno.** Tocca il bordo del foglio da un lato, il
testo le scorre accanto con due righe di stacco.

    {{< lato src="/img/x.jpg" lato="destra" righe="12" >}}Didascalia{{< /lato >}}

    lato    sinistra | destra            (predefinito: destra)
    righe   altezza in righe di griglia  (predefinito: 12)
    largo   terzo                        (senza, e' meta' colonna)
    alt     testo alternativo            (senza, usa la didascalia)

La didascalia puo' andare a capo quanto vuole: ogni sua riga e' alta una
riga di griglia, quindi il conto torna comunque.

Sotto i 760 px le immagini al vivo tornano a tutta larghezza: su telefono
il testo accanto a un'immagine finirebbe in un filo di spazio illeggibile.

I titoli `h2` e `h3` ricominciano sempre sotto un'immagine, non le si
affiancano mai.

## La macchina da scrivere in fondo

`static/img/macchina.png`, 133 KB. Il foglio bianco del sito e' la carta
infilata nel rullo: in fondo alla pagina la carta dell'immagine lo
continua e si vede da dove esce.

Perche' il bianco continui senza scalino servono tre numeri, tutti
misurati sull'immagine e non scelti:

    la carta dentro l'immagine e' larga il 61,9%
      -> l'immagine va 1/0,619 = 1,6155 volte il foglio del sito.
         La macchina sporge dai due lati, come una macchina vera e' piu'
         larga del foglio che ci infili. Ai lati si taglia: la cornice
         ha overflow hidden, cosi' non fa scorrere la pagina.

    la carta scende per l'8,2% dell'altezza
      -> di tanto l'immagine risale sopra il foglio, cosi' i due bianchi
         si sovrappongono invece di accostarsi.
         0,082 x 0,41658 x 1,6155 = 0,0552 della larghezza del foglio.

    la carta e' centrata allo 0,502 e non allo 0,500
      -> transform: translateX(-0.232%). Senza, il bordo bianco fa un
         gradino di tre pixel nel punto della giunzione.

Sotto i 760 px il foglio arriva ai bordi e non c'e' niente da allineare:
la macchina sta nella finestra e la striscia di carta si nasconde
(`margin-top: -8.2%`), cosi' il rullo tocca direttamente il fondo del
foglio. Allineandola come sul desktop si taglierebbero le mani.

Il pezzo e' stato generato da un'IA con il prompt in `prompt-pronto.txt`,
poi corretto: la carnagione era pesca (35 gradi di tinta) contro il
crema dello scrittore (54 gradi), e la carta era crema invece che
bianca. Spostata la tinta di 18 gradi e sbiancata la carta, le due
illustrazioni sembrano della stessa mano.
