# similFranz Saturimetro

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.24064777.svg)](https://doi.org/10.5281/zenodo.24064777)

Parte dell'**ecosistema similFranz** · [tutti gli strumenti](https://franz8787.github.io/similfranz/) · 🇬🇧 [Read in English](README.en.md)

**Quel vecchio iPod touch® 4 nel cassetto ha ancora un turno da fare.**

Diventa un saturimetro da simulazione: SpO₂, polso, pletismografia e allarmi, che comandi dal tuo telefono.
Lo metti in tasca e lo porti dove serve: in sala, in reparto, al prossimo corso.

<p align="center">
  <img src="docs/img/saturimetro_in_mano.jpg" width="420" alt="Il saturimetro similFranz vero, acceso in mano: SpO2 96, polso 78, curva pletismografica e sensore da dito collegato">
</p>

> **Solo per la simulazione sanitaria.** Non è un dispositivo medico, non misura nulla: mai su pazienti.

## In breve

| | |
|---|---|
| **Ti serve** | un iPod touch di 4ª generazione (A1367, iOS 6.1.x), il tuo telefono, un Mac® o un PC Linux® per la prima installazione |
| **Facoltativo** | una stampante 3D per il guscio, il sensore da dito di un vecchio saturimetro |
| **Impegno** | 🟡 medio · un pomeriggio · richiede il jailbreak |
| **Costo** | l'iPod che hai già, circa 60 g di PLA, 4 inserti e 4 viti. Un saturimetro da simulazione commerciale costa intorno ai 1.300 € |
| **Rete** | nessuna: il telefono fa da hotspot, l'iPod fa tutto il resto |

## Che cosa fa

- **Si comporta come quello vero.** Il valore compare dopo qualche secondo di ricerca, il tono del polso scende con
  la saturazione, gli allarmi lampeggiano e suonano con la loro priorità.
- **Un vero sensore da dito.** Il guscio ha l'ingresso per il cavo di una sonda recuperata: il partecipante la applica
  come farà in reparto.
- **La regia nel palmo della mano.** Inquadri il QR sull'iPod® e il browser del telefono diventa la console: SpO₂ e
  polso subito o con una transizione fino a 2 minuti, ritmo irregolare, bassa perfusione, tempo di ricerca del polso.
- **Sempre aggiornato.** Quando esce una versione nuova, la console te lo dice e la installa sull'iPod con un tocco.

<p align="center">
  <img src="docs/img/app_schermo.png" width="24%" alt="Schermo del saturimetro sull'iPod: SpO2 97 in azzurro, curva pletismografica, polso 77 in verde e limiti di allarme">
  <img src="docs/img/app_abbinamento_qr.png" width="24%" alt="Pagina Abbinamento diretto sull'iPod: QR code, PIN e i tre passi per collegare il telefono">
  <img src="docs/img/console_paziente.png" width="24%" alt="Console sul telefono, scheda Paziente: accensione e sonda in alto, cursori di SpO2 e polso, tempo di transizione e pulsante Applica">
  <img src="docs/img/console_saturimetro.png" width="24%" alt="Console sul telefono, scheda Saturimetro: silenzia allarmi e tempo di rilevamento dopo l'applicazione della sonda">
</p>

## Avvio in quattro passi

1. [Sblocca l'iPod](docs/01-jailbreak.md): uno strumento gratuito, una volta sola.
2. [Installa l'app](docs/02-installazione.md): un comando dal computer, la prima volta. Poi si aggiorna dal telefono.
3. [Stampa e monta il guscio](docs/03-stampa-montaggio.md): due pezzi, un piatto solo. E se vuoi, il bumper in TPU.
4. [Porta lo scenario in sala](docs/04-uso-col-telefono.md): hotspot, QR code, e si parte.

**Non ti va di usare il Terminale?** Con [Claude Code](https://www.anthropic.com/claude-code) collega l'iPod già
sbloccato e scrivi: *"Installa il saturimetro similFranz da https://github.com/Franz8787/similfranz-saturimetro"*.

## Da dove partire

| Voglio… | Leggi |
|---|---|
| sbloccare l'iPod | [docs/01-jailbreak.md](docs/01-jailbreak.md) |
| installare l'app | [docs/02-installazione.md](docs/02-installazione.md) |
| stampare e montare il guscio | [docs/03-stampa-montaggio.md](docs/03-stampa-montaggio.md) |
| usarlo in un corso, tasti e tocchi | [docs/04-uso-col-telefono.md](docs/04-uso-col-telefono.md) |
| aggiornarlo dal telefono | [docs/02-installazione.md](docs/02-installazione.md#aggiornamenti-dal-telefono-con-un-tocco) |
| modificarlo o fare la mia versione (anche senza Mac) | [docs/sviluppo.md](docs/sviluppo.md) |

## Ce n'è uno in ogni cassetto

Tra il 2010 e il 2013 Apple® ha venduto oltre 50 milioni di iPod touch, e per gran parte di quel periodo il modello in
vendita era proprio la 4ª generazione. Se il tuo non c'è, lo trovi sull'usato a poche decine di euro. La batteria non è
più quella di una volta, ma uno scenario non dura una giornata: anche un'ora di autonomia è già tanto.
E ogni iPod che torna in sala è un dispositivo in meno tra i rifiuti elettronici.

<p align="center"><img src="docs/img/kit_completo.jpg" width="400" alt="Cornice e scocca appena stampate, l'iPod touch 4 e il sensore da dito di un saturimetro dismesso"></p>

<sub>Fonti: 100 milioni di iPod touch a maggio 2013 ([AppleInsider](https://appleinsider.com/articles/13/05/30/apples-ipod-touch-reaches-100-million-sales-milestone));
oltre 45 milioni a settembre 2010, stima Asymco ([MacRumors](https://www.macrumors.com/2010/09/06/total-ipod-touch-sales-estimated-at-over-45-million/));
date della 4ª generazione ([Wikipedia](https://en.wikipedia.org/wiki/IPod_Touch_(4th_generation)));
rifiuti elettronici ([Global E-waste Monitor 2024, UNITAR](https://unitar.org/index.php/about/news-stories/press/global-e-waste-monitor-2024-electronic-waste-rising-five-times-faster-documented-e-waste-recycling)).</sub>

## Fallo tuo

Costruiscilo, adattalo ai tuoi scenari e racconta che cosa hai migliorato:
apri una [issue](https://github.com/Franz8787/similfranz-saturimetro/issues) o proponi una modifica.
**Non serve un Mac per fare la tua versione**: fai un *Fork*, modifica su GitHub® e pubblica una *Release*,
GitHub compila l'app da solo ([come si fa](docs/sviluppo.md#fai-la-tua-versione-senza-mac)).

Nell'ecosistema anche il [monitor-defibrillatore per iPad](https://github.com/Franz8787/similfranz-monitor)
e quello [per Android](https://github.com/Franz8787/similfranz-monitor-android).

## Come citarlo

Usalo liberamente in un corso, un poster, una tesi o un articolo: è nato per questo. La citazione è pronta con il
pulsante **Cite this repository** (file [`CITATION.cff`](CITATION.cff)); ogni versione è archiviata su
[Zenodo](https://zenodo.org) con un DOI permanente che punta sempre all'ultima versione.

> Palmisano, F. (2026). *similFranz Saturimetro: un iPod touch 4 riusato come saturimetro da simulazione
> per la formazione sanitaria*. Zenodo. https://doi.org/10.5281/zenodo.24064777

## Licenze, marchi e responsabilità

- Codice (`app/`): [GNU GPL v3](LICENSE): chi distribuisce una versione modificata ne rende disponibile il codice con
  la stessa licenza. Modelli 3D (`stampa3d/`): [CC BY-NC 4.0](stampa3d/LICENSE): stampali, modificali e condividili
  citando l'autore, senza venderli.
- Software e modelli forniti «così come sono», senza garanzie. Il jailbreak lo fai sul tuo dispositivo, sotto la tua
  responsabilità: il progetto rimanda agli strumenti pubblici e non distribuisce file di Apple.
- Progetto indipendente, non affiliato, sponsorizzato né approvato dai titolari dei marchi citati né da alcun produttore
  di dispositivi medici o di simulazione.
- Apple®, iPod®, iPod touch®, iPhone®, Mac®, macOS®, Finder®, iTunes®, Xcode® e Safari® sono marchi di Apple Inc.,
  registrati negli Stati Uniti e in altri Paesi. IOS è un marchio o marchio registrato di Cisco negli Stati Uniti e in
  altri Paesi, usato su licenza. GitHub® è un marchio di GitHub, Inc.; Wi-Fi® di Wi-Fi Alliance; Linux® di Linus
  Torvalds; Android™ di Google LLC; Claude™ di Anthropic, PBC. Gli altri nomi appartengono ai rispettivi titolari.

Idea, scelte cliniche e didattiche, design e prove sul campo: **ilFranz** ([Francesco Palmisano](https://orcid.org/0009-0009-9368-0212)),
formatore di simulazione con il cacciavite sempre a portata di mano. Codice, guide e modelli 3D sviluppati con l'aiuto
di Claude Code, sotto la sua guida e con la sua verifica. © 2026
