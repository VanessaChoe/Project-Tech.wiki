## Progressive enhancement

Het is erg belangrijk dat je website werkt in verschillende soorten browsers. Ook in browsers die jouw applicatie niet altijd goed kunnen ondersteunen. Daarom is het belangrijk om je code van je applicatie zo te schrijven dat het ook nog gebruikt kan worden in browsers die je applicatie minder goed of helemaal niet ondersteunen. 

Enkele voorbeelden van progressive enhancement zijn bijvoorbeeld:

1. Slidebar die automatisch als je swipt een foto gelijk laat zien, in plaats van dat de gebruiker zelf helemaal moet swipen om de foto helemaal te kunnen zien 

2. Per onderdeel van 1 formulier laten zien, telkens als de gebruiker een actie heeft uitgevoerd, in plaats van een hele lange formulier laten zien.

Deze voorbeelden worden dan bijvoorbeeld doormiddel van JavaScript aangestuurd en wanneer JavaScript stop wordt gezet, de situaties dus omgedraaid worden. De gebruikerservaring wordt hierdoor niet geoptimaliseerd als JavaScript stopt, maar de de journey van de gebruiker wordt ook niet stopgezet, maar juist op een andere manier opgelost.

In mijn applicatie heb ik een progressive enhancement toegepast op mijn filter formulier doormiddel van een location API.

## Web API

Een location API is web API. Een web API kan bijvoorbeeld een een moeilijke functie simpel maken, het kan eenvoundige syntaxen aangeven voor complexe code en het kan de functionaliteit van de browser verbeteren. 
Door middel van een Location API probeer ik de gebruiker iedere keer na het invullen van een vraag, automatisch door te sturen naar de volgende vraag op dezelfde pagina. De vragen heb ik mijn code allemaal een section gegeven met een id, en door de location API link ik de buttons door naar de volgende section. 

In het formulier heb ik dus voor elke vraag een section gemaakt met een id. Door middel van de location API wordt er via een button een section met id aangeroepen waardoor de je gelijk de volgende vraag ziet verschijnen en zelf niet door hoeft te scrollen. Bij het uitzetten van JavaScript krijgt de gebruiker de vragen allemaal in 1 keer te zien en moet de gebruiker dus zelf scrollen na het beantwoorden van elke vraag.

**Waar liep ik tegen aan?**

Eerst gebruikte ik de _**location.href**_, maar dit werkte op de één of andere manier niet als ik hiermee twee keer een function schreef. De eerste function werd dan wel aangeroepen, maar de tweede die leek wel de hele tijd geblokkeerd te zijn door de eerste functie. Daarom ben ik gaan werken met de _**location.hash**_, de location.hash is juist voor het gebruiken van id's en werkte uiteindelijk ook voor mij. Ik heb uiteindelijk twee functies geschreven met de location.hash. Hieronder een voorbeeld:

* Meer informatie over API's is te lezen op [API's research](https://github.com/VanessaChoe/Project-Tech/wiki/API's-Research).

<img width="1440" alt="Schermafbeelding 2022-06-30 om 08 31 16" src="https://user-images.githubusercontent.com/90140769/176608265-161567c7-a3c5-4b76-909f-0e9a436df768.png">

Het resultaat:


https://user-images.githubusercontent.com/90140769/176609220-2ef4db3a-9498-412e-a90b-6b3c5a96d1b4.mov




