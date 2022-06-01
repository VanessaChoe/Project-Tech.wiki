# Templating engine

**EJS**

Ik heb de template engine EJS gekozen, omdat:

1. De meeste docenten en studenten EJS gebruiken en ik dus voor vragen en voorbeelden makkelijker bij hun terecht kon komen. 
2. EJS is een makkelijk template engine om html te generen.
3. Makkelijk om te debuggen.
4. Simpele template tags.
5. Support Javascript en browser.

Om makkelijker en sneller code te schrijven voor EJS, heb ik nog een EJS extensie gedownload in Visual Studio Code.

Bronnen: https://ejs.co/#about 

**Squirelly**

Voordat ik besloot om EJS te gebruiken, wilde ik eerst Squirelly gebruiken, omdat met name Squirelly een template is die filters support, wat mijn feature is voor dit project. Het nadeel was vooral dat je met Typescript moest werken als je Squirelly zou gebruiken, dus hierdoor viel Squirelly al gelijk af. Daarnaast lukte het installeren van Squirelly mij ook niet, omdat ik de hele tijd errors kreeg.

Bronnen: https://squirrelly.js.org/

# Application structure

**Structuur van mijn applicatie**

1. homepage.ejs

Dit is het beginscherm van de gebruiker. De gebruiker ziet een formulier met twee vragen die er uitendelijk voor zorgen dat er een lijst van Travelbuddy matches uitkomen. 1 vraag over het geslacht en 1 vraag over naar welk continent de gebruiker op vakantie wilt gaan. De data die wordt meegegeven zijn geslacht (man of vrouw) en continenten (7 continenten). 

2. mijnTravelBuddyMatches.ejs

Op deze pagina ziet de gebruiker de matches die uit het formulier zijn gekomen. 

- Match 1 (Button -> chatten) (Button -> verwijderen)
- Match 2 (Button -> chatten) (Button -> verwijderen)
- Match 3 (Button -> chatten) (Button -> verwijderen)

Via deze lijst kan de gebruiker beslissen of hij de match wilt behouden of wilt verwijderen. Door een match te behouden kan de gebruiker bijvoorbeeld chatten met zijn TravelBuddy en zijn TravelBuddy beter leren kennen. Door terug te gaan naar de homepage.ejs kan de gebruiker ervoor kiezen om weer een nieuwe match te maken.

# Database structure

Voor het versturen van Data gebruik ik MongoDB. MongoDB is '... a document database with the scalability and flexibility that you want with the querying and indexing that you need'. MongoDB is te gebruiken op twee verschillende manieren, namelijk op de cloud en server. Voor dit school project, gebruik ik Cloud - MongDB Atlas.

Wat heb ik gedaan om MongoDB te kunnen gebruiken?

1. MongoDB downloaden
2. Cluster maken
4. Ip adressen whitelisten
5. Connection maken
6. Collection maken
7. Data in collection zetten
8. Data renderen op ejs pagina's

Bij het versturen van het formulier komen er matches uit waarvan de data er zo uit kan zien als je bijvoorbeeld voor het geslacht, vrouw hebt gekozen en continent, Europa.

[{
    "image": "images/meisjeEline.png",
    "naam": "Eline",
    "geslacht": "vrouw",
    "continent": "Europa",
    "land": "Italië"
},
{
    "image": "images/meisjeSara.png",
    "naam": "Sara",
    "geslacht": "vrouw",
    "continent": "Europa",
    "land": "Italië"
},
{  
    "image": "images/meisjeLynn.png",
    "naam": "Lynn",
    "geslacht": "vrouw",
    "continent": "Europa",
    "land": "Italië"
}]

Als de gebruiker heeft gekozen voor een man en Europa:

[{
    "image": "images/jongenCas.png",
    "naam": "Cas",
    "geslacht": "man",
    "continent": "Europa",
    "land": "Italië"
},
{
    "image": "images/jongenJasper.png",
    "naam": "Jasper",
    "geslacht": "man",
    "continent": "Europa",
    "land": "Italië"
},
{  
    "image": "images/jongenDaan.png",
    "naam": "Daan",
    "geslacht": "man",
    "continent": "Europa",
    "land": "Italië"
}]

Bronnen: https://www.mongodb.com/what-is-mongodb , https://www.mongodb.com/docs/drivers/node/current/usage-examples/findOne/

