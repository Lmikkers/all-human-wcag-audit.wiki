## Website: MHC Lelystad | Hockey vereniging
### Lighthouse test
<img width="750" alt="Scherm­afbeelding 2023-10-16 om 11 49 39" src="https://github.com/Lmikkers/the-client-website/assets/94455811/d98dcbff-fc4a-4111-a78d-0871ae3cce1c">

[https://www.mhclelystad.nl/](https://www.mhclelystad.nl/)

***Belangrijkste bevindingen***

* De images hebben geen alt tekst
  * `<img alt="tekst over de afbeelding">`
* De links hebben geen herkenbare naam
  * Dit zou ik oplossen door de linkjes een naam te geven die daarbij hoor en geen lees meer bv te gebruiken.
* Select elementen hebben geen gekoppelde label
  * Dit gaat in dit geval over de formulieren `<form>`, deze zou ik dan een `<form name="">` geven.
* De Headers zijn niet in aflopende volgorde
  * Dit zou ik oplossen door ze op goeie volgorde neer te zetten: h1, h2, h3, h4, h5

* Contrastverhouding is niet voldoende
  * Zie afbeelding hieronder, daar zie je een voorbeeld van het contrast dat het niet goed te lezen is. Je zou hier bijvoorbeeld de tekst kleur zwart kunnen maken of de rode kleur donkerder maken, zodat het contrast hoger wordt. Dit zou je dan later ook bij element inspecteren kunnen checken of het contrast voldoende is.

<img width="500" alt="image" src="https://github.com/Lmikkers/the-client-website/assets/94455811/0aa46e3b-8b6d-40f4-a19e-f1f5259576ac">

### Hand test
**Keyboard**

Ik heb door de website met de hand gelopen, tabs door de pagina. Het werk alleen niet soepel, omdat er een slider in zit waardoor je daar eerst doorheen moet om verder te komen. En je ziet niet gelijk dat je het selecteert want het gaat dan met de automatische slider buiten beeld.

<img width="500" alt="image" src="https://github.com/Lmikkers/the-client-website/assets/94455811/9ba7293b-0dc8-4807-94f2-d5401ea0b4e1">
 
### Screenreader
Ik ben met de screenreader van apple (voice over) er door heen gegaan, dit zijn de volgende punten die mij opvielen:

* De afbeeldingen hebben geen naam, dus zou niet weten wat voor afbeeldingen het zijn > ongeladen afbeelding krijg ik te horen, of een rare link
* Menu heeft heel veel sub-items waardoor je veel items hoort en dat dan verwarrend wordt
* De linkjes hebben geen goeie naam, die er bij past
* De slider op de pagina, daardoor loopt de screenreader een beetje vast hij herhaald hem steeds waardoor je niet vanzelf naar beneden gaat,

### Interactive elements en headings and landmarks
**Interactive elements**

Ik heb de site doorgelopen op de interactieve elementen, zoals buttons en links. Hierbij heb ik gekeken naar of de buttons en links zich onderscheiden en daardoor opvallen. 
* De linkjes en buttons vallen op

Daarna heb ik gekeken naar focus en de hover state, of dit ook opvalt. Ze veranderen allemaal behalve de socialmedia buttons, die krijgen wel een `:hover{ cursor:pointer}` maar veranderd verder niet van kleur, zie foto hieronder.


<img width="500" alt="image" src="https://github.com/Lmikkers/the-client-website/assets/94455811/171c1707-ff8a-47d9-81e6-e0006fbb8c0f">


**headings and landmarks**

**De headings** hebben allemaal een span, voorbeeld: `<h1 class="text-align-center"><span style="font-weight: bold; color: rgb(255, 255, 255);">MHC Lelystad</span></h1>` met een inline style, dit is geen goeie manier, dit kun je beter via style.css doen. Verder staan ze ook niet op chronologische volgorde, dit kan ook veranderd worden. Zo kunnen ze de pagina beter lezen bv met een screenreader.

De website maakt _geen_ gebruik van **landmarks**, zoals header, main en footer. Maar gebruikt divs. Als de website de divs vervangt door landmarks, kan een screenreader springen naar een landmark en dat werkt een stuk fijner.


***

## Kleurcontrast testen 
> Met de app Colour Contrast Analyzer

### 1. Check the contrast for all normal-sized text.

Voor normale tekst zie ik in de footer dat het niet helemaal leesbaar is, maar verder is het allemaal leesbaar.

### 2. Check the contrast for all large-sized text.

De h1 tekst is niet goed leesbaar door lichte achtergrond foto's (header slider). (zie foto bij .5)

### 3. Check the contrast for all icons.

De rode button met witte tekst is de contrast niet helemaal goed, zie afbeelding hieronder.

<img width="500" src="https://github.com/Lmikkers/all-human-wcag-audit/assets/94455811/930a5368-3433-4d1c-96e5-8fcaac4df975">


### 4. Check the contrast of borders for input elements (text input, radio buttons, checkboxes, etc.).

Op deze buttons is de border niet goed qua contrast, zie afbeelding:

<img width="750" src="https://github.com/Lmikkers/all-human-wcag-audit/assets/94455811/e128488c-df07-4f96-83bc-4c6e353d9544">


### 5. Check text that overlaps images or video.

In de header afbeelding en menu gaat dit mis, daar heb je een lichte foto achtergrond met daar over witte tekst.

<img width="750" src="https://github.com/Lmikkers/all-human-wcag-audit/assets/94455811/c88a5c06-0918-4a1f-a48d-3172a87393d9">

Ook gaat het mis met een telefoonnummer die over een foto staat, door de rode kleur en achtergrond foto is dit niet helemaal goed te lezen.

<img width="750" src="https://github.com/Lmikkers/all-human-wcag-audit/assets/94455811/536f955f-31e6-445c-869a-87b12857417f">


### 6. Check custom ::selection colors.

Ze hebben geen custom ::selection, maar het is wel leesbaar:

<img width="750" src="https://github.com/Lmikkers/all-human-wcag-audit/assets/94455811/e5aa02f5-ed7e-41c0-84c4-31534c012a75">


## Presentatie Audit
Nadat we in onze groep onze websites hadden gepresenteerd, deelden we allemaal onze bevindingen. Het viel op dat veel websites weinig aandacht besteden aan de toegankelijkheid ervan. Als feedback kreeg ik de suggestie om ook de mogelijke oplossingen te bespreken, wat zou ik doen om dit te verbeteren.
