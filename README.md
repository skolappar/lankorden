# Länkorden

Länkorden is a learning app for children on [Skolappar](https://www.skolappar.org).

## Play it

**https://lankorden.skolappar.org/** – free, no account, works on a tablet, a phone and a computer.
In the catalogue: https://www.skolappar.org/app/lankorden

> Två engelska satser med en lucka emellan: välj det bindeord som gör att de hänger ihop – orsak, följd, motsats eller tid. Åk 7–9.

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

Två engelska satser med en lucka emellan: välj det bindeord som gör att de hänger ihop – orsak, följd, motsats eller tid. Åk 7–9.

![Länkorden](public/kort.png)

**Spela:** https://lankorden.skolappar.org · **På Skolappar:** [skolappar.org/app/lankorden](https://www.skolappar.org/app/lankorden) · öppen källkod (MIT)

## Om appen

Länkorden visar två engelska satser med en lucka emellan och fyra bindeord att välja mellan.
Bara ett av orden gör att hela texten hänger ihop och blir sann – barnet måste läsa båda satserna
och avgöra vilken relation de har till varandra innan det trycker.

Tre nivåer med tio uppgifter var, i svenska med uppläsning av både satsparet och förklaringen:

- Nivå 1 – orsak och följd: because, since, so, therefore.
- Nivå 2 – motsats: but, however, although.
- Nivå 3 – tid och tillägg: while, meanwhile, afterwards, moreover, also, when.

Rätt svar fyller luckan med ordet och förklarar på svenska varför relationen är just den. Fel svar
kostar ingenting: efter ett fel kommer en ledtråd och barnet provar igen; stjärnan delas ut för
steg som klarades på första försöket. Varje nivå avslutas med antal stjärnor, antal rätt av tio och
knappar för nästa nivå eller omspel.

Läroplanskoppling, engelska åk 7–9: ”Hur sammanbindande ord och andra uttryck används för att skapa
struktur och språkligt sammanhängande helheter.” (Skolverket, Lgr22.)

Ingen inloggning, inga cookies, inga utgående länkar och inga annonsnätverk. Allt som sägs står
också skrivet på skärmen, och appen har ett synligt ljudreglage. Uppgifterna är testade i 1024×768,
768×1024, 390×844 och 1440×900 med noll scroll i båda riktningarna.

## Läroplanen

Länkorden följer Lgr22 och tränar det här centrala innehållet:

- **Engelska, åk 7–9 – Lyssna och läsa – reception:** Hur sammanbindande ord och andra uttryck används för att skapa struktur och språkligt sammanhängande helheter. (EN.7-9.2.8)

## Om Skolappar

Länkorden är en av apparna på [Skolappar](https://www.skolappar.org) – enkla pedagogiska appar som föräldrar bygger för att göra lärande tillgängligt för alla barn. Apparna följer svensk läroplan (Lgr22), är gratis att använda och är öppen källkod. Länkorden körs på [Shipholm](https://shipholm.com), som driftar appar på servrar i EU.

## Kör lokalt

Vanlig HTML, CSS och JavaScript utan byggsteg. Servera mappen med valfri webbserver:

```bash
cd public && python3 -m http.server 8080
```

Det finns också en `Dockerfile` för att köra appen i en container.

## Bygg en egen app

Koppla din AI-agent (Claude, ChatGPT, Cursor med flera) till `https://www.skolappar.org/mcp`. Agenten får byggguiden, färdiga startmallar, maskoten Kotten och kontrollerna, och den skickar in den färdiga appen för granskning.

Appen kan publiceras var som helst med en publik https-adress. [Shipholm](https://shipholm.com) är gjort för det: agenten publicerar i ett steg, varje push till `main` blir en ny version och appen körs i Europa.

## Licens

Koden är öppen källkod under MIT-licensen – se [LICENSE](LICENSE).

## Verify

`node verify.cjs` – runs the app's own checks.

## License

MIT – free to use, share and change. See [LICENSE](LICENSE).
