In de analysefase inventariseer je wat er moet gebeuren om een taak uit te voeren. Je kiest een user story waar je aan gaat werken en onderzoekt hoe het posten van data werkt met de REST-API.

## Opdracht: 

Ontwerp en bouw voor een opdrachtgever een interactieve toepassing die voor iedereen toegankelijk is.


## DOEL opdracht: 

Je leert hoe je een interactieve functionalteit kan ontwerpen en maken met behulp van _Progressive Enhancement_ zodat het voor iedereen toegankelijk is.

Voor deze leertaak gelden de gedragscriteria:

* M: Je houdt in beginnende mate rekening met de belangen van de eindgebruiker bij het realiseren van een oplossing voor een opdrachtgever
* S: Je draagt verantwoording voor eigen resultaten, verwerkt ontvangen feedback en wijst teamleden op hun verantwoording
* C: Je kan ontwerpkeuzes, eigen ideeën en producten begrijpelijk overbrengen aan belanghebbenden
* P: Je analyseert een vraag, signaleert knelpunten en volgt de aangeboden oplossingsrichting
* P: Je schetst om gedachten en processen te verkennen en abstracte begrippen over te brengen

## Onderzoekje REST-API

📅 _(Day 1 | 20-03-2023)_

**Wat is een rest API? (Representational State Transfer en API is de afkorting van Application Program Interface)**

API: Simpel uitgelegd kun je API zien als een stekker die je in een stekkerdoos (systeem of applicatie) wilt stoppen.
Op die manier kunnen systemen en applicaties namelijk met elkaar communiceren. Een API biedt dan de ingang voor die communicatie.

REST: bovenstaand geldt ook voor een REST API, maar REST wordt meestal gebruikt om webservices te ontwikkelen

Verschil tussen REST en API?:
Het grote verschil tussen API en REST API is dat een API technisch specifiek voor een platform of applicatie is geschreven, terwijl een REST-service gebouwd is op de principes van HTTP en in theorie op andere protocollen kan werken.

REST is een manier om webdiensten te maken. Het bestaat uit vier verschillende levels:

Level 0: Het gebruik van HTTP met XML. Meestal wordt HTTP gebruikt en wordt er slechts één methode (POST) gebruikt om resources te maken en wordt de communicatie op basis van XML gedaan.

Level 1: Het werken met Resources en Collecties. Resources zijn de belangrijkste informatie-elementen van een applicatie, en deze bevinden zich in collecties. Je bouwt links tussen de resources en collecties om de juiste informatie op te halen.

Level 2: HTTP-acties. Hier worden HTTP-acties zoals GET, POST, PUT, DELETE, OPTIONS en HEAD gebruikt om acties uit te voeren op resources en collecties.

Level 3: Hypermedia-besturingen. Hypermedia is nodig om links te bouwen tussen resources. Het maakt het gemakkelijker om de informatie te vinden die je nodig hebt.

Door deze levels te volgen, kan een API echt een RESTful API worden genoemd. REST betekent dat je werkt met collecties van resources, die op een gestructureerde manier zijn opgebouwd om de structuur voor iedere gebruiker helder te maken.

<img width="500" src="https://www.edureka.co/blog/wp-content/uploads/2019/06/CRUD-Operations-What-is-REST-API-Edureka-1.png">
<img width="500" src="https://phpenthusiast.com/theme/assets/images/blog/what_is_rest_api.png">

De vier function of rest API = Create, Read, Update, and Delete (CRUD) are the four basic functions that models should be able to do, at most.


### Uitgezocht of in de documentatie van de API of er voor de_user story_ een POST endpoint is en hoe die werkt.


<img width="500" alt="Screenshot 2023-03-22 at 13 18 08" src="https://user-images.githubusercontent.com/106346778/226903111-05bb5f60-3d4a-4d57-a3aa-9dfa27ced42e.png">

- **Query is vraag of zoekopdracht.**
<img width="626" alt="Screenshot 2023-03-23 at 13 22 48" src="https://user-images.githubusercontent.com/106346778/227202702-f404ea13-21b3-441a-8a02-14f67ff5603a.png">



Bron:
- [Basis idee REST API](https://blog.wearefrank.nl/wat-is-een-rest-api-nou-echt-het-basisidee)
- [Insomnia](https://insomnia.rest/) gebruikt om bestaande endpoints te onderzoeken.

***



## User story

[Als buurtbewoner wil ik een stekje kunnen toevoegen met behulp van een formulier](https://github.com/fdnd-agency/buurtcampus-oost/issues/9)
***

## Project-board 

📅 _(Day 1 | 20-03-2023)_

<img width="800" alt="Screenshot 2023-03-20 at 12 52 48" src="https://user-images.githubusercontent.com/106346778/226331887-afea655c-ab1a-4ef0-a0ca-d178e867943a.png">



## Doel van deze opdracht

Het doel van deze opdracht is te leren hoe je een interactieve functionalteit kan ontwerpen en maken met behulp van _Progressive Enhancement_ zodat het voor iedereen toegankelijk is.

- [ ] Je hebt interactieve functionaliteit ontworpen en gemaakt met Node, Express en EJS en een REST API en client-side JS, CSS en HTML
- [ ] Jouw gebruikers kunnen iets achterlaten op jouw website (user generated content)
- [ ] Je website is online gepubliceerd
- [ ] Je hebt gewerkt volgens de verschillende fases van de development-lifecycle en je hebt je proces bijgehouden in de Wiki
- [ ] Je hebt je werk getest in verschillende browsers en devices en de test gedocumenteerd in je wiki
- [ ] Je hebt comments in je Node-code waarmee de server-side code is uitgelegd
- [ ] Je hebt in de Readme bij 'Kenmerken' uitgelegd wat Progressive Enhancement is en hoe je dit hebt toegepast

***

Bronnen: 
* [Wat is een REST API nou echt: het basisidee](https://blog.wearefrank.nl/wat-is-een-rest-api-nou-echt-het-basisidee)
[principes](https://www.w3.org/DesignIssues/Principles.html) 
[Het web is voor iedereen](https://www.youtube.com/watch?v=UMNFehJIi0E). 
