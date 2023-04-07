### Testen

Het web is geen gecontroleerde (programmeer) omgeving, je kunt er gerust van uit gaan dat niemand precies hetzelfde te zien krijgt als wat jij in je browser ziet. Er zijn technische beperkingen, zoals afmetingen van de browser, grootte van het apparaat, manier van interactie, kwaliteit van de hardware, kwaliteit van het netwerk en er zijn mensen, allemaal verschillende mensen ...

In de testfase test je website in verschillende browsers en devices.

Gebruik [caniuse.com](https://caniuse.com), [html5test.com](https://html5test.com), [css3test.com](http://css3test.com) en [kangax.github.io/compat-table/es6/](https://kangax.github.io/compat-table/es6/) om je code te testen en te achterhalen welke technieken browsers ondersteunen. 

### Presenteren opdrachtgever 

#### Vragen en antwoord 


| Vragen       | Antwoorden    |
| ------------- | ------------- |
| 1.Is het verplicht om een afbeelding te uploaden bij het plaatsen van een stekje? | Content Cell  |
| 2. Hoe kan de toegankelijkheid van de website in verschillende talen worden verbeterd voor de doelgroep in Amsterdam-Oost? | Content Cell  |
| 3. Wat is jouw mening over het al dan niet toevoegen van een zand-sectie en wat vind je van de kleurencombinatie? | Content Cell  |
| 4. Moet het overzicht van planten wel of niet zichtbaar zijn op de homepagina? | |
| 5. Zou het nuttig zijn om selectie label opties toe te voegen aan het formulier? ||
| 6. Moet een gebruiker in staat zijn om meerdere plantjes tegelijk te uploaden of niet? ||



https://digitaaltoegankelijk.nl/kennisbank/hoe-ga-je-om-met-verschillende-talen-op-een-website/

### Reflectie 

Dives en browseries versie niet benoemt tijdens het presenteren. 



#### Issues aangemaakt voor TO-DO's Sprint 10 

### Progressive Enhancement

Test je site op verschillende devices

**Op welk apparaat heb je getest?**
iphone 13 PRO: - Scherm beweegt horizontaal, foto laat niet in cyclic.
Ipod in safari browser versie 6.0: Het hamburger menu is niet meer zichtbaar, maar wel de dropdownlist met links in de navigatie-bar erin. De position center werkt niet van mijn formulier: 

Bij bovenstaande apparaten moet ik eerst naar github om naar cyclic url link te gaan. Als ik de cyclic url uittyp geeft die een error foutmelding aan in de browser. 
 
**Op welke browser heb je getest?**
Iphone 5s safari browser 12

Huawei browser 2 jaar oud: Drop down - filter dropdown click functie werkt niet in JS. Werkt wel 


**-Op welke browser versie heb je getest?**
Chrome 102 is a web browser

**Schiet issues in op jezelf en bij andere!**

### Toegankelijkheid 

### Fix Issues
#1 
In de eerste regel binnen de loop gebruik ik "stekje.fotos" in plaats van "stekjes.fotos". Deze inconsistentie veroorzaakte de fout waardoor mijn data uit de api niet werd getoond. 
Zie oplossing ->
[fix: issue variable names](https://github.com/mcphendriks/the-web-is-for-everyone-interactive-functionality/commit/ae5808f27522836b283a84d86619b00841d87045#diff-1569f6145cede5d8e6ae231f567225ca24c0ab22477a9b04595114471af3c90a)




