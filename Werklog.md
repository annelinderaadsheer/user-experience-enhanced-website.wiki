
***

* Sprintplanning over User Experience met uitleg over de leertaak en de werkwijze van deze sprint. 
* Workshop Core Web Vitals over performance en deeltaak Break-the-web.
* Wiki alvast klaargezet. 

# Analyseren

## Gezamenlijke userstory en schets

In de analysefase zijn we samen begonnen om de instructies van deze leertaak door te lezen, de sprintplanning te bekijken en een User Story uit te kiezen. Wij hebben gezamenlijk gekozen voor de user story:

* Als stichting of bewoner van Amsterdam West wil ik een initiatief kunnen liken.

Ook hebben we gezamenlijk een schets gemaakt hoe we data kunnen posten en welke data we nodig hebben in de form:

<img width="1085" alt="Scherm­afbeelding 2024-04-17 om 11 18 42" src="https://github.com/annelinderaadsheer/user-experience-enhanced-website/assets/144004885/775ae4dd-114e-4368-9f1d-542db4c46c20">

***

# Ontwerpen

## Sitemap / URL schets
<img width="600" alt="Scherm­afbeelding 2024-04-22 om 12 14 08" src="https://github.com/annelinderaadsheer/user-experience-enhanced-website/assets/144004885/1f9f718a-f72b-4adf-bffc-712956915873">

Ik heb een sitemap met routes geschetst, deze keer heb ik er voor mezelf ook bij gezet welke pagina dynamische data bevat om dit voor mijzelf zo overzichtelijker te maken. 

## Wireflow schets like button
<img width="1451" alt="Scherm­afbeelding 2024-04-22 om 12 17 44" src="https://github.com/annelinderaadsheer/user-experience-enhanced-website/assets/144004885/56bd89b5-98bd-4911-8c8f-978355523cdb">
Ik heb een wireflow schets gemaakt en uitgewerkt met de verschillende like buttons en interacties. Zo heb je een duidelijk overzicht hoe dit eruit komt te zien in verschillende states. 

***

# Ontwerpen

## Breakdown schets
<img width="537" alt="Scherm­afbeelding 2024-04-22 om 12 15 05" src="https://github.com/annelinderaadsheer/user-experience-enhanced-website/assets/144004885/bcf564d6-439e-4074-a9ab-562af89c19c4">

Ik heb een breakdown schets gemaakt van hoe het initiatief eruit zou te komen zien bij het overzicht met de like button. Dit is een optie om het initiatief aan je favorieten toe te voegen.

***

# Testen

<img width="1470" alt="Scherm­afbeelding 2024-05-08 om 10 55 53" src="https://github.com/annelinderaadsheer/user-experience-enhanced-website/assets/144004885/dd4147f1-fbd0-4881-9bc2-edcb9a6940c6">

Ik heb mijn bevindingen van break the web verwerkt in mijn opdracht en hierdoor is mijn Lighthouse test score hoog en mijn performance verbeterd deze sprint. 

***

# Bouwen

## Form

### POST-route
<img width="660" alt="Scherm­afbeelding 2024-05-13 om 09 41 17" src="https://github.com/annelinderaadsheer/user-experience-enhanced-website/assets/144004885/efc6ac9b-37be-4584-aa9a-44067079a276">

In deze code heb ik een POST-route aangemaakt in de App.js voor het verwerken van de formuliergegevens van het initiatief.
De ontvangen form gegevens worden vanuit het verzoek (de request) en georganiseerd in een nieuw object (newAdvertisement). 

### API
<img width="608" alt="Scherm­afbeelding 2024-05-13 om 09 42 18" src="https://github.com/annelinderaadsheer/user-experience-enhanced-website/assets/144004885/8806734a-a105-43d0-a469-274d7b1d23c9">

Vervolgens wordt deze data verzonden naar een API-eindpunt met behulp van de fetchJson-functie. Als er een succesvolle respons van de API wordt ontvangen, wordt de data zo bijgewerkt en wordt de gebruiker doorgestuurd naar de succespagina (deze heb ik nog niet aangemaakt). 
Als er fouten optreden tijdens het verzenden van de data naar de API of bij het ophalen van bijgewerkte data, wordt een foutmelding weergegeven en krijgt de gebruiker een Error.

## Like button

<img width="1079" alt="Scherm­afbeelding 2024-05-14 om 14 51 17" src="https://github.com/annelinderaadsheer/user-experience-enhanced-website/assets/144004885/a73149a6-76e4-4cf1-bf21-5ec9fa308683">

Ik heb mijn like button gebouwd in de article, en er een form omheen omheen gezet met daarin een action zodat ik de button kan submaten. 

Wanneer iemand nu op de 'like' knop klikt voor het initiatief, krijgt het initiatief een like meer. 
Eerst wordt er gekeken of het initiatief gevonden kan worden. Als dat zo is, wordt het aantal likes toegevoegd aan het initatief. Als er iets misgaat, komt er een foutmelding. 


Ik heb in het initiatief ook een optie gemaakt waarin je het 'aantal likes' kunt bekijken. 

<img width="519" alt="Scherm­afbeelding 2024-05-14 om 15 00 54" src="https://github.com/annelinderaadsheer/user-experience-enhanced-website/assets/144004885/49d62bb2-df5d-4816-8263-73c819d4a9e2">

Zo zie je ook, dat als je op de 'like button' drukt, er telkens een like bijkomt. 

<img width="783" alt="Scherm­afbeelding 2024-05-14 om 15 00 10" src="https://github.com/annelinderaadsheer/user-experience-enhanced-website/assets/144004885/b86f3049-0b10-44ea-882c-2d3ae8d421c3">

