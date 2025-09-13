## Wat is HTML?

**HTML** oftewel _HyperText markup Language_, is de taal voor de `structuur en betekenis` van webpagina's. Je beschrijft wat iets is (kop, paragraaf, afbeelding etc.), niet hoe het eruitziet. Dat uiterlijk (kleur, lettertype, ruimte etc.) komt later met CSS.

**Handig om te onthouden:**
- `HTML` = structuur & betekenis
- `CSS` = presentatie
- `JavaScript` = interactie/gedrag (komt later, nvt)


***

## Elementen & tags: bouwstenen
**Een element schrijf je met tags:** meestal een openingstag en een sluitingstag

```html
<p> Dit is een paragraaf </p>
```
- `<p>` = openingstag
- `</p> `= sluitingstag

Alles ertussen is de inhoud van het element.

Zo heb je ook void elementen, die hebben **geen** sluitingstag, bvb een image tag:

```html
<img src="kat.jpg" alt="Rode kat die slaapt">
```
Je schrijft dus **niet** </img>.


***

## Nesten (parent & children)

Elementen kunnen **in** andere elementen zitten. Het buitenste element is de parent(ouder), de binnenste elementen zijn children(kinderen).

```html
<section>
<h2>Personen overzicht</h2>
<ul>
<li>Persoon 1</li>
<li>Persoon 2</li>
</ul>
</section>
```
- Hier is `<section>` de **parent** van `<h2>` en `<ul>`.
- `<li>'s` zijn **children** van `<ul>`


***

## document skelet: doctype,html,head,body
Een minimale, geldige pagina bevat:

```html
<!doctype html>
<html lang="nl">
<head>
<meta charset="utf-8">
<title>Mijn eerste pagina</title>
<meta name="viewport" content="width=device-width, initial-scale=1">
</head>
<body>
<p>Hallo wereld!</p>
</body>
</html>
```
> tip: roep makkelijk aan door een ! --> enter in je vscode te typen

Uitleg;
- `<!doctype html>` vertelt de browser: dit is moderne HTML.
- `<html lang="nl">` is de wortel (root). lang helpt screenreaders en zoekmachines.
- `<head>` bevat metadata (titel, stylesheets, scripts — niet zichtbaar als content).
- `<body>` bevat **alles wat je op de pagina ziet**.


***

## Attributen (class,id,src,alt,href...)
Attributen zijn extra eigenschappen die je aan een element meegeeft in de openingstag. Ze bestaan altijd uit een naam en waarde:

```html
<p class="intro" id="eerste-stuk">Welkom!</p>
```
- class = **attribuutnaam**
- intro = **waarde**

### Algemene attributen
- class="intro" → groepeer of label elementen. Meerdere elementen mogen dezelfde class delen.

- id="eerste-stuk" → uniek label per pagina. Een id mag maar één keer voorkomen.

### Element specifieke attributen
Afbeeldingen:
```HTML
<img src="kat.jpg" alt="Rode kat die slaapt" width="400" height="300">
```
- `src` = pad naar de afbeelding
- `alt` = alternatieve beschrijving
- `width & height`, afmetingen (in pixels)

`Links:`
```HTML
<a href="https://voorbeeld.nl">Bezoek site</a>
```
- href= URL waarnaar gelinkt wordt

`Buttons:`
```HTML
<button type="submit">Verstuur</button>
```
- type = gedragssoort (submit, reset, button)

***

## CSS koppelen aan je HTML
CSS bepaalt het **uiterlijk**. Je koppelt CSS meestal via een extern bestand:

