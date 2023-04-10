### Testen

Het web is geen gecontroleerde (programmeer) omgeving, je kunt er gerust van uit gaan dat niemand precies hetzelfde te zien krijgt als wat jij in je browser ziet. Er zijn technische beperkingen, zoals afmetingen van de browser, grootte van het apparaat, manier van interactie, kwaliteit van de hardware, kwaliteit van het netwerk en er zijn mensen, allemaal verschillende mensen ...

In de testfase test je website in verschillende browsers en devices.

Gebruik [caniuse.com](https://caniuse.com), [html5test.com](https://html5test.com), [css3test.com](http://css3test.com) en [kangax.github.io/compat-table/es6/](https://kangax.github.io/compat-table/es6/) om je code te testen en te achterhalen welke technieken browsers ondersteunen. 

### Presenteren opdrachtgever 


#### Vragen en antwoord 


| Vragen       | Antwoorden    |
| ------------- | ------------- |
| 1.Is het verplicht om een afbeelding te uploaden bij het plaatsen van een stekje? | Content Cell  |
| 2. Hoe kan de toegankelijkheid van de website in verschillende talen worden verbeterd voor de doelgroep in Amsterdam-Oost? | Opdrachtgever, heeft hier zelf nog niet over nagedacht, en gaf aan dit voor te leggen, en ik heb aangegeven dat ik zou onderzoeken wat hierin mogelijk is: [Implementeren van verschillende talen op de website]( https://digitaaltoegankelijk.nl/kennisbank/hoe-ga-je-om-met-verschillende-talen-op-een-website/)  |
| 3. Wat is jouw mening over het al dan niet toevoegen van een zand-sectie en wat vind je van de kleurencombinatie? | De opdrachtgever wilt dit behouden  |
| 4. Moet het overzicht van planten wel of niet zichtbaar zijn op de homepagina? | De opdrachtgever had hier geen mening over en vroeg een 2e jaars student om advies. De student vond het op een andere pagina moet staan, maar ik heb toegelicht waarom de stekjes zich op de overzichtpagina moeten bevinden, namelijk: Het maakt duidelijk wat voor producten de website aanbiedt, het maakt het gemakkelijker voor de gebruiker om te vinden wat ze zoeken. |
| 5. Zou het nuttig zijn om selectie label opties toe te voegen aan het formulier? |De opdrachtgever vindt van wel en wil dat dit toegevoegd wordt aan de API|
| 6. Moet een gebruiker in staat zijn om meerdere plantjes tegelijk te uploaden of niet? | De opdrachtgever wil dat de gebruiker meeren foto kan inzien van de plantjes, zodat de gebruiken bijvoorbeeld kan close-up shot kan toevoegen van een zieke stengel of blad.  |

### Reflectie 
Tijdens de presentatie presenteerde ik de overzichtspagina en het formulier. De opdrachtgever was vooral enthousiast over de iconen voor de verzorging data op de plantenkaartjes. Ik stelde vervolgens ideeën voor per sectie:

Footer sectie: hier kan de gebruiker zich aanmelden voor een nieuwsbrief.
Info sectie: ik stelde voor om een step-by-step-carousel te bouwen.

To-Do: 
Naamgeving: verander de het woord "stekjes" naar "planten"
Toelichting browser versies en devices aan opdrachtgever. 





#### Issues aangemaakt voor TO-DO's Sprint 10 

### Progressive Enhancement

Test je site op verschillende devices

**Op welk apparaat heb je getest?**

| Devices | uitslag |
| ------------- | ------------- |
| Iphone 13 Pro  | Scherm beweegt horizontaal,  Het hamburger menu is niet meer zichtbaar, maar wel de dropdownlist met links in de navigatie-bar erin. De position center werkt niet van mijn formulier:  |
| Ipod  |  |
| Iphone 5S | Content Cell  |


**Op welke browser heb je getest?**

| Browser versies | uitslag |
| ------------- | ------------- |
| safari browser 12  | Scherm beweegt horizontaal | foto  |
| Huawei browser (2 jaar oud)|  |
|  | Content Cell  |


### Disable JavaScript 



**Reflectie**
Ik wil tijdens de volgende sprint ook andere studenten vragen om issues in te dienen met betrekking tot het testen van verschillende browsers en apparaten.


### Toegankelijkheid 

### Keyboard Tab: 

Keyboard tests zijn een belangrijk. Het is essentieel dat de gebruiken met het toetsenborden kan navigeren, zoals mensen met een beperking of mensen die liever geen muis gebruiken. Er zijn nog veel meer verbetering die toegepast kunnen worden, zoals het skip-to-content button toepassen op secties binnen de website.

1. **Navigatie-bar**
- De focus bevindt zich pas in de content-links. Om ervoor te zorgen dat die bij het logo begint, moet ik nog uitzoeken voor sprint 10, daarnaast wil de gebruiker ook de mogelijkheid bieden om de volgende secties:
 -- intro-sectie:  om sneller de beschikbare plantjes te tonen, mocht de gebruiker meerdere malen de website bezoeken. 
 -- navigatie-links
- **Screenshot:**
<img width="500" alt="Screenshot 2023-04-07 at 16 31 28" src="https://user-images.githubusercontent.com/106346778/230712157-754cb00f-8f45-4e5f-898b-0623a8cd759e.png">

### Lighthouse Test:

- Beschrijfbare naam links:
-- **Screenshot:**
<img width="633" alt="Screenshot 2023-04-08 at 11 14 29" src="https://user-images.githubusercontent.com/106346778/230713710-9a3d51e1-62c7-4744-80dc-488cf0f5dd46.png">

-- **Fix:** issue: [624e7a0](https://github.com/mcphendriks/the-web-is-for-everyone-interactive-functionality/commit/624e7a082fee9cc78bd70cac05cdd3740441ffee)






- Color contrast

-- **Screenshot:**

<img width="300" alt="Screenshot 2023-04-07 at 16 27 48" src="https://user-images.githubusercontent.com/106346778/230712409-ee3887be-351d-4225-8035-7c784e772aae.png">

-- **Fix:** [fe23f5f](https://github.com/mcphendriks/the-web-is-for-everyone-interactive-functionality/commit/fe23f5fc713adcb96e3f8a0ac8d0f9de7a111067)

- **Resultaat:**
De oranje kleur is de gekozen huisstijl van de opdrachtgever. Deze kleur wilt de opdrachtgever graag behouden.  

<img width="300" alt="Screenshot 2023-04-09 at 08 13 37" src="https://user-images.githubusercontent.com/106346778/230757674-051d4fec-6072-490b-b99b-62892fd08e01.png">
<img width="300" alt="Screenshot 2023-04-09 at 07 57 15" src="https://user-images.githubusercontent.com/106346778/230757801-5ab3a3e1-bb60-4376-8a60-43ad05eff465.png">



### Fix Issues
#1 
In de eerste regel binnen de loop gebruik ik "stekje.fotos" in plaats van "stekjes.fotos". Deze inconsistentie veroorzaakte de fout waardoor mijn data uit de api niet werd getoond. 
Zie oplossing ->
[fix: issue variable names](https://github.com/mcphendriks/the-web-is-for-everyone-interactive-functionality/commit/ae5808f27522836b283a84d86619b00841d87045#diff-1569f6145cede5d8e6ae231f567225ca24c0ab22477a9b04595114471af3c90a)




