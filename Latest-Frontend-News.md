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

### EAA in 2026

#### Veranderingen in wetgeving voor websites in 2026

In 2026 veranderen er verschillende regels voor websites binnen Europa. Bedrijven moeten steeds beter rekening houden met privacy, toegankelijkheid en transparantie richting gebruikers. Er wordt ook strenger gecontroleerd of websites zich aan deze regels houden. Dit betekent dat websites duidelijker moeten zijn over hoe ze met gegevens omgaan en dat digitale diensten voor meer mensen toegankelijk moeten zijn.

#### Hoe dit in 2025 was

In 2025 zijn al belangrijke stappen gezet richting deze veranderingen. Zo ging de European Accessibility Act op 28 juni 2025 in. Deze wet zorgt ervoor dat websites en digitale diensten toegankelijk moeten zijn voor iedereen, bijvoorbeeld ook voor mensen met een visuele of motorische beperking. Bedrijven kregen hiermee de verantwoordelijkheid om hun websites beter bruikbaar en inclusiever te maken.

#### Wat er vanaf 2026 nog bijkomt

Vanaf 2026 komen er nog meer regels bij, bijvoorbeeld rondom kunstmatige intelligentie. Met de Artificial Intelligence Act moeten websites duidelijk maken wanneer gebruikers met AI te maken hebben, zoals bij chatbots of automatische systemen. Het doel hiervan is dat bezoekers weten wanneer ze met een computerprogramma communiceren en niet met een persoon.

#### Wat ik hiervan geleerd heb
- Als webdeveloper moet je niet alleen aan design en code denken maar ook aan wetgeving.
- Toegankelijkheid wordt steeds belangrijker bij het maken van websites.
- Websites moeten duidelijk zijn over het gebruik van data en technologie, zoals AI.
- Het is belangrijk om op de hoogte te blijven van nieuwe regels, omdat deze invloed hebben op hoe je websites ontwikkelt.