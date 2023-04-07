# Bouwen
Voor sprint 9 gaat over het posten van data met behulp van de REST-API. 

### Werkwijze

#### Navigeren one-page
In de bouwfase liep ik vast op het navigeren op dezelfde pagina en vervolgens via deze  "[Link](quora.com/How-do-you-link-a-navigation-bar-to-a-section-on-the-same-page )" ben ik erachter gekomen dat ik de href #id_name in uw navigatiebalk een "taglink" te geven en vervolgens deze href-hashnaam toe te voegen aan het id-kenmerk van de inhouds sectie.

```

#### Build progressive enhancement

 
<a href="#info"> about </a> 
 
<section id="info"> </section> 
```
Vervolgens navigeert dit naar het gedeelte waar u deze naam als ID op de pagina hebt toegevoegd.

<br>[Progressive enhancement](https://briefs.video/videos/is-progressive-enhancement-dead-yet/) is een _(coding) strategy_ waarmee je er voor kan zorgen dat je website het altijd doet. 


Je bouwt je website in 3 lagen, volgens het principe van _Progressive Enhancement_. 
1. Eerst bouw je de _core functionality_ van je website in HTML en met behulp van formulieren en NodeJS, voor het server-side afhandelen van het posten van data. (Content layer)
2. Daarna voeg je CSS toe voor feedback voor de gebruiker en om de huisstijl toe te passen. (Presentation layer)
3. Tot slot voeg je JavaScript (en CSS) toe om de User Experience te verbeteren. (Client-side scripting)


***


#### Inrichten ontwikkelomgeving

Je gaat een server-side website bouwen met Node/Express/EJS gebaseerd op een REST API met JSON. Installeer de Node ontwikkelomgeving en installeer de packages die je nodig hebt. Maak de files en folders aan die je nodig hebt op de Node server. Hint: Gebruik hiervoor `npm init` en `npm install express ejs dotenv` als je from scratch wilt beginnen, of kopieer je project uit de vorige sprint en voer `npm install` uit.

#### Progressive enhancement
Progressive enhancement is een _(coding) strategy_ waarmee je er voor kan zorgen dat je website het altijd doet. 

1. Eerst bouw je de _core functionality_ van je website in HTML en met behulp van formulieren en NodeJS, voor het server-side afhandelen van het posten van data. 
2. Daarna voeg je CSS toe voor feedback voor de gebruiker en om de huisstijl toe te passen.
3. Tot slot voeg je client-side Javascript toe om de _User Experience_ te verbeteren.



***

## Bronnen: 

<br>[Progressive enhancement](https://briefs.video/videos/is-progressive-enhancement-dead-yet/) is een _(coding) strategy_ waarmee je er voor kan zorgen dat je website het altijd doet. 


***


### Bronnen bouwfase

* [JavaScript Fetch API Ultimate Guide](https://blog.webdevsimplified.com/2022-01/js-fetch-api/)
* [Understanding Progressive Enhancement](https://alistapart.com/article/understandingprogressiveenhancement/)
* [The power of progressive enhancement](https://archive.hankchizljaw.com/wrote/the-power-of-progressive-enhancement/)
<!-- * [Progressive Enhancement and Data Visualizations](https://css-tricks.com/progressive-enhancement-data-visualizations/) -->
