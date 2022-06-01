# Version Control

**Git, hoe gebruik ik Github?**

Toen ik voor het eerst met Github werkte, moest ik een personal acces token nummer aanmaken voordat ik verder kon. Deze code had ik toen niet goed aangemaakt waardoor ik steeds niet verder kon. Na een tijdje had ik de code weer opnieuw aangemaakt met de juiste instellingen en kon toen verder gaan met het uploaden van files naar mijn github.

Na elke aanpassing op mijn werk, push ik het werk naar mijn Github. Dit doe ik met de terminal in Visual Studio Code. Ik werkte eerst in de terminal van mijn Mac, maar al gauw merkte ik dat dit niet fijn werkte, omdat je dan iedere keer weer naar je repository map moest gaan. In de les werd uiteindelijk ook een tip meegegeven om in de terminal van je code editor te werken. Deze tip had ik toen opgevolgd en ik merkte al gauw dat ik het een stuk fijner vond werken. Eenmaal ik de terminal gebruikte ik de volgende commands om mijn bestanden te pushen naar github:

1. Git pull
2. Git status
3. Git add .
4. Git commit -m"..."
5. Git push

In het begin wist ik niet dat je eerst 'git pull' moest invoeren voordat je je werk ging pushen naar je github🙈. Dit zorgde er dan ook voor dat ik een conflict kreeg. Daarnaast had ik eerst ook voor elk vak een ander repository aangemaakt wat ook niet heel handig was😶. Dit heb ik dus uiteindelijk allemaal lopen veranderen naar 1 repository waar al mijn files in stonden voor de drie vakken van PT.

Ook gebruik ik de terminal om mijn ejs pagina's bij te werken. Na elke verandering in mijn code werk ik het weer bij in mijn terminal en refresh ik de localhost:3000 server. De command die ik hiervoor gebruik is

- npm start

# Local Dev Environment

**Visual Code Studio**

De code editor die ik gebruik is VS Code. Deze code editor heb ik ook voor de andere technische vakken gebruikt uit het eerste en tweede jaar. Ik heb dus verder nooit een andere code editor gebruikt. Daarnaast gebruiken ook veel klasgenoten VS Code en veel mensen in tutorials gebruiken ook VS Code. De kleurenthema in VSC die ik al standaard gebruik is 'dark+ (default dark). 

In VSC gebruik ik ook nog de extension _'EJS Language Support'_. Dit was een stuk fijner voor het schrijven van code in je ejs bestanden. Tijdens het schrijven van je code werden er opties gegeven van code die je vervolgens kon selecteren en niet zelf volledig uit hoefde te schrijven. Dit zorgt ervoor dat je minder snel fouten in je code maakt en dat je sneller klaar bent.

<img width="1401" alt="extensie" src="https://user-images.githubusercontent.com/90140769/168484137-4300e9cd-c34e-476a-bcc7-b745eb508d44.png">


**Terminal**

