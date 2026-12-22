# Darttoernooi & Ranking – S.B.V. Bloemhof

Een web-app om darttoernooien en een ranking voor S.B.V. Bloemhof te organiseren.
De app werkt op computer, tablet en telefoon, is te installeren als app en werkt ook zonder internet.

**Live:** https://jeroenteam.github.io/BloemhofToernooiManager/

## Wat kan de app?

- **Single- en koppeltoernooien** met een poulefase, gevolgd door een winnaars- en een verliezersronde (knock-out)
- **Automatisch indelen** in poules en verdelen over de banen, met schrijvers per wedstrijd
- **Uitslagen invoeren** met live poulestanden en statistieken (180's en 100+ finishes)
- **Pop-up met de volgende wedstrijd** per baan in de knock-outfase
- **Live scorebord** voor de finale
- **Kabelkrant** voor op de tv, die zichzelf bijwerkt
- **Prijzengeld** dat automatisch wordt berekend en verdeeld
- **Ranking** over meerdere speelavonden, met aanwezigheid en puntentelling
- **Invulbladen** om te printen (poules van 4, 5 en 6 teams)
- **Gebruikers en rechten**: beheerders, gebruikers en een gastaccount

## Installeren

- **Android (Chrome):** open de link en kies ⋮ → *App installeren* of *Toevoegen aan startscherm*.
- **iPhone/iPad (Safari):** open de link, tik op *Deel* → *Zet op beginscherm*.
- **Computer (Chrome/Edge):** open de link en klik op het installatie-icoon in de adresbalk.

## Online gedeeld

Alle gegevens (toernooien, rankings, gebruikers en standaardwaarden) worden online opgeslagen in Firebase
en zijn direct zichtbaar op elk apparaat. Je kunt dus met meerdere telefoons tegelijk uitslagen invoeren,
terwijl de laptop en de kabelkrant meteen meelopen. Zonder internet werkt de app gewoon door;
de uitslagen worden verstuurd zodra er weer verbinding is.

## Beveiliging

- Zet nooit wachtwoorden, private keys of geheime API-sleutels in deze repository. Bewaar ze in een `.env`-bestand (staat in `.gitignore`) of, bij GitHub Actions, onder **Settings > Secrets and variables**.
- `package.json` is een lijst van de gebruikte bibliotheken, zodat Dependabot kan waarschuwen bij een bekend lek. Bijwerken moet ook in de app zelf gebeuren, niet alleen in dat bestand.
- De `apiKey` van Firebase is een openbaar projectkenmerk en geen geheim. Wie bij de gegevens mag, bepalen de regels van de database.
