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

### La misura: una larghezza sola

Il testo riempie il foglio, con un margine sobrio intorno.
`--colonne` e' `--corpo * 40`, cioe' **circa 95 caratteri**: un testo
italiano in Archivo avanza in media 0,42 em, e 40 / 0,42 = 95. Se cambi
carattere quel 40 va rifatto, non e' un numero generico.

Le 80 colonne non ci sono piu' e non c'e' niente che le sostituisca: con
un carattere proporzionale le lettere non hanno la stessa larghezza,
quindi contarle non vuol dire niente. C'era un sistema a tre larghezze
annidate che le teneva in vita; faceva piu' danni che altro, in
particolare alle didascalie, ed e' stato tolto.

95 caratteri sono piu' della misura di lettura consigliata, che sta fra
45 e 75. **E' il prezzo delle immagini al vivo**: un'immagine che occupa
un terzo lascia al testo circa 58 caratteri, e sotto i 50 il giustificato
comincia ad aprire buchi. Volendo una colonna piu' stretta, le immagini
al vivo vanno tolte.


### Perche' il foglio si e' stretto

Un testo italiano in Archivo occupa il 23% in meno di Anonymous Pro a
parita' di leggibilita'. Alla larghezza di prima la riga avrebbe tenuto
centoventi caratteri, troppi per una lettura lunga.

Il foglio e' passato da 832 a 692 px. E' una conseguenza, non una
scelta: a 17,5 px di interlinea il corpo deve restare piccolo, e con un
corpo piccolo una colonna larga terrebbe centoventi caratteri. Testata e
macchina da scrivere seguono, perche' sono tarate sulla larghezza del
foglio.

`--margine` non e' un multiplo di riga, ed e' voluto: solo i margini
**verticali** devono cadere sulla griglia. Il padding del foglio e'
`calc(var(--riga) * 2) var(--margine)` — verticale sulla griglia,
orizzontale libero.

### Giustificato

`text-align: justify` con `hyphens: auto`. **Le due cose vanno insieme**:
senza sillabazione il giustificato apre buchi fra le parole, e in
italiano le parole sono lunghe. La lingua la dichiara `<html lang="it">`,
cosi' il browser spezza secondo le regole italiane.

Titoli, didascalie e firma restano allineati a sinistra: su poche parole
il giustificato non ha niente da distribuire e si limita a sgangherare.

### Righe per schermata

`--schermata` e' passato da 24 a **20**: 20 x 17,5 = 350 px. Non e' piu'
una schermata intera, ed e' voluto. Con il foglio sceso a 692 px, 560 px
di altezza facevano un'immagine quasi quadrata che si mangiava la
pagina. A 350 px torna in proporzione, circa 1,7:1.

Le immagini a schermata intera sono ritagliate al centro, non
schiacciate: preparale panoramiche, circa 3:1.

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

## Copertina

Una foto a tutta larghezza in cima all'articolo, su cui il foglio sale
scorrendo. Si accende da sola: basta metterla nel front matter.

```yaml
copertina: "/img/bg00-copertina.jpg"
copertina_alt: "Descrizione per chi non vede l'immagine"
```

Senza `copertina` non cambia niente e il foglio parte come ha sempre
fatto. `copertina_alt` e' facoltativo: senza, l'immagine viene marcata
come decorativa e i lettori di schermo la saltano.

### Come funziona

La foto sta ferma con `position: sticky`. Perche' sticky abbia una
corsa serve che la cassa intorno (`.cima`) sia piu' alta della foto: la
differenza e' esattamente per quanto la foto resta appesa in cima prima
di andarsene.

**L'altezza della copertina non e' un numero fisso.** Segue dalla
larghezza della finestra e dal rapporto dell'immagine, cosi' l'immagine
si vede sempre intera e non viene mai ritagliata:

