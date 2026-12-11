---
title: "Trent'anni di mod di Doom"
date: 2026-12-11
autore: "Michelangelo Orabona"
copertina: "/img/doom-copertina.jpg"
copertina_alt: "Una pianta di livello in stile automap"
firma: "Michelangelo Orabona. Progetto giochi da tavolo e GDR, e scrivo di quello che capita mentre lo faccio."
---

Il 10 dicembre 1993 id Software mette in rete la versione shareware di
Doom. Sei settimane dopo, il 26 gennaio 1994, un tale di nome
Brendon Wyber pubblica un programma che permette di costruirci
dentro livelli nuovi. Non era previsto che succedesse cosi' presto, e
non era previsto che fosse un estraneo a farlo. Da li' in poi non si e'
piu' fermato niente.

![Mappa di un livello](/img/doom-mappa-1.jpg)

## Il formato che apre la porta

La cosa interessante e' che id aveva lasciato la porta socchiusa apposta.
John Carmack aveva progettato le viscere del motore perche' i giocatori
potessero allungare le mani dentro: i dati del gioco non stavano
nell'eseguibile ma in un file a parte, con un'estensione che nel
documento di progetto originale sta per **Where's All the Data?** — dov'e'
tutta la roba. Un WAD.

Non e' un dettaglio tecnico, e' una decisione. Mettere livelli, grafica
e suoni in un contenitore separato significa che chiunque capisca come e'
fatto quel contenitore puo' sostituirne il contenuto **senza toccare il
programma e senza scrivere una riga di codice**. Nel 1993 era una
stranezza. Oggi e' il modo normale in cui funziona mezza industria.

Chi capi' come era fatto il contenitore fu Matt Fell, che scrisse e
diffuse le *Unofficial Doom Specs*: la documentazione del formato,
ricavata guardando i byte. Sono quelle specifiche a rendere possibile il
programma di Wyber. Il primo strumento per modificare Doom non nasce da
id: nasce da qualcuno che ha letto un file abbastanza a lungo da capirlo.

## Due strumenti e una generazione

{{< lato src="/img/doom-mappa-2.jpg" lato="destra" righe="16" >}}Un livello visto dall'editor: stanze, corridoi, e niente altro{{< /lato >}}

DEU, il programma di Wyber, passa quasi subito di mano. Raphael Quinet
ne guida lo sviluppo, Steve Bareman scrive il manuale e il tutorial, e
l'ultima versione esce il 21 maggio dello stesso anno: quattro mesi di
vita per uno strumento che ha insegnato a centinaia di persone cosa sia
un settore, un vertice, una linea a doppio lato.

Il 19 giugno 1994 arriva il secondo pezzo. Greg Lewis pubblica DeHackEd,
che fa una cosa diversa e piu' sfacciata: **non modifica i dati, modifica
l'eseguibile**. Cambia i numeri scritti dentro il programma — quanti
danni fa un proiettile, quanta vita ha un mostro, quale sprite usa, con
che velocita' si muove. Con DEU cambi la stanza; con DeHackEd cambi le
regole.

Messi insieme, i due aprono una possibilita' che nel 1994 non ha ancora
un nome. Il nome lo inventa Justin Fisher quando, nello stesso anno,
pubblica **Aliens TC**: un Doom in cui non c'e' piu' niente di Doom.
Livelli nuovi, mostri nuovi, armi nuove, suoni nuovi, l'ambientazione di
un film al posto dell'inferno. Nel titolo c'e' la sigla *TC*, *total
conversion*, e da li' in avanti quella parola significa questo per tutti.

{{< mezza src="/img/doom-mappa-3.jpg" >}}Le conversioni totali rifanno tutto, tranne il motore{{< /mezza >}}

## Il 23 dicembre 1997

Per quattro anni la comunita' lavora sul contenuto ma non puo' toccare il
motore. Il tetto e' quello del 1993: i limiti di memoria, i difetti, le
cose che il codice non sa fare restano li' dove sono.

Poi, il 23 dicembre 1997, id Software pubblica il codice sorgente di
Doom — quello della versione Linux — con una licenza che consente solo
l'uso senza fini di lucro. Il sorgente di Doom II segue sei giorni dopo.
Il 3 ottobre 1999 Carmack autorizza la ripubblicazione sotto **licenza
GPL**, e a quel punto non e' piu' un regalo: e' software libero, e chi lo
modifica puo' distribuire quello che ottiene.

