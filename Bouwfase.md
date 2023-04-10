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

_core functionality formulier_

schets: 
[#ontwerp-core-functionality--breakdown](https://github.com/mcphendriks/the-web-is-for-everyone-interactive-functionality/wiki/Ontwerpfase#ontwerp-core-functionality--breakdown)

```
<form action="/" method="post">
        <fieldset class="drop-zone" enctype="multipart/form-data">
            <input class="input-file" type="file" name="bestanden" id="file" accept=".jpeg,.jpg,.png">
            <label for="file" class="drop-zone-label box__dragndrop">
                <span>Selecteer je afbeelding</span>
            </label>
            <p>Sleep bestanden hierheen of klik om bestanden te selecteren</p>
        </fieldset>


        <fieldset class="data-zone">
            <legend>Gegevens planten</legend>

            <label for="naam">title:</label><span>*Verplicht</span>
            <input type="text" name="naam" id="name" placeholder="Hoe heet jouw stekje?" value="<% locals.naam ?? '' %>"
                required>

            <label for="voeding">Voeding:</label>
            <input type="text" name="voeding" id="voeding" placeholder="Heeft jouw stekje veel of weinig water nodig?"
                value="<% locals.voeding ?? '' %>">

            <label for="giftig">Giftig:</label>
            <input type="text" name="giftig" id="giftig" placeholder="Laat ons weten of je plantje giftig is"
                value="<% locals.giftig ?? '' %>">

            <label for="verpotten">Verpotten</label>
            <input type="text" name="verpotten" id="verpotten" placeholder="Hoevaak moet jouw stekje verpot worden?"
                value="<% locals.verpotten ?? '' %>">

            <label for="country" placeholder="..." value="<% locals.landvanherkomst ?? '' %>">Land van herkomst</label>
            <select id="country" name="country">
                <option value="australia">Australia</option>
                <option value="canada">Canada</option>
                <option value="usa">USA</option>
            </select>

            <label for="discripe">Omschrijving:</label>
            <textarea type="text" placeholder="Vertel meer over je stekje"></textarea>
            </div>
        </fieldset>
        <button type="submit">Plant doneren</button>
        <a href="/">Terug naar de stekjes</a>
    </form>
```
2. Daarna voeg je CSS toe voor feedback voor de gebruiker en om de huisstijl toe te passen. (Presentation layer)

```
/* FORM  */

form,
.drop-zone {
  --btn-bg-color: #2c4c1c;
  margin-inline: auto;
  width: 60vh;
}

fieldset {
  margin-top: 0.75rem;
  background-color: var(--form-bg-color);
  border: none;
  border-radius: 0.5em;
}

.data-zone label {
  margin-top: 1.15rem;
  margin-bottom: 0.25rem;
}

input[type="text"],
select,
textarea {
  margin: 0.2em 0;
  width: 100%;
  padding: 0.8em;
  border-radius: 0.5em;
  display: inline-block;
  border: 1px solid #ccc;
}

button[type="submit"] {
  margin-top: 1em;
  width: 100%;
  border: none;
  color: #fff;
  display: flex;
  justify-content: center;
  padding: 1em;
  cursor: pointer;
  background-color: var(--btn-bg-color);
  font-weight: 600;
  border-radius: 0.5em;
  font-size: 16px;
}

.back-link {
  margin-top: 1em;
  text-align: center;
}

.back-link a {
  color: var(--btn-bg-color);
  font-weight: 600;
}

.section-social svg {
  fill: #2c4c1c;
  width: 30px;
}

/* FORM DRAG AND DROP  */

.drop-zone {
  display: flex;
  justify-content: center;
  align-items: center;
  flex-direction: column;
  height: 40vh;
}
.input-file {
  height: 20em;
  border-radius: 0.5em;
  overflow: hidden;
  position: absolute;
  all: inset;
  opacity: 0;
}

.input-file + .drop-zone-label {
  font-size: 1.25em;
  font-weight: 700;
  color: white;
  background-color: #2c4c1c;
  display: inline-block;
  border-radius: 0.5rem;
  padding: 1em;
}

.drop-zone-label svg {
  fill: #fff;
}

```

3. Tot slot voeg je JavaScript (en CSS) toe om de User Experience te verbeteren. (Client-side scripting)
Helaas nog niet aan toegekomen maar dit neem ik mee voor sprint 10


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
