# Sveltekit
> In deze wiki leg ik stap voor stap uit wat SvelteKit is, hoe het werkt, hoe je ermee begint, en wat elk onderdeel doet.


***
## Wat is SvelteKit?
SvelteKit is een framework waarmee je websites en webapps bouwt. Het zorgt ervoor dat je niet alles zelf hoeft te regelen: pagina's, navigatie, data ophalen etc. Het werkt bovenop Svelte, een manier om componenten te schrijven waarin HTML, CSS en JavaScript samenkomen in een bestand.

Het belangrijkste verschil met frameworks zoals React is dat SvelteKit je code van tevoren omzet naar snelle, compacte JavaScript bestanden. Daardoor hoeft de browser minder werk te doen en laden je pagina's sneller.

Met sveltekit kun je dus zowel de front- als backend in een structuur organiseren. Dat maakt het overzichtelijk een efficient.

***
<details><summary>

## _Hoe installeer je het?_</summary>

> [Zie svelte docs](https://svelte.dev/docs/kit/creating-a-project)

### `1. Maak een nieuw project via de terminal, voer uit:`
```bash
npx sv create my-app
```
> Zorg dat je Node.js hebt geinstalleerd)

> `my-app is hier alleen de naam van het project. Je kunt deze vervangen door de naam van je eigen project.`

### `2. Beantwoord de vragen. (klik enter)`
### `3. Ga naar je projectmap:`

```bash
cd my-app
```
> `Met cd verander je de huidige directory van je terminal. Vanaf dat moment voer je de volgende commands binnen je Sveltekit project uit.`

### `4. Dependencies installeren:`

```
npm install
```
> `Een dependency is een package waar je project afhankelijk van is. Je project gebruikt bijvoorbeeld packages voor Svelte, SvelteKit en Vite.`

### `5. Start je server!:`

```
npm run dev
```
> `open de link in de terminal, nu staat je sveltekit app online!`

</details>

***