```css
--copertina-rapporto: 4.05;                              /* il rapporto dell'immagine */
--copertina: calc(100vw / var(--copertina-rapporto));    /* altezza che ne consegue */
--sotto:     calc(var(--copertina) / 3);                 /* il foglio sale di un terzo */
--corsa:     calc(var(--copertina) - var(--sotto));
```

Prima l'altezza era fissa a 18 righe. Su schermo stretto il riquadro
diventava 390x178, cioe' 2,2:1 contro un'immagine 4:1, e `object-fit:
cover` buttava via quasi meta' larghezza della foto. Ora il riquadro ha
sempre lo stesso rapporto dell'immagine e non ritaglia niente.

Misurato a 360, 390, 430, 768, 1280 e 1920 px: **0% ritagliato e 33% di
sovrapposizione** a tutte le larghezze. A 1280 px la fascia viene 316
px, come l'altezza fissa di prima.

Il prezzo e' che su telefono la fascia e' bassa: a 390 px esce 96 px.
E' l'aritmetica di "tutta un'immagine 4:1 larga quanto il foglio". Se
serve piu' presenza sul telefono la strada e' una copertina meno larga,
per esempio 2,5:1, e si cambia solo `--copertina-rapporto`.

Non c'e' piu' nessuna regola a parte per il telefono: la formula e' una
sola per tutte le larghezze.

### Che foto ci vuole

**Il foglio copre la fascia centrale, quindi di una copertina si vedono
solo i due terzi esterni.** Quello che conta va ai lati; il centro si
puo' spegnere, anzi conviene, perche' il bordo bianco del foglio
stacchi. La copertina di prova e' costruita cosi' — vedi
`copertina.py` — ed e' il motivo per cui ha una buca scura in mezzo.

Formato: larga, circa 2400x900. Viene ritagliata al centro in altezza,
non schiacciata.

Occhio a non mettere un'immagine a schermata intera subito dopo il
titolo se l'articolo ha gia' la copertina: diventano due fasce scure
separate da una striscia sottile di bianco, e il foglio sembra rotto.

## Il numero di versione sui file (cache)

Il foglio di stile e l'immagine della macchina sono collegati con un
numero di versione attaccato all'indirizzo:

```html
<link rel="stylesheet" href="/css/main.css?v=e8d232ba28">
```

Il numero sono le prime dieci cifre dell'MD5 del contenuto, calcolate
in compilazione dal partial `v.html`. Cambia quando cambia il file e
non quando si ricompila, quindi non provoca riscaricamenti inutili.

**Perche' serve.** Se l'indirizzo non cambia, il browser il file non lo
riscarica. Safari su iPhone in particolare tiene il foglio di stile per
giorni: si guarda una pagina vecchia convinti che una correzione non
abbia funzionato, si "corregge" una seconda volta una cosa gia'
corretta, e si perde un giro intero. E' successo davvero piu' di una
volta prima che ci fosse questo.

Per aggiungerlo a un altro file statico:

```html
<img src="{{ "img/roba.png" | relURL }}?v={{ partial "v.html" "img/roba.png" }}">
```

L'HTML invece non ha bisogno di niente: GitHub Pages lo serve con una
scadenza breve.

## Anteprime negli elenchi

Negli elenchi (home e pagine di sezione) ogni articolo che ha una
copertina la mostra a lato, ritagliata a quadrato, alternando sinistra
e destra.

Non c'e' niente da scrivere nell'articolo: basta che abbia
`copertina:` nel front matter, la stessa che fa da fascia in cima al
pezzo. Il ritaglio lo fa il CSS con `object-fit: cover`, quindi da
un'immagine 4:1 resta la fascia centrale.

L'anteprima e' alta 11 righe (8 su schermo stretto), quindi cade sulla
griglia come tutto il resto.

### Il testo gira intorno alla foto

