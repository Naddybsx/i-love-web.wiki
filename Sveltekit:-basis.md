# Sveltekit
> In deze wiki leg ik stap voor stap uit wat SvelteKit is, hoe het werkt, hoe je ermee begint, en wat elk onderdeel doet.


***
## Wat is SvelteKit?
SvelteKit is een framework waarmee je websites en webapps bouwt. Het zorgt ervoor dat je niet alles zelf hoeft te regelen: pagina's, navigatie, data ophalen etc. Het werkt bovenop Svelte, een manier om componenten te schrijven waarin HTML, CSS en JavaScript samenkomen in een bestand.

Het belangrijkste verschil met frameworks zoals React is dat SvelteKit je code van tevoren omzet naar snelle, compacte JavaScript bestanden. Daardoor hoeft de browser minder werk te doen en laden je pagina's sneller.

Met sveltekit kun je dus zowel de front- als backend in een structuur organiseren. Dat maakt het overzichtelijk een efficient.

***
## Hoe installeer je het?
1. Zorg dat je Node.js hebt geinstalleerd.
2. Maak een nieuw project met:
```bash
npx sv create my-app
```
3. Beantwoord de vragen. (klik enter)
4. Ga naar de projectmap:
```bash
cd my-app
```
5. Installeer dependencies:
```
npm install
```
6. Start je server:
```
npm run dev
```
7. open de link in de terminal, nu staat je sveltekit app online!


***

# Projectstructuur
Een SvelteKit project heeft standaard deze mappen:
```bash
my-app/
├─ src/
│  ├─ routes/
│  │  └─ +page.svelte
│  ├─ lib/
│  ├─ app.html
│  ├─ hooks.server.js
├─ static/
├─ svelte.config.js
├─ package.json
```
Ik ga elk onderdeel uitgebreid uitleggen:

### src/ - de kern van je project
Alles in de map src wordt door SvelteKit verwerkt. Hierin schrijf je je pagina's, componenten en logica.

### src/routes/ - je pagina's en routes
Deze map is super belangrijk, dit is de router van je app. 
- In Node zou je app.get("/about"...) schrijven.
- In SvelteKit maak je gewoon een bestand:
```bash
src/routes/about/+page.svelte
```
> Dit wordt automatisch /about

Elke map of bestand in src/routes wordt een route(URL).
- +page.svelte --> een pagina (HTML)
- +page.server.js --> serverlogica voor die pagina
- +layout.svelte --> gedeelde layout voor meerdere pagina's