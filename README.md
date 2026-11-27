# Kasta pinnarna

Fyra halva pinnar kastas. De som landar på rygg räknas — med fingret, en i taget — och antalet blir
steg på en stig av tolv stenar. Kotten har en egen pjäs och turas om, men ingen kan förlora.

Spelet är **yutnori** (윷놀이), det koreanska nyårsspelet, gjort för barn 4–7 år.

- `index.html` — enda sidan, allt ritas i canvas.
- `app.js` — motor, layout, röst- och ljudanrop, testkrok `window.__kp`.
- `ljud/` — 24 mp3 från Shipholms `speak` (röst `omni`, fart 0.9) + `roster.txt` med meningarna.
- `kotten.js` — maskoten (samma fil som i de andra apparna), `sma-ljud.js` — tyst pet-lager.

## Regler (så som appen spelar dem)

| Pinnar på rygg | Steg | Extra kast |
|---|---|---|
| 0 (alla på mage, *mo*) | 5 | ja |
| 1 (*do*) | 1 | nej |
| 2 (*gae*) | 2 | nej |
| 3 (*geol*) | 3 | nej |
| 4 (*yut*) | 4 | ja |

Barnet trycker på kastknappen, räknar de pinnar som ligger på rygg genom att röra vid dem, och
trycker sedan på den sten som lyser. Pjäsen hoppar dit ett steg i taget medan rösten räknar. Tolv
stenar, sedan fest. Fångstregeln (att slå ut motståndaren) är borttagen; när Kotten är framme först
säger hon "Jag väntar på dig!" och barnet får gå klart själv.

## Testkrok

```js
__kp.start()          // nytt spel
__kp.kastaMed(n)      // kast med exakt n pinnar på rygg (0–4)
__kp.pinne(i)         // rör vid pinne i
__kp.sten(i)          // tryck på sten i
__kp.state()          // läge, positioner, träffytor, fel
```

## AI

Texten, röstens meningar och spelets uppbyggnad skrevs med AI när spelet byggdes och ligger färdiga
i appen. Inget skickas till någon AI när barnet spelar, inget barns data lämnar enheten och barnet
kan därför aldrig få ett oväntat svar.

## Publicering

`bash verktyg/publicera.sh kastapinnarna` (eget repo `enzotown/kastapinnarna`), och eftersom kontot
har 50 av 50 appar ligger den live som undermapp till hubben:
`hubben/kastapinnarna/` → https://spel.shipholm.dev/kastapinnarna/ (publiceras med
`bash verktyg/publicera.sh spel hubben`).
