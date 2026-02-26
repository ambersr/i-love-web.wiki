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