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

