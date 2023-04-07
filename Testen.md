### Testen

Het web is geen gecontroleerde (programmeer) omgeving, je kunt er gerust van uit gaan dat niemand precies hetzelfde te zien krijgt als wat jij in je browser ziet. Er zijn technische beperkingen, zoals afmetingen van de browser, grootte van het apparaat, manier van interactie, kwaliteit van de hardware, kwaliteit van het netwerk en er zijn mensen, allemaal verschillende mensen ...

In de testfase test je website in verschillende browsers en devices.

Gebruik [caniuse.com](https://caniuse.com), [html5test.com](https://html5test.com), [css3test.com](http://css3test.com) en [kangax.github.io/compat-table/es6/](https://kangax.github.io/compat-table/es6/) om je code te testen en te achterhalen welke technieken browsers ondersteunen. 

### Presenteren opdrachtgever 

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




