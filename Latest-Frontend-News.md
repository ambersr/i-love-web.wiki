# Latest Frontend News

## Spiral Scrollytelling in CSS With sibling-index()
- Bron: CSS-Tricks
- Link: https://css-tricks.com/spiral-scrollytelling-in-css-with-sibling-index/

### Spiral Scrollytelling CSS

#### Wat het doet:

- Laat elementen in een spiraal verschijnen of bewegen tijdens het scrollen.
- Belangrijkste techniek: sibling-index()
- Geeft de positie van een element onder zijn broers/zussen.
- Hiermee kun je elk element anders draaien of verschuiven.

##### Hoe het werkt:

- HTML: meerdere elementen in een container (<article> of <section>).
- CSS: combineer rotate() + translateX() of translateY() met sibling-index() voor spiraalvorm.
- Scroll-effect: gebruik JavaScript of CSS scroll-timeline om de spiraal te laten bewegen bij scroll.

#### Voorbeeld CSS:

```css
article {
  position: absolute;
  top: 50%; left: 50%;
  transform: rotate(calc(sibling-index() * 30deg)) translateX(100px);
}

```

[Voorbeeld CodePen](https://codepen.io/Amber-Schalker/pen/gbwbodz)

## CSS Border Shapes (border-shape)
- Bron: Una Kravets  
- Link: https://una.im/border-shape/

### Border Shape in CSS

#### Wat het doet:

- Introduceert de nieuwe CSS property **`border-shape`**.
- Hiermee kun je **niet-rechthoekige borders** maken.
- Je kunt vormen gebruiken zoals **polygon, circle of andere custom shapes**.
- Het element zelf krijgt een andere vorm, niet alleen een visueel mask.

#### Belangrijk verschil met `clip-path`:

- `clip-path` → knipt alleen het element visueel af.
- `border-shape` → **verandert de daadwerkelijke vorm van het element**.

Daardoor volgen ook:

- background  
- border  
- box-shadow  
- focus outlines  

automatisch dezelfde vorm.

#### Hoe het werkt:

- `border-shape` gebruikt **shapes vergelijkbaar met `clip-path`**.
- Je definieert een vorm waarin de border wordt getekend.
- De vorm bepaalt hoe de border en de inhoud van het element worden weergegeven.

#### Voorbeeld CSS:

```css
.box {
  border: 4px solid hotpink;
  border-shape: polygon(
    0% 0%,
    100% 0%,
    80% 100%,
    20% 100%
  );
}

```

## EAA in 2026

### Veranderingen in wetgeving voor websites in 2026

In 2026 veranderen er verschillende regels voor websites binnen Europa. Bedrijven moeten steeds beter rekening houden met privacy, toegankelijkheid en transparantie richting gebruikers. Er wordt ook strenger gecontroleerd of websites zich aan deze regels houden. Dit betekent dat websites duidelijker moeten zijn over hoe ze met gegevens omgaan en dat digitale diensten voor meer mensen toegankelijk moeten zijn.

### Hoe dit in 2025 was

In 2025 zijn al belangrijke stappen gezet richting deze veranderingen. Zo ging de European Accessibility Act op 28 juni 2025 in. Deze wet zorgt ervoor dat websites en digitale diensten toegankelijk moeten zijn voor iedereen, bijvoorbeeld ook voor mensen met een visuele of motorische beperking. Bedrijven kregen hiermee de verantwoordelijkheid om hun websites beter bruikbaar en inclusiever te maken.

### Wat er vanaf 2026 nog bijkomt

Vanaf 2026 komen er nog meer regels bij, bijvoorbeeld rondom kunstmatige intelligentie. Met de Artificial Intelligence Act moeten websites duidelijk maken wanneer gebruikers met AI te maken hebben, zoals bij chatbots of automatische systemen. Het doel hiervan is dat bezoekers weten wanneer ze met een computerprogramma communiceren en niet met een persoon.

### Wat ik hiervan geleerd heb
- Als webdeveloper moet je niet alleen aan design en code denken maar ook aan wetgeving.
- Toegankelijkheid wordt steeds belangrijker bij het maken van websites.
- Websites moeten duidelijk zijn over het gebruik van data en technologie, zoals AI.
- Het is belangrijk om op de hoogte te blijven van nieuwe regels, omdat deze invloed hebben op hoe je websites ontwikkelt.

## Prompts voor developers

**Links die ik hiervoor heb gebruikt:**
- https://addyosmani.com/blog/ai-coding-workflow/
- https://thenewstack.io/prompt-engineering-for-developers/

### Wat is een prompt?
Een prompt is eigenlijk alles wat je aan een LLM vraagt. Het is de input die je zelf schrijft om een bepaald antwoord of resultaat terug te krijgen. Hoe je die prompt formuleert, bepaalt voor een groot deel wat je terugkrijgt.

### Wat betekent prompt engineering?
Prompt engineering betekent dat je bewust en slim nadenkt over hoe je je vraag stelt aan AI. Het gaat dus niet alleen om *wat* je vraagt, maar vooral *hoe* je het vraagt.

Als frontend developer kun je AI gebruiken voor dingen zoals:
- code genereren  
- bugs oplossen  
- uitleg krijgen over bepaalde concepten  

Wat ik vooral uit het artikel van Addy Osmani haal, is dat AI pas echt goed werkt als je zelf duidelijk bent.  

Je kunt het eigenlijk vergelijken met samenwerken met een collega:  
als je vaag bent, krijg je ook een vaag antwoord. Maar als je precies uitlegt wat je bedoelt, krijg je veel betere en bruikbare output.

### Hoe schrijf je goede prompts als developer?
Een paar dingen waar je op moet letten:

- **Wees specifiek**  
  Zeg niet alleen “maak een website”, maar benoem welke tools je gebruikt, zoals React, Node.js of een bepaalde library.

- **Geef context**  
  Leg uit wat je doel is, voor wie je iets maakt en wat je al hebt. Bijvoorbeeld: “Ik heb al een formulier, maar de validatie werkt nog niet goed.”

- **Geef structuur aan je vraag**  
  Maak duidelijk wat je verwacht:
  - wil je code?  
  - een uitleg?  
  - een stap-voor-stap oplossing?  

- **Werk iteratief**  
  Verwacht niet meteen het perfecte antwoord. Stel vervolgvragen en stuur bij. Dat hoort er juist bij.

- **Vraag om uitleg (niet alleen code)**  
  Dit helpt je om het zelf beter te begrijpen, in plaats van alleen iets te kopiëren.

### Wat ik hieruit meeneem
Wat ik vooral heb geleerd, is dat een LLM geen “magische oplossing” is, maar meer een tool waar je goed mee moet leren werken.  

Hoe beter jij je vraag stelt, hoe beter het resultaat. En dat maakt prompten eigenlijk ook gewoon een skill die je moet ontwikkelen als developer.

## Vindbaarheid in AI modellen
- Bron: Frankwatching
- Link: https://developers.google.com/search/docs/fundamentals/ai-optimization-guide

### Samenvatting
Het document gaat over hoe websites zichtbaar kunnen blijven in Google Search, nu Google steeds meer AI gebruikt. Denk aan AI-antwoorden of samenvattingen die boven gewone zoekresultaten kunnen verschijnen.

Wat ik interessant vond, is dat Google zegt dat SEO niet verdwijnt door AI. De basis blijft eigenlijk hetzelfde: Google moet je website nog steeds kunnen vinden, lezen en begrijpen.

### Belangrijke punten uit het document zijn:
- Je moet vooral content maken voor mensen, niet alleen voor zoekmachines.
- Goede content is duidelijk, betrouwbaar en nuttig.
- Het gaat niet alleen om zoekwoorden, maar vooral om de waarde voor de bezoeker.
- Technische SEO blijft belangrijk.
-Je hebt geen speciale AI-trucjes nodig om zichtbaar te worden.

Google legt uit dat een website goed opgebouwd moet zijn. De pagina moet snel laden, goed werken op mobiel en makkelijk te begrijpen zijn voor Google. Als een website technisch niet goed werkt, wordt het moeilijker om zichtbaar te worden in zoekresultaten.

Ook vind ik het opvallend dat Google zegt dat je niet speciaal voor AI hoeft te schrijven. Je hoeft dus geen aparte bestanden te maken of teksten kunstmatig aan te passen. Het belangrijkste blijft dat je bezoekers echt helpt met goede informatie.

### Voorbeelden van goede content zijn:
- teksten met duidelijke uitleg
- eigen voorbeelden of ervaring
- betrouwbare informatie
- afbeeldingen of video’s die iets toevoegen
- een logische structuur op de pagina

### Wat ik hiervan geleerd heb
Ik heb geleerd dat AI Search SEO niet vervangt, maar juist verder bouwt op bestaande SEO. Dat vond ik wel interessant, omdat je misschien zou denken dat AI alles verandert.

Voor mij is de belangrijkste les dat een website niet alleen gemaakt moet zijn om hoog in Google te komen. Een website moet vooral nuttig zijn voor de bezoeker.

### Daarom neem ik vooral deze punten mee:
- Schrijf voor mensen, niet alleen voor Google of AI.
- Zorg dat je content echt iets toevoegt.
- Maak je website technisch goed en duidelijk.
- Gebruik geen trucjes, maar focus op kwaliteit.
- Een goede website helpt de gebruiker én is daardoor beter te begrijpen voor Google.

Kort gezegd heb ik geleerd dat kwaliteit steeds belangrijker wordt. Als je content duidelijk, eerlijk en behulpzaam is, heb je meer kans om zichtbaar te blijven, ook in zoekresultaten met AI.

## Experiment animatie reveal tekst
- Bron: CSS tricks
- Link: https://css-tricks.com/revealing-text-with-css-letter-spacing/

Voor deze opdracht heb ik een kleine tekstanimatie gemaakt met HTML en CSS. De animatie werkt met een checkbox. Als je op de checkbox klikt, verschijnt de tekst met een reveal-effect. Klik je nog een keer, dan verdwijnt de tekst ook weer met een animatie.

Het lijkt heel ingewikkeld maar eigenlijk is het heel erg simpel:

1. Je maakt gebruik van `input` element waarmee je de `label` die buiten de input staat in en uit elkaar kan switchen
2. Op het label element `letter-spacing: -1ch` om de letters eerst over elkaar heen te laten vallen.
3. Wanneer input:checked + label is laat dan de tekst zichtbaar worden met een animaite.

Zie de code hieronder:

```
label {
  letter-spacing: -1ch;
  color: #fff;
  opacity: 0;
  transition: letter-spacing 0.6s, opacity 0.4s;
}

input:checked + label {
  letter-spacing: 0ch;
  opacity: 1;
}
```

Eigenlijk een hele simpele manier waar je dus helemaal geen JS voor nodig hebt. Ik vond het erg leuk om dit experimentje te doen. Dit laat ook zien dat je ontzettend veel met alleen CSS kan.

Link naar het experiment in CodePen: https://codepen.io/Amber-Schalker/pen/emBMOLw

