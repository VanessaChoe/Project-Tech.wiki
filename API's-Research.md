**Web API**

Ik heb twee web API's gebruikt. Een history API en een location API. De location API heb ik gebruikt voor mijn progressive enhancement. De history back API heb ik gebruikt in mijn navigatie. De history API zorgt ervoor dat de gebruiker terug kan naar de vorige pagina door op de terug button op de navigatie te klikken. 

<img width="552" alt="Schermafbeelding 2022-06-30 om 09 16 54" src="https://user-images.githubusercontent.com/90140769/176616279-9b9a8c3c-03d4-48e2-9a27-a59dfce7f00d.png">
History.back --> hiermee ging ik met de button 1 pagina terug.
 
Nadelen van de history.back API is dat ondere ook data niet werd opgeslagen als ik terugging.

<img width="521" alt="Schermafbeelding 2022-06-30 om 09 17 28" src="https://user-images.githubusercontent.com/90140769/176616371-3a754eda-1506-427f-9eef-a59a77d3165f.png">
Location.href --> hiermee ging de button linken naar een andere pagina

<img width="466" alt="Schermafbeelding 2022-06-30 om 09 19 06" src="https://user-images.githubusercontent.com/90140769/176616672-9b337525-1a38-4864-a0bc-4c9d902167da.png">
Location.hash --> hiermee ging ik naar verschillende sections waar ik een id mee had gegeven. De location.hash kan je alleen gebruiken als je met id's werkt.

Location

Bron: [https://developers.google.com/maps/documentation/javascript/adding-a-google-map](https://developers.google.com/maps/documentation/javascript/adding-a-google-map)

**Public API**

Ik vond het erg moeilijk om een bijpassende public API te vinden voor mijn concept. Ik wilde graag een map hebben, omdat dat goed bij mijn concept past. Daarom heb ik voor het onderzoek gaan kijken op de website [https://github.com/public-apis/public-apis](https://github.com/public-apis/public-apis). Vaak vond ik de api's die op deze pagina stonden, heel onduidelijk. De public API's die ik overwegen had waren:

- [IQAir](https://www.iqair.com/air-pollution-data-api)
- [Luchtmeetnet](https://api-docs.luchtmeetnet.nl/)
- [Rwanda Locations](https://rapidapi.com/victorkarangwa4/api/rwanda)
- [Zippopotam.us](http://www.zippopotam.us/)

Deze API's hadden allemaal te maken met landen/reizen/weer, dus vandaar de overweging.

Ik vond de uitleg van deze API's erg vaag en snapte er ook niks van dus uiteindelijk heb ik geen van deze API's gebruikt. In plaats daarvan ben ik op Youtube gaan kijken en daar kwam uiteindelijk de Google Maps Javascript API uit. Ik kon over deze API veel tutorials vinden en verschillende uitleggen wat ik erg fijn vond. Daarom heb ik na lange tijd zoeken, besloten om de Google Maps Javascript API te proberen. Deze API zorgt ervoor dat je een Google Maps kaart te zien krijgt op je scherm. Zo kunnen gebruikers op zoeken waar bijvoorbeeld een continent ligt op de kaart. Ze kunnen dan in de TravelBuddy app blijven en hoeven dan bijvoorbeeld niet weer apart te googlen of de Google Maps app op te openen. Ook kan je nog een vlaggetje toevoegen als je de coordinaten van een plaats meegeeft. Ik heb zelf in de kaart de coordinaten van het TTH gegeven, omdat ik dat wel grappig vond :).

De map werkt alleen niet volledig, omdat ik geen billing account heb. Uiteindelijk is dit het resultaat geworden:
<img width="1440" alt="Schermafbeelding 2022-06-30 om 09 33 29" src="https://user-images.githubusercontent.com/90140769/176620113-b39e9e0d-ee20-4e30-bf82-8721ab2e5ebb.png">