La foto e' un **float**, non una colonna di flex. Col flex il testo
restava incolonnato accanto alla foto per tutta l'altezza della voce, e
su schermo stretto gli rimanevano trenta caratteri per riga, giustificati:
voragini fra le parole. Col float il testo gira intorno alla foto e poi
riprende a tutta larghezza sotto, come in un giornale.

Due cose che servono perche' funzioni:

`display: flow-root` sulla voce, se no il float non e' contenuto e il
bordo sotto passa sopra la foto.

`clear: none` sul titolo dell'elenco. `.foglio h2` ha `clear: both`,
perche' nei pezzi i titoli di paragrafo devono scavalcare le immagini
al vivo; nell'elenco quel clear faceva scendere il titolo sotto la
foto, che restava sola con mezza riga di bianco a fianco.

Su schermo stretto l'elenco si allinea a sinistra invece che
giustificato: accanto alla foto restano una trentina di caratteri, e
li' giustificare apre voragini.

### L'alternanza conta solo gli articoli con la foto

Il contatore va avanti **solo** sugli articoli che una copertina ce
l'hanno. Contando tutti, un articolo senza foto in mezzo spezzerebbe
l'alternanza e due di fila finirebbero dalla stessa parte. Per questo
non e' un `nth-child(even)` del CSS ma un conto nel template.

### Un partial solo

`layouts/_partials/elenco.html`. Prima lo stesso markup era copiato in
`home.html` e in `section.html`, e una modifica andava fatta due volte.
Il partial prende un dict: `pagine` e `tipo` (quest'ultimo mostra anche
la sezione accanto alla data, come serve in home dove si mescolano
editoriali e giochi).

### Attenzione alla specificita'

Dentro `.foglio` ci sono due regole generali che hanno morso l'elenco,
ed e' lo stesso errore due volte: una regola nuova scritta con poca
specificita' perde contro una vecchia piu' specifica.

`.foglio img` da' a **ogni** immagine del foglio due margini negativi,
perche' le foto degli articoli sbordino fino al bordo. L'anteprima non
deve sbordare: senza `margin: 0` esplicito succedevano tre cose tutte
insieme, e sembravano tre difetti diversi.

- la foto scivolava a sinistra fuori dal suo link, e lo sfondo verde
  del `:hover` non le stava piu' sotto;
- il margine destro negativo tirava il testo **sotto** la foto quando
  la foto stava a destra;
- il margine sotto sballava l'altezza della voce.

`.foglio ul, .foglio ol` hanno `padding-left: 2ch` per gli elenchi
puntati dentro al testo. Quella regola vale `(0,1,1)`, mentre
`.elenco` da sola vale `(0,1,0)`: vinceva lei, e l'elenco partiva 17 px
dentro. Risolto scrivendo `.foglio .elenco`, che vale `(0,2,0)`.

La morale: quando aggiungi un componente dentro `.foglio`, guarda
prima cosa dicono gia' `.foglio img`, `.foglio ul` e `.foglio a`.

### Il blocco verde dietro la foto

Nato per sbaglio: era lo sfondo `:hover` dei link, che su uno schermo
touch resta attaccato dopo il tap e spuntava fuori storto, piu' grande
della foto e sfalsato verso l'esterno. L'effetto pero' piaceva, quindi
e' stato reso voluto con un `::before`: piccolo (mezza riga), sempre
uguale, e non piu' legato al passaggio del dito.

Lo sfalsamento va verso il **testo**, quindi si specchia quando la foto
passa a destra. Mandandolo sempre nella stessa direzione, sulla voce
con la foto a destra uscirebbe dalla colonna.

### Il riassunto e' tagliato

`{{ .Summary | plainify | truncate 230 }}`. Il riassunto automatico di
Hugo si porta dentro blocchi interi, titoli di paragrafo compresi:
nell'elenco veniva alto il doppio della foto e la voce si sbilanciava.
`plainify` toglie i tag, `truncate` taglia a parola intera.

## La macchina da scrivere in fondo

