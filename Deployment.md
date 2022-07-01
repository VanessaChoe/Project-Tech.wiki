## Heroku

Voor het deployen van mijn applicatie heb ik Heroku gebruikt. _'Heroku is een platform waarmee developers applicaties volledig in de cloud kunnen bouwen, uitvoeren en bedienen.'_ Heroku ondersteunt daarnaast ook nog veel programmeer talen.

## Installatie

Voordat ik mijn applicatie op Heroku kon zetten, moest ik eerst een account op [Heroku](https://www.heroku.com) maken. Daarna kon de installatie beginnen:

Open je terminal en voer in:

1. `brew tap heroku/brew && brew install heroku`
2. `heroku login`
3. Vervolgens werd de browser geopend met een login button. Hier moest ik op drukken, waardoor je automatisch werd ingelogd.

**Waar ik tegen aan liep:**

Tijdens het installeren kwam ik ook nog een error tegen, die niet veel mensen tegenkwamen. Deze heb ik uiteindelijk opgelost door Xcode te downloaden via de app store.

Bronnen: https://devcenter.heroku.com/articles/heroku-cli

## App Deploy

Na het inloggen via je terminal, moest je de volgende commands invoeren:

1. `git add .`
2. `git commit -am "make it better"`
3. `git push heroku main`
4. Even wachten en je app is gedeployed!

Bij het deployen van mijn app ben ik aantallen keren errors tegengekomen:

- error:510 en error:503. 
- één van de eerste errors had ik opgelost door dit regeltje code `const port = process.env.PORT || 3000` aan te passen. 

Voor het oplossen van de errors, keek ik vooral naar filmpjes op Youtube over de errors. Hierin werden vaak de meest voorkomende beginnersfouten besproken en opgelost. Ook hielp het om je logs te bekijken via de command `heroku logs --tail` om te kijken wat voor specifieke error je had.

**De twee fouten die ervoor zorgde dat mijn deployment niet lukte waren:**

1. ENV Variables niet in Heroku gezet.
2. De code in mijn server.js van de error pagina, zat niet helemaal onderin het bestand.

Bronnen: https://devcenter.heroku.com/articles/heroku-cli

## ENV Variables

Om de deployment te laten werken op Heroku moest ik nog ENV variables is Heroku zetten. Mijn ENV variables in mijn .env bestand moest ik op Heroku bij settings en reveal config. vars neerzetten

<img width="167" alt="Schermafbeelding 2022-07-01 om 11 47 10" src="https://user-images.githubusercontent.com/90140769/176870978-78a9cdbd-9fc4-4863-8247-716ab679ce16.png">
<img width="290" alt="Schermafbeelding 2022-07-01 om 11 49 31" src="https://user-images.githubusercontent.com/90140769/176871287-8d665a1e-3da8-47b3-b998-b224e150dd39.png">