Ik gebruikte eerst de terminal op mijn mac. Deze terminal had toen nog geen enkele thema alleen een witte achtgrond en zwarte letters. Een klasgenoot merkte vervolgens op dat mijn terminal niet heel overzichtelijk was en raadde toen aan om een kleurenthema (https://ohmyz.sh/) te installeren. Na het installeren van deze thema merkte ik al gauw dat het een stuk overzichtelijker was, doordat bijvoorbeeld errors, mapjes en je commands al in verschillende kleuren werden weergeven.

<img width="1022" alt="kleurenthema" src="https://user-images.githubusercontent.com/90140769/168484127-6963ee52-6e7f-4ecd-ab38-0b0efc5f1dc2.png">

# Linters and Standards

**Eslint Lint**

Ik heb voor Eslint gekozen als linter om te gebruiken voor mijn werk. Eslint heeft een paar goede voordelen namelijk:

1. ESLint vindt snel problemen in je code en kan ze ook automatisch snel voor je oplossen (Voorbeeld: syntax en stylistsic errors). 
2. 'Enforce code style'
3. _"Can help you write better code by enforcing best practices."_
4. _"Makes sure everybody codes in the same ‘dialect’"_

Eslint heb ik via de terminal geïnstalleerd met de user guide _'Getting started'_ van https://eslint.org/. Na het installeren moest ik Eslint ook nog configureren, dit heb ik ook in de terminal gedaan met de command "npm init @eslint/config". Bij het vinden van problemen en errors voer ik de command _"npm run lint ...."_ in. Nadat ik dit heb gedaan verschijnt er een heel overzicht van de fouten in mijn code per regel en bestand. Ik heb dus geen extensie gebruikt van VSC om Eslint te installeren. Verder lees je hieronder de inhoud van het Eslint package.

- Framework: react (kan goed gecombineerd worden met Express, bekend om Virtual Dom Feature)
- Waar wordt mijn code ingerunt?: browser, node (code wordt ook gebruikt in localserver:3000, dus ook gekozen voor browser)  
- Framework: React (goed voor node.js)                
- Styleguide: airbnb (wordt het meest gebruikt in de werled)
- Format config: JSON

Bronnen: slides week 3 dlo, https://eslint.org/ , https://blog.cloudanalogy.com/how-to-improve-your-javascript-code-quality-with-eslint/ , https://enlear.academy/5-best-javascript-style-guides-640485e7b630 , https://www.crowdbotics.com/blog/most-compatible-frontend-backend-framework-pairings

**Prettier**

Ik heb _'Prettier'_ gekozen om te gebruiken als format om de volgende redenen:

1. Prettier is fijn om te gebruiken als je in een team werkt.
2. Styleguide
3. Verandert de structuur van je css naar een overzichtelijkere structuur, maar niet de code zelf.
5. Support veel codeertalen.
6. Voorkomt dat de gebruiker fouten maakt.

Bronnen: https://prettier.io/docs/en/install.html , https://www.youtube.com/watch?v=Gmz27agvLYg, https://enlear.academy/eslint-vs-prettier-57882d0fec1d

**SASS**



# Deployment

**Heroku**

Voor het deployen van mijn applicatie heb ik Heroku gebruikt. _'Heroku is een platform waarmee developers applicaties volledig in de cloud kunnen bouwen, uitvoeren en bedienen.'_ Heroku ondersteunt daarnaast ook nog veel programmeer talen.

**Gebruik **

Voor het gebruik van Heroku heb ik eerst een account aangemaakt. Vervolgens heb ik een deel van de Getting Started The Heroku CLI gevolgd voor het installeren van Heroku. Na het installeren van Heroku moest ik vervolgens een app aanmaken en beginnen met deployen. Hiervoor heb ik de uitleg CLI gevolgd uitleg gevolgd onder het kopje _'Deploy'_.

Installatie

1. $ brew tap heroku/brew && brew install heroku
2. $ heroku login

Tijdens het installeren kwam ik ook nog een error tegen. Deze heb ik uiteindelijk opgelost door Xcode te downloaden.
Bronnen: https://devcenter.heroku.com/articles/heroku-cli

Deploy

1. $ heroku login
2. $ git add .
3. $ git commit -am "make it better"
4. $ git push heroku master

Bij het deployen van mijn app ben ik een aantallen keer error tegengekomen error:510 en error:503. 1 van de eerste error had ik opgelost door dit regeltje code "const port = process.env.PORT || 3000" aan te passen. Bij de tweede error had ik wat fouten in mijn code waardoor het deployen niet werkte. De derde error heb ik nog steeds niet kunnen oplossen...

Voor het oplossen van de errors, keek ik vooral naar filmpjes op Youtube over de errors. Hierin werden vaak de meest voorkomende beginnersfouten besproken en opgelost. Ook hielp het om je logs te bekijken via de command $ heroku logs --tail om te kijken wat voor specifieke error je had.
Bronnen: https://devcenter.heroku.com/articles/heroku-cli
