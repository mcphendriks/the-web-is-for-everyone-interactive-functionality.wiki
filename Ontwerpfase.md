In de ontwerpfase bedenk en schets je eerst wat je gaat maken. Voor deze opdracht doorloop je meerdere keren de DLC omdat je de functionaliteit in 3 lagen gaat opbouwen, volgens het principe van _Progressive Enhancement_. Je gaat dan ook meerdere keren schetsen.

### Side-map 
📅 _(Day 2 | 21-03-2023)_

<img width="500" alt="Screenshot 2023-03-22 at 13 38 08" src="https://user-images.githubusercontent.com/106346778/226907026-b57b9bb0-0e71-4666-9ae9-16b89a76cf63.png">

***


### Ontwerp _core functionality_ / breakdown  
📅 _(Day 2 | 21-03-2023)_

Eerst heb ik mijn _core-functionality_ van mijn website in HTML ontworpen. 
Vervolgen heb ik de HTML code elementen uitgeschreven Ik ben mobile-first begonnen en heb vervolgens een desktop design gemaakt.

Maak een breakdown-schets waarin je de juiste HTML formulier-elementen die je nodig hebt beschrijft en pseudeo-code voor wat er server-side in NodeJS gebeurt. Ik maak een schets waar NodeJS gebruikt wordt om de gegevens van het formulier op te vangen die door de gebruiker zijn ingevoerd en deze op te slaan in een database.  met behulp van formulieren en NodeJS, voor het server-side afhandelen van het posten van data. 

<img width="600" alt="Screenshot 2023-03-22 at 13 22 27" src="https://user-images.githubusercontent.com/106346778/226903757-41dcc22d-a937-401a-bca3-2eebe912f25b.png">
<img width="300" alt="Screenshot 2023-03-22 at 13 22 18" src="https://user-images.githubusercontent.com/106346778/226903765-23d16682-a945-43f9-ba86-4af1c424d6fb.png">


<img width="516" alt="Screenshot 2023-03-22 at 13 25 08" src="https://user-images.githubusercontent.com/106346778/226904269-4be25d8a-13a2-495f-b396-b434500929da.png">
<img width="528" alt="Screenshot 2023-03-22 at 13 22 27" src="https://user-images.githubusercontent.com/106346778/226903757-41dcc22d-a937-401a-bca3-2eebe912f25b.png">

- **_Reflectie_**
Ik ben erachter gekomen dat ik de gebruiker nog niet laat weten als het stekje nog niet succesvol is toegevoegd aan de overzichtspagina. Dit heb ik vervolgens uitgewerkt tijdens het maken van de onderstaande wireflow.


***


#### Wireflow 

📅 _(Day 1 | 20-03-2023)_

<img width="284" alt="Screenshot 2023-03-30 at 10 18 36" src="https://user-images.githubusercontent.com/106346778/228774369-0cd856c3-ede9-40fd-9448-799fe9792e59.png">

- **_Reflectie_**
Feedback student: Er wordt geen terug optie weergegeven wanneer de gebruiker terug wil naar het overzicht 


## User story in 3 lagen: 

📅 _(Day 7 | 28-03-2023)_

**Loading state after submit button**

<img width="190" alt="Screenshot 2023-03-30 at 10 33 59" src="https://user-images.githubusercontent.com/106346778/228778364-84ac1b0b-11eb-41cc-b1bb-0842f3b1a5e3.png">
<img width="500" alt="Screenshot 2023-03-30 at 10 33 33" src="https://user-images.githubusercontent.com/106346778/228778359-927340ab-6c25-4a87-9ada-bae60705dc34.png">

**Error state | Focus state**

<img width="625" alt="Screenshot 2023-03-30 at 10 37 40" src="https://user-images.githubusercontent.com/106346778/228779236-d81f19cb-2856-453a-9c17-cebc07df1ad7.png">

**Loading state form**


<img width="509" alt="Screenshot 2023-03-30 at 10 40 38" src="https://user-images.githubusercontent.com/106346778/228779983-436498ab-9afa-4571-9756-0b11d86492a8.png">




