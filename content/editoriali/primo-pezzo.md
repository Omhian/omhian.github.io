---
title: "Il titolo del primo pezzo"
date: 2026-09-16
copertina: "/img/doom-tc.jpg"
copertina_alt: "Una scena western vista in soggettiva"
autore: "Il tuo nome"
firma: "Il tuo nome. Progetto giochi da tavolo e GDR, e scrivo di quello che capita mentre lo faccio."
---

Questo e' il primo paragrafo, e diventa anche l'anteprima negli elenchi.
Il testo e' giustificato e sillabato, e la riga tiene novantacinque
caratteri in media. Sono piu' dei settantacinque che di solito si
consigliano, ed e' voluto: e' lo spazio che serve perche' un'immagine al
vivo lasci accanto a se' una colonna ancora leggibile.

## Un sottotitolo

La griglia non si vede ma c'e': **ogni margine di questa pagina e' un
multiplo esatto dell'altezza di una riga**, quindi il ritmo verticale
resta sempre in fase. Il grassetto e' indaco, cosi' non ruba il posto
ne' al nero del testo ne' all'arancio dei link.

![](/img/esempio.jpg)

Le immagini occupano venti righe, una schermata intera, e tutta la larghezza
del foglio bianco. Sono ritagliate, non schiacciate.

Se vuoi un separatore dove decidi tu, invece che dove cade il conto:

{{< schermata "fine scheda" >}}

E si riparte.

{{< lato src="/img/prova-a.jpg" lato="destra" righe="12" >}}Al vivo sul bordo destro, dodici righe{{< /lato >}}

Questa e' l'immagine al vivo: tocca il bordo del foglio e il testo le
scorre accanto, con due righe di stacco. L'altezza e' sempre un numero
intero di righe, dodici in questo caso, cosi' il testo che riprende
sotto resta esattamente in fase con la griglia di base. La didascalia
aggiunge le sue righe sotto e puo' andare a capo quanto vuole: ogni sua
riga e' alta una riga di griglia, quindi il conto torna comunque.

Il testo continua a fluire finche' l'immagine non e' finita, e poi
torna a occupare tutta la larghezza della colonna senza nessuno scalino.
Puoi anche metterla a sinistra, o stretta a un terzo invece che a meta'.

{{< lato src="/img/prova-b.jpg" lato="sinistra" largo="terzo" righe="8" >}}A sinistra, un terzo, otto righe{{< /lato >}}

Qui e' a sinistra e stretta: utile per un ritratto, per la copertina di
un gioco o per una foto di dettaglio che non merita mezza pagina. Il
testo la avvolge dall'altra parte esattamente come prima.

A schermo stretto, sotto i 760 pixel, tutte e due tornano a tutta
larghezza: su telefono il testo accanto a un'immagine finirebbe in un
filo di spazio illeggibile.

{{< mezza src="/img/prova-b.jpg" >}}Mezza schermata: dodici righe esatte{{< /mezza >}}

E questa e' la mezza schermata. Le immagini normali sono alte venti
righe, cioe' una schermata intera; questa ne occupa dodici e taglia la
pagina a meta' invece di riempirla. Serve quando un'immagine deve dare il
ritmo senza fermare la lettura.

Il codice esce dal blocco battuto e arriva ai bordi del foglio, come le
immagini. Non va a capo: scorre, perche' spezzare una riga di codice la
cambia di senso. Se e' piu' lunga del foglio si trascina di lato.

```
make PDK=sky130A DESIGN=contatore STEP=sintesi ARGS="--clock 100MHz --effort alta"
```