```HTML
<head>
<link rel="stylesheet" href="styles.css">
</head>
``
***

## CSS selectors, properties & values
Een `selector` is het deel in CSS dat bepaalt welke HTML elementen worden gekozen om stijl op toe te passen.

Een CSS regel ziet er zo uit:
```CSS
selector {
property: value;
property: value;
}
```
- `Selector` kiest **welke** elementen je wil stylen
- `Property `(eigenschap) + `value `(waarde) bepalen de stijl.

**2 soorten selectors:**

1. `type selector:` pakken elementen op basis van hun tagnaam

```CSS
p { color: blue; } /* alle <p> paragraaf elementen */
h1 { font-size: 2rem; } /* alle <h1> koppen */
```
2. `Attribuut gebasseerde slectors `(class&id): pakken elementen op basis van labels die jij toevoegt met attributen.
- `class selector`: selecteert alle elementen met een bepaalde class

```CSS
.intro { color: green; } /* alles met class="intro" */
```

- `ID selector:` slecteert het element met een specifiek id
```CSS
#hoofdtitel { text-align: center; } /* element met id="hoofdtitel" */
```

### Het verschil tussen class & id
- `Class` mag **meerdere** keren gebruikt worden, iseaal om een groep lemeenten dezelfde stijl te geven.
- `ID` mag maar **een** keer voorkomen, bedoeld om een enkel, 

***

## De meest voorkomende elementen

In dit stukje ga ik uitleggen **wat** elk element is, **wanneer** je het gebruikt en zie je een **kort voorbeeld**.

### 1. `<body>`
- `Wat:` de zichtbare inhoud van de pagina
- `Wanneer:` altijd, er is precies één <body> per document.
- `Voorbeeld:`

```HTML
<body>
<p>Welkom!</p>
</body>
```

### 2. `<head>`
- `Wat:` metadata over de pagina (titel,stylesheets,scripts,meta-tags). Niet zichtbaar als content.
- `Wanneer:` altijd aanwezig, hoort direct onder <html>
- `Voorbeeld:`
```HTML
<head>
<meta charset="utf-8">
<title>Mijn pagina</title>
<link rel="stylesheet" href="styles.css">
</head>
```

### 3. `<div>`
- `Wat:` een div is een container zonder betekenis
- `Wanneer:` je kan dit overal gebruiken (wordt niet aangeraden!)
- `Voorbeeld:`
```HTML
<div class="kaart">
<p>Generieke wrapper voor styling of layout.</p>
</div>
```

### 4. `<header>`
- `Wat:` inleidende inhoud voor de pagina of voor een sectie/artikel (titel,logo,navigatie,intro)
- `Wanneer:` bovenaan een pagina of onderdeel voor introductie
- `Voorbeeld:`
```HTML
<header>
<h1>Mijn site</h1>
</header>
```

### 5. `headings <h1> - <h6>`
-` Wat:` koppen die structuur/hierarchie van de inhoud aangeven
- `Wanneer:` gebruik **één** <h1> als paginatitel, <h2> voor onderdelen, <h3> voor subonderdelen enz
- `Voorbeeld:`
```HTML
<h1>Recepten</h1>
<h2>Ontbijt</h2>
<h3>Pannenkoeken</h3>
```

### 6. `<p>`
- `Wat:` paragraaf (lopende tekst)
- `Wanneer:` voor tekstblokken, niet gebruiken als container
- `Voorbeeld:`
```HTML
<p>Dit is een duidelijke paragraaf met complete zinnen.</p>
```

### 7. `<section>`
- `Wat:` een thematisch onderdeel van de pagina, moet een heading bevatten.
- `Wanneer:` om inhoud logisch te groeperen
- `Voorbeeld:`
```HTML
<section>
<h2>Kenmerken</h2>
<p>Onze app is snel en veilig.</p>
</section>
```

### 8. `<article>`
- `Wat:` een zelfstandig stuk content dat los hergebruikt kan worden (blogpost, nieuwsbericht, propductkaart)
- `Wanneer:` als het inhoudsblok op zichzelf kan staan en buiten de paginacontext ook nog logisch is.
- `Voorbeeld:`
```HTML
<article class="bericht">
<header><h2>Titel van het artikel</h2></header>
<p>Korte inleiding…</p>
</article>
```

### 9. `<ul> en <li>`
- `Wat:` ongeordende lijst (ul) met items (li)
- `Wanneer:` voor opsommingen zonder vaste volgorde (anders gebruik je ,ol> voor geordende lijsten)
- `Voorbeeld:`
```HTML
<ul>
<li>Snel</li>
<li>Toegankelijk</li>
<li>Responsief</li>
</ul>
```

### 10. `<a> anchor/link`
- `Wat:` hyperlink naar een andere pagina, sectie of bestand.
- `Wanneer:` voor navigatie of verwijzing naar een URL
- `Voorbeeld:`
```HTML
<a href="/contact">Ga naar contact</a>
```
> link tekst moet beschrijvend zijn(niet: "klik hier")

### 11. `<img>`
- `Wat:` afbeelding
- `Wanneer:` om informatieve of decoratieve beelden te tonen
- `Voorbeeld:`
```HTML
<img src="kat.jpg" alt="Rode kat die slaapt">
```
> **Alt-tekst:** beschrijf de betekenis van de afbeelding (altijd doen!). Is het puur decoratief gebruik `alt=""`

### 12. `<button>`
- `Wat:` actieknop
- `Wanneer:` voor acties op de huidige pagina (gebruik het niet voor navigatie naar een nieuwe URL)
- `Voorbeeld:`
```HTML
<button type="button">Toon meer</button>
```

***

## Semantiek: gericht kiezen van elementen
`Semantiek` = betekenis geven met je keuze van elementen. Dit helpt toegankelijkheid.

### section vs article

- Gebruik `article` als het inhoudsblok op zichzelf staat en buiten de pagina logisch blijft (nieuwsbericht, blogpost, forumbericht, productkaart met onafhankelijke info).

- Gebruik `section` voor een onderdeel/hoofdstuk binnen je pagina. Vaak is een section onderdeel van een artikel of van de site-structuur en hoort er een heading bij.

```HTML
<main>
<section>
<h2>Laatste nieuws</h2>
<article>
<h3>Schooltoernooi</h3>
<p>Het toernooi start volgende week…</p>
</article>
<article>
<h3>Nieuwe kantine</h3>
<p>Vanaf maandag is de kantine vernieuwd…</p>
</article>
</section>
</main>
```
> Hier groepeert de section meerdere artikelen

### button vs a

Gebruik `<a>` voor navigatie naar een URL (andere pagina/sectie/bestand). Zonder href is het géén echte link.

Gebruik `<button>` voor acties op de zelfde pagina (uitklappen, modaal openen, formulier versturen). In formulieren: `type="submit"` of `type="reset"`. Buiten formulieren: vaak `type="button"`.

```HTML
<!-- Navigatie -->
<a href="/aanmelden">Aanmelden</a>


<!-- Actie (zelfde pagina) -->
<button type="button" id="toon-meer">Toon meer</button>
```

### Over div
`<div>` heeft geen eigen betekenis. Het is een neutrale container. Gebruik het alleen als er geen beter, betekenisvoller element is. Beter leesbare, beter navigeerbare code ontstaat als je gerichte elementen kiest (section, article, header, p, ul, li, button, a, img, …).



