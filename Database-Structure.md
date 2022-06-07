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