La differenza fra le due date e' la differenza fra guardare e costruire.
Con la prima licenza puoi studiare il motore; con la seconda puoi
pubblicare il tuo.

## I motori della comunita'

Il 1998 e' l'anno in cui esplode tutto. Il 6 marzo esce la prima versione
di **ZDoom**. Il 12 febbraio era uscito Doom Legacy. In primavera arriva
**Boom**, scritto da TeamTNT — un gruppo nato nel 1994 da una lista di
posta per mappatori, che a febbraio 1995 contava gia' un centinaio di
iscritti.

Boom merita una riga in piu' perche' ha una filosofia dichiarata, e le
filosofie dichiarate sono rare. I suoi obiettivi erano: qualita'
professionale, correzione dei difetti, rimozione dei limiti del Doom
originale, strumenti nuovi per chi costruisce — **mantenendo pero' la
stessa sensazione e lo stesso spirito del motore di partenza**. Non
voleva essere un motore migliore: voleva essere lo stesso motore senza i
suoi inciampi. L'ultima versione, la 2.02, esce il 22 ottobre 1998, e il
sorgente l'anno dopo.

{{< lato src="/img/doom-mappa-4.jpg" lato="sinistra" largo="terzo" righe="12" >}}Ogni port ha allargato un limite diverso{{< /lato >}}

Quella scelta pesa ancora adesso. Oggi "compatibile Boom" e' una
categoria: descrive un livello che usa gli allargamenti di Boom e
nient'altro, e quindi gira su quasi tutto. Dall'altra parte c'e' la
discendenza di ZDoom, che ha preso la strada opposta — scripting,
pendenze, effetti, tutto cio' che il 1993 non sapeva fare — e che il 30
agosto 2005 produce **GZDoom**, il port con cui si fanno oggi le cose
piu' spinte.

Trent'anni dopo la comunita' e' divisa in due scuole che non si
combattono: chi lavora dentro il vincolo e chi lavora oltre.

## Una premiazione come memoria

Nel 2004 Doomworld comincia a pubblicare i **Cacowards**, premi annuali
per le mod migliori dell'anno. Escono il 10 dicembre, il compleanno di
Doom. La prima edizione viene numerata "undicesima", contando a ritroso
gli anni in cui il premio non esisteva: una civetteria che pero' dice una
cosa vera, cioe' che quando il premio nasce ha gia' dieci anni di roba
alle spalle da recuperare.

Il punto dei Cacowards non e' premiare. E' **tenere il conto**. Senza di
loro trent'anni di lavoro amatoriale sarebbero un archivio di file senza
gerarchia e senza storia; con loro c'e' un filo che va dal 1994 a oggi e
che si puo' seguire.

Nel 2011 vince, fra i modificatori di gioco, **Brutal Doom** di Sergeant
Mark IV: non aggiunge livelli, riscrive il modo in cui il gioco si sente
sotto le mani. Nel 2023 vince **MyHouse**, di Steve Nelson, pubblicato il
3 marzo di quell'anno. E' un livello solo, per Doom II, su GZDoom, e
racconta una casa che non smette di cambiare pianta mentre ci cammini
dentro — un horror costruito con un motore del 1993 e trent'anni di
strumenti sopra.

## Cosa insegna

Doom non e' sopravvissuto perche' era bello. Sono sopravvissuti decine di
giochi belli del 1993, e nessuno di quelli ha una premiazione annuale nel
2026.

E' sopravvissuto perche' il formato dei dati era separabile, perche'
qualcuno ha documentato quel formato senza chiedere permesso, e perche'
quattro anni dopo chi lo possedeva ha deciso di regalare il motore
invece di seppellirlo. Tre scelte, due delle quali prese da id e una
contro id.

Se progetti qualcosa che vuoi duri, la lezione non e' "fai un bel gioco".
E' **lascia qualcosa che gli altri possano aprire**.

## Fonti

- Doom Wiki, *Doom source code*, *Boom*, *Timeline of source port
  releases*, *Timeline of utility releases*, *Cacowards*, *My House*,
  *List of notable WADs* — doomwiki.org
- Wikipedia, *Doom modding*, *Doom (1993 video game)*, *Doom engine*,
  *TeamTNT*, *Cacowards*, *MyHouse.wad*
- Internet Archive, *Doom (Source Code) (GPL Version)*, 3 ottobre 1999