- **_Reflectie_**
Feedback student: De feedback aan de gebruiker tijdens error verplichten velden wordt in het engels weergegeven, maar de gebruikers zijn Nederlands. Tijdens het bouwen ben ik erachter gekomen dat ik nog een error state wanneer een bestand te groot is. Dit heb geleerd in de les van Krijn.






Teken de _core-functionalty_ van de _user story_ in een wireflow. Zorg dat je de verschillende states van het formulier, het versturen van data, een _succes state_ en mogelijke _errors_ ook tekent. 

-  **_Reflectie_**
Tijdens dit proces ben ik tegen een aantal vragen aan gelopen: Hoeveel fotos mag de gebruiker uploaden van het plantje, mocht je meerdere foto's willen selecteren wordt er dan ook een error aangegeven?
Wanneer de gebruiker geen gerelateerde afbeelding is geupload, wordt er dan ook een error state aangegeven of hoe kan de buurtcampus dit controleren? Wat werkt beter voor de gebruiker als de "terug link" onderaan de button staat of juist boven het formulier? 




### Presentatie ontwerpkeuzes en code toelichting
📅 _(Day 5 | 24-03-2023)_

Tijdens deze presentatie ben ik er achter gekomen dat ik nog wat data uit de api nodig heb om mijn design af te ronden en daarom heb ik de onderstaande issue verstuurd. 

