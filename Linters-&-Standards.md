# Linters and Standards

## Linters

**Wat is a Linter?**

Linter is een tool die code analyseert op (stylistische) errors en bugs. De Linter geeft dit aan zodat de gebruiker zijn code weer kan aanpassen. Dit zorgt voor consistentie in je code.

Welke Linters bestaan er? 



**Eslint Lint**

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

Formatter

**Prettier**

Ik heb _'Prettier'_ gekozen om te gebruiken als format om de volgende redenen:

1. Prettier is fijn om te gebruiken als je in een team werkt.
2. Styleguide
3. Verandert de structuur van je css naar een overzichtelijkere structuur, maar niet de code zelf.
5. Support veel codeertalen.
6. Voorkomt dat de gebruiker fouten maakt.

Bronnen: https://prettier.io/docs/en/install.html , https://www.youtube.com/watch?v=Gmz27agvLYg, https://enlear.academy/eslint-vs-prettier-57882d0fec1d



