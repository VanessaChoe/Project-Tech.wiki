# Linters and Standards

## Formatter

**Wat is een format?**

Een format zorgt ervoor dat je code er overal consistent uitziet door rules op te zetten. Consistentie in je code zorgt ervoor dat je zelf makkelijk door je code kunt kijken, maar ook iemand anders. Daarnaast is het ook fijn om een format te gebruiken als je in een team werkt, omdat iedereen anders codeert. Door een format te gebruiken en rules op te zetten zorg je ervoor dat de code die iedereen schrijft in 1 consistente stijl wordt overgezet waar je verder aan werkt.  

**Voorbeelden van formatters:**

**1. Prettier**

Voordelen:

1. Prettier is fijn om te gebruiken als je in een team werkt.
2. Styleguide.
3. Verandert de structuur van je css naar een overzichtelijkere structuur, maar niet de code zelf.
5. Support veel codeertalen.
6. Voorkomt dat de gebruiker fouten maakt.
7. Je kan zelf rules bepalen / configureren.
8. Makkelijk en snel om te installeren en te gebruiken.

**2. [Beautifier](https://codebeautify.org/)**

Je hebt ook websites waar je bijvoorbeeld de code van je JavaScript of json file kopieert en plakt in een soort van _'validator'_. Deze runt de door jouw gekozen code en laat een mooie versie ervan zien. Beautify doet dit voor json files.

Een voorbeeld van zo'n een website is Beautifier. Deze website is gericht op JavaScript bestanden. 

<img width="1440" alt="Schermafbeelding 2022-06-30 
<img width="1440" alt="Schermafbeelding 2022-06-30 om 22 09 27" src="https://user-images.githubusercontent.com/90140769/176769425-5a443fdd-fc3c-44eb-bcd4-ef8d6ce3be5e.png">
om 22 09 27" src="https://user-images.githubusercontent.com/90140769/176768997-a407dfbe-c465-4a4f-958c-c24b0f43c464.png">


## Linters

**Wat is een Linter?**

Linter is een tool die code analyseert op (stylistische) errors en bugs. De Linter geeft dit aan zodat de gebruiker zijn code weer kan aanpassen. Dit zorgt voor consistentie in je code.

Welke Linters bestaan er? 

**1. JSLInt**

Voordelen:

1. Je hoeft JSLInt niet weer apart te downloaden en configureren, je kan naar [https://www.jslint.com/](https://www.jslint.com/).

Nadelen:

1. Je kan geen rules bepalen.
2. Moeilijk om de regel te indentificeren die niet werkt.
3. Je moet je code de hele tijd copy/pasten naar de JSLint website, je kan de linter niet runnen.

**2. Eslint Lint**









**Linter die ik heb gekozen**

Ik heb voor Eslint gekozen als linter om te gebruiken voor mijn werk. Eslint heeft een paar goede voordelen namelijk:

1. ESLint vindt snel problemen in je code en kan ze ook automatisch snel voor je oplossen (Voorbeeld: syntax en stylistsic errors). 
2. 'Enforce code style'
3. _"Can help you write better code by enforcing best practices."_
4. _"Makes sure everybody codes in the same ‘dialect’"_

**Hoe heb ik ESlint toegepast in mijn project?**

1. Eslint heb ik als eerst via de terminal geïnstalleerd met de user guide _'Getting started'_ van https://eslint.org/. 

Hieronder de inhoud van het Eslint package.

- Framework: react (kan goed gecombineerd worden met Express, bekend om Virtual Dom Feature)
- Waar wordt mijn code ingerunt?: browser, node (code wordt ook gebruikt in localserver:3000, dus ook gekozen voor browser)  
- Framework: React (goed voor node.js)                
- Styleguide: airbnb (wordt het meest gebruikt in de werled)
- Format config: JSON

2. Na het installeren moest ik Eslint ook nog configureren, dit heb ik ook in de terminal gedaan met de command `npm init @eslint/config`. 

Ik heb dus geen extensie gebruikt van VSC om Eslint te installeren

3. Na het configureren kon ik beginnen met het runnen van Eslint met de volgende command `npm run lint`.
4. Vervolgens verscheen er een heel overzicht van de fouten in mijn code per regel en bestand. 

<img width="1437" alt="Schermafbeelding 2022-06-30 om 06 47 12" src="https://user-images.githubusercontent.com/90140769/176750796-b4122a89-28c7-40a6-be56-93b9b8a7999e.png">
bestand. 

De fouten die ik voornamelijk kreeg waren de tabwidths. In mijn .prettierrc file heb ik een rule aangegeven dat de tabwidth 2 moet zijn. Alle tabs gaf de Linter vervolgens aan als error (zie de vergelijkbare fouten als: 'Expected indentation of 4 spaces but found 8).

Daarnaast kreeg ik ook te zien dat ik rond de 200 errors had. Doordat ik `npm run lint` invoerde in de terminal, runde mijn Eslint al mijn files. Onder andere het mapje 'node_modelus'. Door dit probleem op te lossen had ik een .eslintignore file aangemaakt en daarin mijn node_modules ingezet, zodat het map werd genegeerd tijdens het runnen van de linter.

Bronnen: slides week 3 dlo, https://eslint.org/ , https://blog.cloudanalogy.com/how-to-improve-your-javascript-code-quality-with-eslint/ , https://enlear.academy/5-best-javascript-style-guides-640485e7b630 , https://www.crowdbotics.com/blog/most-compatible-frontend-backend-framework-pairings