## Mongodb

Voor het versturen van Data gebruik ik MongoDB. MongoDB is '... a document database with the scalability and flexibility that you want with the querying and indexing that you need'. MongoDB is te gebruiken op twee verschillende manieren, namelijk op de cloud en server. Voor dit school project, gebruik ik Cloud - MongDB Atlas.

Wat heb ik gedaan om MongoDB te kunnen gebruiken?

1. MongoDB downloaden
2. Cluster maken
4. Ip adressen whitelisten
5. Connection maken
6. Collection maken
7. Data in collection zetten
8. Data renderen op ejs pagina's

## Database connection

Voor het connecten met mijn database, had ik eerst een user moeten aanmaken. Hier maakte ik een username en password aan. Vervolgens had ik een stuk code in mijn server.js gezet dat ervoor zorgde dat ik connectie kon maken met de database.

<img width="600" alt="Schermafbeelding 2022-07-01 om 12 18 26" src="https://user-images.githubusercontent.com/90140769/176876272-ab80df46-c46e-4c26-96c4-4ed49214033c.png">

Nadat ik dit had gedaan ging ik mijn database connecten via MongoDB Compass.

<img width="600" alt="Schermafbeelding 2022-07-01 om 12 13 28" src="https://user-images.githubusercontent.com/90140769/176875240-3cd3bc3b-1209-4d4c-8883-956c90c1126f.png">

<img width="600" alt="Schermafbeelding 2022-07-01 om 12 14 03" src="https://user-images.githubusercontent.com/90140769/176875339-44da6383-f8ad-4b19-92f2-e52679a074f8.png">

Hierin kopieerde ik de link die ik in MongoDB had gekregen en paste ik de url aan met mijn username, password en collection name. Nadat ik dit had gedaan kon ik mijn database gaan connecten.



## Database Structure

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

<img width="600" alt="Schermafbeelding 2022-07-01 om 12 11 43" src="https://user-images.githubusercontent.com/90140769/176875065-4242c161-1270-45d8-abc6-5be03cd7e8ad.png">


Bronnen: https://www.mongodb.com/what-is-mongodb , https://www.mongodb.com/docs/drivers/node/current/usage-examples/findOne/