Issues ingeschoten: 
[Link issue | toevoegen waarde "beschrijving"](https://github.com/fdnd-agency/buurtcampus-oost/issues/15)

<img width="509" src="https://user-images.githubusercontent.com/106346778/228782214-960905ee-1dff-42ef-996f-068f2ee17eb4.jpg">

## Control-flow 

Voor deze opdracht schets ik de Node-code van de routes, welke data wordt geladen en doorgegeven, zodat het duidelijk is hoe de server-side code werkt. 

### side-map refactor: 
_stap 1: Eerst teken ik een side-map van verschillende pagina's die ik heb gemaakt (overzichtspagina - aanmeld plant-pagina) 
Vervolgens Schrijf ik per pagina de _url_ en de _parameters_ die worden meegestuurd_

V1

<img width="500" alt="Screenshot 2023-03-22 at 13 38 08" src="https://user-images.githubusercontent.com/106346778/226907026-b57b9bb0-0e71-4666-9ae9-16b89a76cf63.png">


V2

<img width="600" alt="Screenshot 2023-04-10 at 11 08 39" src="https://user-images.githubusercontent.com/106346778/230871344-ef0cfe2b-e75b-403a-b0a0-cc12f794efef.png">


*Reflectie*
In de V1 van de site-map zie je de volgende nav-bar links: "hoe werkt het" en "verzorging" die alleen content weergeven op de pagina zelf. Deze zijn ook opgenomen in de schets, maar tonen geen aparte pagina of functies en dragen niet bij aan het navigeren op de pagina. Ze zijn dus overbodig.

In V2 is te zien dat er op de homepagina verschillende kaartjes van planten worden weergegeven en dat er een aparte pagina is voor het aanmelden van een nieuwe plant. Wanneer er op de kaartjes wordt geklikt, wordt de gebruiker naar een detailpagina geleid. Deze pagina zal ik in sprint 10 verder uitwerken.

### V1 en V2 Schets Control-flow
_stap 2: Ik schets alle _routes_ uit in een Control Flow diagram, per _route_ schets ik de functies en methodes die worden uitgevoerd en de bijbehorende EJS en vervolgens noteer welke url wordt meegestuurd met een _fetch_, en of het een _GET_ of _POST_ is en schrijf ik ook op welke _data_ wordt doorgegeven aan een volgende functie of methode _

**Versie-1**

| Code  | Schets | Bevindingen
| ------------- | ------------- |------------- |
| [Code V-1 ](https://github.com/mcphendriks/the-web-is-for-everyone-interactive-functionality/blob/6fe82ecb0df3e2321b16e9d8f411e57981fce75d/routes/index.js)   | <img width="250" alt="Screenshot 2023-04-10 at 11 40 58" src="https://user-images.githubusercontent.com/106346778/230876995-9383ff3f-6975-4a0c-8cd9-b2a85c1af853.png"> | Tijdens het schetsen begreep ik de logica niet meer, door de mappen-structuur. oewel de post zich bevindt in index.js (homepagina), vind ik het logischer dat de post request response in de Plantnew pagina wordt geplaatst, omdat hier ook de data wordt opgehaald van het formulier en het formulier wordt getoond om een nieuw plantje te uploaden. Ik heb dit samen met Krijn ontwikkeld en begreep de logica op dat moment wel, maar in Versie-2 heb ik een betere oplossing gevonden, na het tekenen van de side-map|





**Versie-2**

| Code  | Schets | Bevindingen |
| ------------- | ------------- |------------- |
| [#5e95d10 V-2](https://github.com/mcphendriks/the-web-is-for-everyone-interactive-functionality/commit/5e95d105c0a2974aeb7195daed4fa6ff45d2a7f3) |  <img width="250" alt="Screenshot 2023-04-10 at 12 45 39" src="https://user-images.githubusercontent.com/106346778/230887698-4afaf5ae-4399-445b-a311-2d0faf39b82f.png">| De logica is mijn duidelijk geworden omdat ik video van de workschop van Suus heb terug gekeken en de code van Justus heb ingezien. Aan de hand van mijn informatie uit de workschop is de logica duidelijker worden |
![image](https://user-images.githubusercontent.com/106346778/230889146-419d3fd7-94b8-43f9-8a0a-0ec12291af06.png)
|
 



Door het gebruik maken een Control Flow beschrijf ik de logica/ structuur van je code. En toont ik de volgorde van methodes en functies die  Hierdoor  krijg ik een duidelijk overzicht van hoe de code werkt en in welke volgorde.

_Mijn bevinden tijdens de control flow:_
Tijdens de control flow heb ik opgemerkt dat mijn naamgeving van de files zijn niet logische, zowel mijn client-side.ejs en server-side.js files. Zoals je kan zien geven betekent file-plantNew en file-plantForm hetzelfde. Er wordt namelijk aan de hand van een formulier invullen  een nieuw plantje geupload. Dit kan dus voor verwarring zorgen voor zowel mijzelf en mensen die een code-review doen. Vervolgens kun je hier zien [fix: issue naamgeving](https://github.com/fdnd-task/the-web-is-for-everyone-interactive-functionality/commit/9c26a3e0d2634e25a3ad00ac15d995d6f9176954) hoe ik de naamgeving heb aangepast. 


- [How to create a UX Sitemap: a simple guideline](https://uxdesign.cc/how-to-create-a-ux-sitemap-a-simple-guideline-8786c16f85c1)
- [Sitemaps & Information Architecture (IA)](https://xd.adobe.com/ideas/process/information-architecture/sitemap-and-information-architecture/)
- [Wat is Control Flow](https://en.wikipedia.org/wiki/Control_flow)
- [Control Flow Diagram](https://en.wikipedia.org/wiki/Control-flow_diagram)
<!-- - [What is Activity Diagram?](https://www.visual-paradigm.com/guide/uml-unified-modeling-language/what-is-activity-diagram/) -->



### Ontwerpen




**JS-files**

<img width="200" alt="Screenshot 2023-04-04 at 15 29 56" src="https://user-images.githubusercontent.com/106346778/229809147-cc3486ae-2f68-4ada-a9b6-8486354ac29c.png">

**Ejs-files**

<img width="200" alt="Screenshot 2023-04-04 at 15 30 16" src="https://user-images.githubusercontent.com/106346778/229809153-2210c8b3-f9b6-4e7f-810b-c21e6e4b0a4e.png">




### Bronnen ontwerpfase
* [Wireframing User Flow with Wireflows](https://balsamiq.com/learn/articles/wireflows/)
* [The Role of Enhancement in Web Design](https://www.nngroup.com/articles/enhancement/)
* [The Input (Form Input) element](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/Input)
* [The Form element](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/form)
