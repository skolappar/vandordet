# Vänd på ordet

Vänd på ordet is a learning app for children on [Skolappar](https://www.skolappar.org).

## Play it

**https://vandordet.skolappar.org/** – free, no account, works on a tablet, a phone and a computer.
In the catalogue: https://www.skolappar.org/app/vandordet

> Kotten visar mus i bild och säger ordet. Barnet drar en bricka med ett nytt första ljud till ordet och hör ett helt nytt ord bli till — hus, grus, ljus — eller ett som inte är något ord alls. Fyra ord i varje familj, tre familjer.

## About Skolappar

[Skolappar](https://www.skolappar.org) (formerly skolappar.com) is a free catalogue of learning apps for
children, made by parents who build apps for their own children with their AI agents. The apps are open
source: free to play, free to share and free to build on.

## Build your own

Connect your AI agent (Claude, ChatGPT, Hermes, Cursor …) to **`https://www.skolappar.org/mcp`**. It gets the
build guide, ready-made starters, Kotten the mascot and the checks, and it submits the finished app for review.

Publish the app wherever you like:

- **[Shipholm](https://shipholm.com)** is made for it – your agent publishes in one step, a push to `main` is
  the deploy, it runs in Europe and small apps are free. It also gives the app recorded Swedish voices,
  pictures in Skolappar's style and AI of its own.
- **Vercel, Netlify** or any other web host works just as well – Skolappar only needs a public https address.

## About this app

Kotten visar ett ord i bild och säger det. Under bilden står ordet med första ljudet i en
egen ruta, och i bricklådan ligger brickor med första ljud. Barnet drar en bricka till ordet
och hör ett helt nytt ord bli till: **hatt → katt → ratt → natt**.

Spelet tränar **fonembyte** — att byta ut det första ljudet i ett ord — steget efter rim och
stavelser i den fonologiska trappan (Lundberg & Herrlin: "klarar fonembyte"). Bara några
brickor bildar riktiga ord; `p` + `att` blir `patt`, och appen säger vänligt att det inte blev
något ord. Ingen förlust, ingen tidspress, inga minuspoäng.

## Familjerna

| familj | ord |
| --- | --- |
| -us  | mus, hus, grus, ljus |
| -att | hatt, katt, ratt, natt |
| -o   | ko, sko, bo, bro |

Fyra ord per familj, tre familjer, sedan fest där alla tolv ord kan tryckas på och höras igen.
Första ljudet i första familjen är utdraget (m, h, lj, gr) eftersom det är lättare att höra än
korta ljud som t och k.

## Filer

- `index.html` — skal, iPad-metataggar, manifest
- `app.js` — allt spel: canvas, ljud (WebAudio), röst, drag och släpp, testkrok `window.__vo`
- `kotten.js` — figuren (KOTTEN.drawAtFeet)
- `ljud/` — 29 färdiga röstfiler från Shipholm + `lines.js` (mening → fil)
- `sw.js` — cache-first, `kotten-vandordet-v1`
- `icon-180.png`, `icon-512.png`, `delningsbild.png`, `manifest.webmanifest`
- `larare.html` — lärarsida (Lgr22, vad som tränas)

## Testkrok

```js
__vo.start()            // börja spela
__vo.state()            // familj, ord, funna ord, brickor kvar, fel
__vo.apply('k')         // lägg brickan k som om barnet drog den
__vo.dragTo('gr')       // riktig dragning med pointer-händelser
__vo.brick('h')         // brickan h:s position
__vo.skip()             // hoppa vidare till nästa familj
```

Testat i 834×1194 och 1194×834, riktiga PointerEvents, noll JS-fel i `window.__errs`.

## License

MIT – free to use, share and change. See [LICENSE](LICENSE).
