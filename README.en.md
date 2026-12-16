# similFranz Pulse Oximeter

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.24064777.svg)](https://doi.org/10.5281/zenodo.24064777)

Part of the **similFranz ecosystem** · [all the tools](https://franz8787.github.io/similfranz/) · 🇮🇹 [Leggi in italiano](README.md)

**That old iPod touch® 4 in the drawer still has one more shift to work.**

It becomes a simulation pulse oximeter: SpO₂, pulse rate, plethysmography and alarms, all driven from your phone.
Put it in your pocket and take it wherever you need it: the sim lab, the ward, your next course.

<p align="center">
  <img src="docs/img/saturimetro_in_mano.jpg" width="420" alt="The real similFranz oximeter, switched on and held in hand: SpO2 96, pulse 78, pleth wave and finger sensor attached">
</p>

> **For healthcare simulation only.** It is not a medical device and measures nothing: never on patients.

## At a glance

| | |
|---|---|
| **You need** | a 4th-generation iPod touch (A1367, iOS 6.1.x), your phone, a Mac® or a Linux® PC for the first installation |
| **Optional** | a 3D printer for the case, the finger sensor from an old pulse oximeter |
| **Effort** | 🟡 medium · an afternoon · requires a jailbreak |
| **Cost** | the iPod you already own, about 60 g of PLA, 4 inserts and 4 screws. A commercial app-driven simulation oximeter costs around €1,300 |
| **Network** | none: your phone is the hotspot, the iPod does the rest |

The app and the detailed guides are in Italian.

## What it does

- **Behaves like the real thing.** The value appears after a few seconds of searching, the pulse tone drops with the
  saturation, alarms flash and sound by priority.
- **A real finger sensor.** The case has an inlet for the cable of a salvaged probe: the participant applies it just as
  they will on the ward.
- **The control station in the palm of your hand.** Scan the QR code on the iPod® and your phone's browser becomes the
  console: SpO₂ and pulse instantly or with a transition of up to 2 minutes, irregular rhythm, low perfusion, pulse
  search time.
- **Always up to date.** When a new version is out, the console tells you and installs it on the iPod with one tap.

<p align="center">
  <img src="docs/img/app_schermo.png" width="24%" alt="Oximeter screen on the iPod: SpO2 97 in cyan, pleth wave, pulse 77 in green and alarm limits">
  <img src="docs/img/app_abbinamento_qr.png" width="24%" alt="Direct pairing page on the iPod: QR code, PIN and the three steps to connect the phone">
  <img src="docs/img/console_paziente.png" width="24%" alt="Phone console, Patient tab: power and probe at the top, SpO2 and pulse sliders, transition time and Apply button">
  <img src="docs/img/console_saturimetro.png" width="24%" alt="Phone console, Oximeter tab: silence alarms and detection time after the probe is applied">
</p>

## Four steps to get started

1. [Jailbreak the iPod](docs/01-jailbreak.md): a free tool, once.
2. [Install the app](docs/02-installazione.md): one command from the computer, the first time. After that it updates from your phone.
3. [Print and assemble the case](docs/03-stampa-montaggio.md): two parts, one build plate. And, if you like, the TPU bumper.
4. [Bring the scenario to the room](docs/04-uso-col-telefono.md): hotspot, QR code, go.

**Not keen on the Terminal?** With [Claude Code](https://www.anthropic.com/claude-code), connect the already
jailbroken iPod and type: *"Install the similFranz pulse oximeter from https://github.com/Franz8787/similfranz-saturimetro"*.

## Where to start

The detailed guides are in Italian.

| I want to… | Read |
|---|---|
| jailbreak the iPod | [docs/01-jailbreak.md](docs/01-jailbreak.md) |
| install the app | [docs/02-installazione.md](docs/02-installazione.md) |
| print and assemble the case | [docs/03-stampa-montaggio.md](docs/03-stampa-montaggio.md) |
| use it in a course, buttons and taps | [docs/04-uso-col-telefono.md](docs/04-uso-col-telefono.md) |
| update it from my phone | [docs/02-installazione.md](docs/02-installazione.md#aggiornamenti-dal-telefono-con-un-tocco) |
| modify it or make my own version (no Mac needed) | [docs/sviluppo.md](docs/sviluppo.md) |

## There's one in every drawer

Between 2010 and 2013 Apple® sold over 50 million iPod touch units, and for much of that time the model on sale was
the 4th generation. If yours isn't there, you'll find one second-hand for a few tens of euros. The battery isn't what
it used to be, but a scenario doesn't last all day: even an hour of battery life is plenty.
And every iPod that comes back to the room is one less device in the e-waste stream.

<p align="center"><img src="docs/img/kit_completo.jpg" width="400" alt="Freshly printed bezel and shell, the iPod touch 4 and the finger sensor from a decommissioned pulse oximeter"></p>

<sub>Sources: 100 million iPod touch by May 2013 ([AppleInsider](https://appleinsider.com/articles/13/05/30/apples-ipod-touch-reaches-100-million-sales-milestone));
over 45 million by September 2010, Asymco estimate ([MacRumors](https://www.macrumors.com/2010/09/06/total-ipod-touch-sales-estimated-at-over-45-million/));
4th-generation dates ([Wikipedia](https://en.wikipedia.org/wiki/IPod_Touch_(4th_generation)));
e-waste ([Global E-waste Monitor 2024, UNITAR](https://unitar.org/index.php/about/news-stories/press/global-e-waste-monitor-2024-electronic-waste-rising-five-times-faster-documented-e-waste-recycling)).</sub>

## Make it yours

Build it, adapt it to your scenarios and tell us what you improved:
open an [issue](https://github.com/Franz8787/similfranz-saturimetro/issues) or propose a change.
**You don't need a Mac to make your own version**: *Fork* it, edit on GitHub® and publish a *Release*,
GitHub builds the app for you ([how](docs/sviluppo.md#fai-la-tua-versione-senza-mac)).

Also in the ecosystem: the [monitor-defibrillator for iPad](https://github.com/Franz8787/similfranz-monitor)
and the one [for Android](https://github.com/Franz8787/similfranz-monitor-android).

## How to cite

Use it freely in a course, a poster, a thesis or a paper: that's what it's for. The citation is ready with the
**Cite this repository** button (file [`CITATION.cff`](CITATION.cff)); every version is archived on
[Zenodo](https://zenodo.org) with a permanent DOI that always points to the latest version.

> Palmisano, F. (2026). *similFranz Saturimetro: un iPod touch 4 riusato come saturimetro da simulazione
> per la formazione sanitaria*. Zenodo. https://doi.org/10.5281/zenodo.24064777

## Licences, trademarks and liability

- Code (`app/`): [GNU GPL v3](LICENSE): anyone who distributes a modified version must make its code available under
  the same licence. 3D models (`stampa3d/`): [CC BY-NC 4.0](stampa3d/LICENSE): print, modify and share them with
  attribution, not for sale.
- Software and models provided "as is", without warranty. You jailbreak your own device at your own risk: the project
  links to public tools and does not distribute any Apple files.
- Independent project, not affiliated with, sponsored or endorsed by the owners of the trademarks mentioned or by any
  medical device or simulation manufacturer.
- Apple®, iPod®, iPod touch®, iPhone®, Mac®, macOS®, Finder®, iTunes®, Xcode® and Safari® are trademarks of Apple Inc.,
  registered in the U.S. and other countries. IOS is a trademark or registered trademark of Cisco in the U.S. and other
  countries and is used under licence. GitHub® is a trademark of GitHub, Inc.; Wi-Fi® of Wi-Fi Alliance; Linux® of Linus
  Torvalds; Android™ of Google LLC; Claude™ of Anthropic, PBC. Other names belong to their respective owners.

Idea, clinical and educational choices, design and field testing: **ilFranz** ([Francesco Palmisano](https://orcid.org/0009-0009-9368-0212)),
simulation educator with a screwdriver always within reach. Code, guides and 3D models developed with the help of
Claude Code, under the author's direction and review. © 2026
