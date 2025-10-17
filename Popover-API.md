# Onderzoek: Hoe kan ik een progressive enhanced hamburger-navigatie maken?

_Tijdens mijn project ben ik begonnen met het onderzoeken van hoe ik een hoofdnavigatie kan maken die toegankelijk is. Ik wilde vooral weten hoe ik dat op een manier kon doen die werkt zonder afhankelijk te zijn van JavaScript, want dat past bij het principe Progressive enhancement._

`Ik had dus een hoofdvraag:`

> Hoe kan ik een navigatie bouwen die in elke browser werkt, ook als er geen JavaScript aanstaat, en die ik daarna stap voor stap kan enhancen.


***

### hoe ik op de Popover API kwam
Ik begon met een algemeen onderzoek naar "hamburgermenu zonder JavaScript". Ik kwam verschillende benaderingen tegen, zoals de checkbox hack of het gebruik van details en summary.

Ik besprak mijn onderzoek naar het vinden van een passende techniek met een klasgenoot. Die vertelde over iets nieuws: de Popover API. Dat maakte me nieuwsgierig, want het klonk als een oplossing die goed aansluit bij progressive enhancement.

Ik ben toen verder gaan onderzoeken en kwam uit bij:

- [MDN Docs](url), waar de Popover API en de werking van de attributen helder worden uitgelegd.
- [Web.dev](), dat bevestigde dat de Popover API sinds 2025 in de officiele Web Platform Baseline zit (dus breed ondersteund).
- [Frontend.fyi](), waar nieuwe CSS functies worden besproken die handig zijn bij popovers


***

## Wat is de Popover API?
De Popover API is een nieuwe HTML functionaliteit waarmee je kleine stukjes interface kunt tonen bovenop de rest van je pagina. Denk aan een melding of in mijn geval een uitklapbare menu.

Normaal moet je daar JavaScript voor gebruiken:
- Je moet zelf bijhouden of iets open of dicht is, zorgen dat de focus goed blijft werken etc.

De Popover API doet dat allemaal automatisch.
Je hoeft de browser alleen te vertellen welk element een popover is, en welke knop het opent of sluit. De browser begrijpt het gedrag en zorgt voor de juiste toegankelijkheidsregels, focusvolgorde en afsluitlogica.

Wat ik hier interessant aan vond, is dat het volledig declaratief is, je beschrijft _wat je wilt laten gebeuren_, niet _hoe je het technisch uitvoert_. Dat sluit perfect aan bij moderne webprincipes, waar je de browser zoveel mogelijk native laat doen.

***

## Hoe werkt de Popover API technisch?
De Popover API is een nieuwe manier voor de browser om te begrijpen dat een bepaald element tijdelijk boven de rest van de pagina moet verschijnen. Je kunt het zien als een soort mini interface laag die de browser zelf beheert, zonder dat je daar JavaScript voor hoeft te schrijven. Het maakt gebruik van een paar nieuwe HTML attributen waarmee je de browser kunt vertellen wat er moet gebeuren, zonder dat je daar JavaScript voor nodig hebt.

Het belangrijkste attribuut is popover.
- Dat vertelt de browser dat dit element tijdelijk bovenop de rest van de pagina mag verschijnen.

```HTML
<div popover> Dit is mijn popover</div>
```

Zolang dit element niet "geopend" is, is het volledig onzichtbaar en neem thet geen ruimte in de layout in. Wanneer het wel geopend wordt, plaatst de browser het automatisch in de top layer. Dat is een speciale laag boven de normale pagina.

De browser regelt dan automatisch dat:
- de rest van de pagina tijdelijk geen focus krijgt,
- het popover boven andere elementen wordt geplaatst,
- en dat het vanzelf sluit als je buiten het venster klikt of op ESC drukt (in de standaard "auto" stand).

Zo hoef je dus niet meer te werken met display: none;, z-index of handmatige scripts.

De browser begrijpt dit gedrag natively.


***

## Hoe weet de browser wat open of dicht moet?
Om te bepalen wat er geopen dof gesloten moet worden, gebruik je het attribuut popovertarget. Dat koppel je aan een knop of ander interactief element dat verwijst naar het id van je popover.

```HTML
<button popovertarget="menu">Open menu</button>
<nav id="menu" popover>...</nav>
```

De knop zegt in feite:

> Browser, als ik geklikt word, open dan het element met id "menu".

Standaard wisselt de browser automatisch tussen open en dicht, dat heet togglegedrag. Je kunt dit eventueel aanpassen door expliciet te zeggen:

- popovertargetaction="show" (altijd openen)

- popovertargetaction="hide" (altijd sluiten)

Dit werkt allemaal zonder extra scripts of eventlisteners. De browser houdt zelf bij wat de huidige toestand is.


***

## Hoe het eruit ziet in de layout
Wanneer een popover opent, wordt het element visueel boven de rest van de pagina geplaatst. Het wordt niet opnieuw gepositioneerd in de normale layout, maar als het ware erbovenop gelegd.

Je kunt met CSS inspelen op die open/dicht status via de pseudo class :popover-open. Daarmee kun je bijvoorbeeld een fade in of slide down animatie maken.

```CSS
[popover]:popover-open {
  /* stijlen die gelden wanneer het popover open is */
}
```

***

## Waarom dit aansluit op Progressive enhancement
Tijdens mijn onderzoek kwam ik erachter dat de Popover API een heel goed voorbeeld is van wat Progressive enhancement betekent.

Dat principe houdt in dat je:

1. Eerst een basis maakt die werkt met alleen HTML (puur semantiek & inhoud)
2. Daarna voeg je verbeteringen toe met CSS, JS (moderne browser features)
3. En als de browser die extra features niet ondersteunt, blijft de basis gewoon bruikbaar

De Popover API past hier goed bij, omdat:
- Het volledig werkt op HTML niveau (zonder JS)
- Oudere browsers die het attribuut niet kennen het gewoon negeren
- Met CSS extra lagen kunt toevoegen, zoals animaties en transities.

Dat betekent dus dat je stap voor stap kunt bouwen: eerst een gewone navigatie, dan verrijk je die met popover gedrag, en daarna maak je hem visueel mooier en soepeler.


***


## Hoe de Popover API helpt met toegankelijkheid
De Popover API is ontworpen met toegankelijkheid in gedachten. Wat vroeger lastig was om goed te doen met JavaScript, doet de browser nu automatisch.

### Focusmanagement
Als het popover opent, verplaatst de browser de focus automatisch naar binnen. Als het sluit, gaat de focus terig naar het element dat het opende. Zo raken toetsenbordgebruikers niet verdwaald.

### Light dismiss behavior
In de standaardmodus (popover of popover="auto") wordt het popover automatisch gesloten als iemand buiten het venster klikt of de Esc toets indrukt. Dit heet light dismiss en hoort bij verwacht gebruikersgedrag.

### Screenreader semantiek
Een geopend popover komt in de top layer. Screenreaders herkennen dat als een tijdelijk interface element. De browser zorgt er dus voor dat de juiste context wordt meegestuurd, je hoeft geen extra aria attributen te gebruiken om het basaal toegankelijk te maken.

Met andere woorden:
Je krijgt veel toegankelijkheid gratis


***

