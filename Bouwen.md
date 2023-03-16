
## Voorbereiding VSC

### Mappenstructuur

Tijdens forken van de repository heb ik wat bestanden moeten verplaatsen en wijzigen. Ook heb ik de `package.json` aangemaakt. Hierin heb ik wat aanpassingen gemaakt: 

* `'main": "app.js"` veranderd naar "index.js"
* Nieuw script toegevoegd voor het testen van de web-app - `"devStart": nodemon index.js`
* `Dotenv` en `nodemon` zijn packages die ik heb geïnstalleerd, nodemon voor de efficiëntere bouw/test methode. dotenv heb ik nog niet toegepast in mijn project, maar dat komt later nog. 

![image](https://user-images.githubusercontent.com/64197688/225722684-1249f915-e680-46a3-8e9e-628fddddee88.png)


Op de onderstaande foto is mijn mappenstructuur te zien. Ik heb een nieuw mapje aangemaakt genaamd 'Private'. Hier zet ik bestanden in die niet worden meegegeven aan de client. Hier kan ik bestanden zoals api's plaatsen.

![image](https://user-images.githubusercontent.com/64197688/225719902-a8a7a846-24e0-428a-b5c3-e75f6db7ccea.png) 


### Node installatie

Na het rechtzetten van de mappenstructuur en doe ik `npm install` om alle de benodigde node_modules te downloaden naar mijn project.

![image](https://user-images.githubusercontent.com/64197688/225753291-d1ddb1a0-e1e5-445c-921a-bb3ff8d26573.png)


## Bouwen van de applicatie

### Partials

In de geforkte repository zit al een mapje met partials. Hier staat een head.ejs en foot.ejs bestand in. In de head.ejs zet ik alvast een link naar mijn css bestand neer en alvast ook een link naar javascript mocht ik die gaan gebruiken. Als ik die niet ga gebruiken haal ik die later weer weg.

![image](https://user-images.githubusercontent.com/64197688/225754393-0b222dd6-1f09-47e4-b977-43de32891edf.png)


### Reset classes & variables

![image](https://user-images.githubusercontent.com/64197688/225748640-19995aed-3101-4589-a313-6eab9daf0387.png)


### API call

Aangezien we nog geen echte API hebben gekregen om mee te spelen, heb ik alle data gedownload en lokaal in de repository gezet. Dit vind ik een tijdelijke goede oplossing.

Aan de hand van dit stukje code kon ik de files die ik lokaal had opgeslagen uitlezen en de data in een variabele stoppen. Deze kon ik dan meegeven aan het de router.

![image](https://user-images.githubusercontent.com/64197688/225755389-6208171f-bec7-45a8-8156-92ed3c7109dd.png)

Verschillende data werd hierin opgeslagen, klik op de link voor een verwijzing naar de API data:

* [Spelerdata](https://github.com/Siem-P/project-UltiTV-commentary/tree/main/private/api/facts/Player)
* [Speldata](https://github.com/Siem-P/project-UltiTV-commentary/blob/main/private/api/game/943.json) - 
* [Statistieken van het spel](https://github.com/Siem-P/project-UltiTV-commentary/blob/main/private/api/game/943/statistics.json)


### API data & HTML samenvoegen

Ik heb de JSON bestanden doorgenomen en kennis gemaakt met de data die hierin staan. In mijn HTML kan ik nu dynamische stukken code bouwen. Ik maak een `forEach loop` die door de API data heen gaat, zo kan ik voor elke speler bijvoorbeeld een nieuwe element maken en deze weergeven op de pagina.

![image](https://user-images.githubusercontent.com/64197688/225756432-31e28873-b4e1-4a5b-874f-6cd6d796d109.png)