`static/img/macchina.png`, 133 KB. Il foglio bianco del sito e' la carta
infilata nel rullo: in fondo alla pagina la carta dell'immagine lo
continua e si vede da dove esce.

Perche' il bianco continui senza scalino servono tre numeri, tutti
misurati sull'immagine e non scelti:

    la carta va da x 373,5 a 1578,5 su 1942: larga 1205
      -> l'immagine va 1942/1205 = 1,61296 volte il foglio del sito.
         La macchina sporge dai due lati, come una macchina vera e' piu'
         larga del foglio che ci infili. Ai lati si taglia: la cornice
         ha overflow hidden, cosi' non fa scorrere la pagina.

    la carta piatta e' alta 68 px su 809: l'8,406%
      -> di tanto l'immagine risale sopra il foglio, cosi' i due bianchi
         si sovrappongono invece di accostarsi.
         0,08406 x 0,41658 x 1,61296 = 0,056478 della larghezza del
         foglio, piu' 1 px che copre il bordo di composizione lasciato
         dal transform qui sotto.

    il centro della carta sta a 976, quello dell'immagine a 971
      -> 5 px a destra, cioe' lo 0,2575% della larghezza:
         transform: translateX(-0.2575%).

Prima questi numeri erano 1,6155, 0,0552 e 0,232%, ricavati da un
"61,9%" e da un "8,2%" arrotondati a occhio. Bastavano a far vedere un
paio di pixel di gradino ai bordi, che ingranditi si notavano.

### I due bianchi

La carta disegnata era `#FDFBF9` contro il `#FDFDFB` del foglio: due
unita' su verde e blu. Ma il grosso della differenza non era quello:
**l'immagine aveva alpha 253 e non 255**, quindi la carta si componeva
sul mogano e perdeva altre due unita'. Ricolorata e resa opaca, il
bianco misurato sopra e sotto la giunzione e' lo stesso identico
`(253, 253, 251)`, a 1x e a 2x.

### La carta sul rullo

Prima la carta finiva di netto contro il nero: il foglio del sito
sembrava tagliato, non infilato. Ora prosegue oltre i 68 px, resta in
piena luce fino alla cresta del rullo (y 80) e poi cala in fretta fino
a spegnersi esattamente nel grigio del corpo del rullo (`#2A2824`, y
96). Cosi' il cilindro prosegue sotto la carta senza stacco e resta
leggibile, con le manopole che sporgono ai lati.

Lo script che fa tutto questo e' `carta-macchina.py` fra gli allegati:
rifa' il lavoro partendo dall'immagine originale, quindi i numeri sono
riproducibili e non c'e' niente ritoccato a mano.

Non c'e' piu' una regola a parte per il telefono. Il conto e' lo stesso
ovunque, perche' parte da `--foglio-largo`, che e' la larghezza **vera**
del foglio e non quella massima:

```css
--foglio-largo: min(100%, var(--colonne) + var(--margine) * 2);
```

Su schermo stretto il foglio non arriva al suo massimo, si ferma alla
finestra. Prima il conto usava solo il massimo, quindi su telefono la
macchina veniva calcolata per un foglio piu' largo di quello che c'era
davvero e la carta non combaciava: la striscia disegnata restava al 62%
della finestra mentre il foglio la riempiva tutta.

Ora la macchina viene 1,6 volte la finestra e si taglia ai lati —
restano fuori le manopole del rullo — ma la carta entra nel rullo senza
scalino, che e' il punto. Misurato: a 390, 430, 768 e 1280 px lo scarto
fra bordo del foglio e bordo della carta disegnata sta entro 3 px.

Il pezzo e' stato generato da un'IA con il prompt in `prompt-pronto.txt`,
poi corretto: la carnagione era pesca (35 gradi di tinta) contro il
crema dello scrittore (54 gradi), e la carta era crema invece che
bianca. Spostata la tinta di 18 gradi e sbiancata la carta, le due
illustrazioni sembrano della stessa mano.
