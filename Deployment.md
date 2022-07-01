## Heroku

Voor het deployen van mijn applicatie heb ik Heroku gebruikt. _'Heroku is een platform waarmee developers applicaties volledig in de cloud kunnen bouwen, uitvoeren en bedienen.'_ Heroku ondersteunt daarnaast ook nog veel programmeer talen.

**Gebruik**

Voor het gebruik van Heroku heb ik eerst een account aangemaakt. Vervolgens heb ik een deel van de Getting Started The Heroku CLI gevolgd voor het installeren van Heroku. Na het installeren van Heroku moest ik vervolgens een app aanmaken en beginnen met deployen. Hiervoor heb ik de uitleg CLI gevolgd uitleg gevolgd onder het kopje _'Deploy'_.

## Installatie

Open je terminal en voer in:

1. $ brew tap heroku/brew && brew install heroku
2. $ heroku login

Tijdens het installeren kwam ik ook nog een error tegen. Deze heb ik uiteindelijk opgelost door Xcode te downloaden.
Bronnen: https://devcenter.heroku.com/articles/heroku-cli

## Deploy

1. $ heroku login
2. $ git add .
3. $ git commit -am "make it better"
4. $ git push heroku master

Bij het deployen van mijn app ben ik een aantallen keer error tegengekomen error:510 en error:503. 1 van de eerste error had ik opgelost door dit regeltje code "const port = process.env.PORT || 3000" aan te passen. Bij de tweede error had ik wat fouten in mijn code waardoor het deployen niet werkte. De derde error heb ik nog steeds niet kunnen oplossen...

Voor het oplossen van de errors, keek ik vooral naar filmpjes op Youtube over de errors. Hierin werden vaak de meest voorkomende beginnersfouten besproken en opgelost. Ook hielp het om je logs te bekijken via de command $ heroku logs --tail om te kijken wat voor specifieke error je had.

**De twee fouten waar die ervoor zorgde dat mijn deployment niet lukte waren:**

1. ENV Variables niet in Heroku gezet.
2. De code in mijn server.js van de error pagina, zat niet helemaal onderin het bestand.

Bronnen: https://devcenter.heroku.com/articles/heroku-cli

## ENV Variables

Om de deployment te laten werken op Heroku moest ik nog ENV variables is Heroku zetten. Mijn ENV variables in mijn .env bestand moest ik op Heroku bij settings en reveal config. vars neerzetten

<img width="167" alt="Schermafbeelding 2022-07-01 om 11 47 10" src="https://user-images.githubusercontent.com/90140769/176870978-78a9cdbd-9fc4-4863-8247-716ab679ce16.png">
<img width="290" alt="Schermafbeelding 2022-07-01 om 11 49 31" src="https://user-images.githubusercontent.com/90140769/176871287-8d665a1e-3da8-47b3-b998-b224e150dd39.png">