# Projectstructuur breakdown
[Zie svelte docs](https://svelte.dev/docs/kit/project-structure)

Een SvelteKit project heeft standaard ongeveer deze mappen:
> Niet iedere map hoeft meteen gevuld te zijn. Sommige onderdelen voeg je pas toe wanneer je ze nodig hebt. Het belangrijkste is dat je leert herkennen w**aar welke code hoort**. 

```bash
my-project/
├ src/
│ ├ lib/
│ │ ├ server/
│ │ │ └ [your server-only lib files]
│ │ └ [your lib files]
│ ├ routes/
│ │ └ [your routes]
│ ├ app.html
├ static/
│ └ [your static assets]
├ package.json
├ svelte.config.js
├ tsconfig.json
└ vite.config.js
```
Ik ga elk onderdeel uitgebreid uitleggen:

## `src/` - de kern van je project
- `src` staat voor source. Dit is de belangrijkste map van je project, omdat hier de code staat die je zelf voor je applicatie schrijft. Hier komen bijvoorbeeld je pagina's, componenten, en andere logica.

`In een simpel project ziet src er ongeveer zo uit;`
```bash
├ src/
│ ├ lib/
│ ├ routes/
│ ├ app.html/
```

## `routes/` - je pagina's en routes
[Zie svelte docs](https://svelte.dev/docs/kit/routing)

Deze map is super belangrijk, hier bepaalt SvelteKit namelijk welke pagina's je website heeft en op welke URL die pagina's bereikbaar zijn. Dat heeft te maken met routing. `Routing` betekent eigenlijk: bepalen welke pagina hoort bij welke URL.

<details><summary>Zie kort voorbeeld: extra uitleg</summary>

`Een website kan bijvoorbeeld deze URLs hebben:`

```bash
/about
/projects
/contact
```
Bij iedere URL moet de applicatie weten welke pagina erbij hoort.

In semester 2 met Node moesten we die routes zelf aanmaken. We konden bijvoorbeeld schrijven:

```bash
app.get('/about', (request, response) => {
     response.render('about.liquid');
});
```
Hier vertellen we zelf aan Node:
> Als een gebruiker naar /about gaat, gebruik dan deze route en render de juiste pagina.

**SvelteKit werkt anders.**

</details>

### SvelteKit gebruikt `file based routing`
`File based routing` betekent eigenlijk dat je mappenstructuur bepaalt welke routes en URLs bestaan. Je hoeft dus niet meer apart met `app.get()` te vertellen welke URL bij welke pagina hoort. SvelteKit kijkt gewoon naar de mappen en bestanden in `/routes`.

> Je maakt simpelweg een bestand

```bash
src/routes/about/+page.svelte
```
> Dit wordt automatisch /about
> Elke map of bestand in src/routes wordt dus een route(URL).

### Pagina's maken binnen `routes`
Binnen routes maak je dus je verschillende pagina's. Voor iedere gewone pagina maak je een map met daarin een +page.svelte bestand.

```bash
│ ├ routes/
│ │ └ about
│ │  └ +page.svelte
```
> Dit wordt /about, de map naam bepaalt uiteindelijk de URL
> +page.svelte is basically de pagina zelf. Hier schrijf je de markup die de gebruiker op die route ziet.

### Dynamische routes 
Naast gewone pagina's wil je soms ook detailpagina's maken, bijvoorbeeld voor verschillende members:

```bash
/members/1
/members/2
/members/3
```
Omdat al deze detailpagina's dezelfde opbouw hebben, hoef je niet voor iedere member een aparte route te maken. In SvelteKit gebruik je hiervoor een dynamische route met blokhaken:

```bash
│ ├ routes/
│ │ └ members
│ │  └ [id]
│ │    └ +page.svelte
```
> [id] betekent eigenlijk, dit stukje van de url verandert (dynamisch)
> Als je bijvoorbeeld de membber met id 2 wilt bekijken, wordt de URL automatisch /members/2. SvelteKit ziet dan dat de waarde van [id] gelijk is aan 2.


***



## `/lib` - herbruikbare onderdelen en code
`lib` staat voor library. Hier bewaar je code die niet maar bij 1 specifieke pagina hoort en die je op meerdere plekken wilt kunnen gebruiken.
Denk hierbij bijvoorbeeld aan een navigatie, card of button. In plaats van die code op iedere pagina opnieuw te schrijven, maak je er een los component van en bewaar je dat in lib.

> Een `component` is een los onderdeel van je interface dat je apart maakt en opnieuw kunt gebruiken.

Stel dat je op een pagina meerdere members wilt laten zien. Zonder components zou je dezelfde HTML structuur steeds opnieuw kunnen schrijven voor elke member. Dat werkt, maar je herhaalt dezelfde structuur. ALs je dan later besluit om iets te veranderen moet je alle losse stukken code opnieuw aanpassen.

Om dit te vegremakkelijken kun je components aanmaken binnen je `lib`;
```bash
│ ├ lib/
│ │ └ components
│ │  ├ MemberCard.svelte
│ │  ├ Button.svelte

```
> Een gebruikelijke `conventie` om een component te herkennen is om `PascalCase` te gebruiken bij componentnamen.


### Een component gebruiken op je pagina
Als je een component in `/lib` hebt gemaakt, staat deze nog niet automatisch op je pagina. Je moet het component eerst importeren in het `.svelte` bestand waar je hem wilt gebruiken.

stel je hebt:

```bash
│ ├ lib/
│ │ └ components
│ │  ├ MemberCard.svelte

```
dan kun je die `MemberCard` importeren in +page.svelte:

```bash

<script>
import MemberCard from '$lib/components/MemberCard.svelte';
</script>

<MemberCard  />

```
- _Import_ betekent eigenlijk dat je een bestand of onderdeel uit een ander bestand beschikbaar maakt in het bestand waar je nu werkt.
> `$lib` is een korte verwijzing naar src/lib. Je hoeft hierdoor niet steeds een lang pad zoals ../../lib/components/... te schrijven

Nadat je het component hebt geimporteerd kun je hem in je markuo gebruiken als:

```bash

<MemberCard />

```

***

## `Hoe werkt een Svelte component?`
Svelte werkt hierin iets anders dan hoe je misschien gewend bent om losse HTML, CSS en JSbestanden te gebruiken. in een .svelte component kun je namelijk de markup, CSS en JS die bij dat onderdeel horen in hetzelfde bestand schrijven.

Stel je hebt een MemberCard.svelte. dan kun je de HTML, CSS en JS van de card allemaal bij elkaar houden in hetzelfde bestand. Je hoeft dus niet voor ieder component een apart HTML, JS en CSS bestand te maken.

> Je bepaalt zelf wat een component nodig heeft. Heeft een component geen JS? dan hoef je geen <script> te gebruiken. heeft hij geen eigen styling dan hoef je ook geen <style> toe te voegen.

### Een ander belangrijk voordeel is dat CSS in een Svelte component standaard scoped is!

[Zie svelte docs](https://svelte.dev/docs/svelte/scoped-styles)

- Dat houdt in dat de styling die je in een component schrijft alleen bedoeld is voor de elementen `binnen` dat component. Hierdoor gaat bijvoorbeeld de styling van MemberCard niet zomaar alle andere cards of headings op je website aanpassen.

Stel je schrijft in MemberCard.svelte:

```HTML
<h2>Naam member</h2>

<style>
   h2 {
       font-size: 2rem;
    }
</style>
```
Svelte zorgt er tijdens het verwerken van je code `automatisch` voor dat deze CSS aan dit component gekoppeld wordt. Daarvoor voegt Svelte intern een `unieke class` toe, ongeveer zoals:

```HTML
<h2 class="svelte-abc123">Naam member</h2>
```
En je CSS wordt uiteindelijk ook specifiek aan die class gekoppeld:

```bash
h2.svelte-abc123 {
    font-size: 2rem;
```


***

## `Data ophalen en doorgeven`
Naast `+page.svelte` maken we in SvelteKit ook gebruik van `+page.server.js`. Dit bestand gebruik je voor `server logica` die bij die pagina hoort. Denk bijvoorbeeld aan het ophalen en voorbereiden van data voordat je pagina wordt weergegeven.

Je data staat niet altijd direct in je .svelte bestand. Vaak komt deze uit een `API of CMS`. Je pagina moet die data dus eerst ophalen voordat je bvb namen, afbeeldingen of andere informatie kunt laten zien.

```bash
│ ├ members/
│ │ └ +page.svelte
│ │ └ +page.server.js

```
> +page.server.js haalt de data op --> +page.svelte laat de data zien.

## Wat is load?
Om data voor een pagina op te halen gebruikt SvelteKit een speciale functie genaamd `load`. 


