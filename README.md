# Bandiera di Cuba in Pure CSS 🇨🇺

Riproduzione della bandiera nazionale di Cuba realizzata esclusivamente con **HTML5** e **CSS3**, senza l'utilizzo di immagini esterne o SVG.

## Caratteristiche Tecniche

* **Dimensionamento Responsive (`vh`):** L'intera struttura e le proporzioni della bandiera (rapporto ufficiale 1:2) sono calcolate tramite unità relativa all'altezza della viewport (`vh`), garantendo una scalabilità uniforme su qualsiasi schermo.
* **Posizionamento Preciso (`position: absolute`):** Gli elementi geometrici sovrapposti — le cinque strisce orizzontali alternati blu e bianco, il triangolo equilatero rosso a sinistra e la stella bianca a cinque punte — sono allineati tramite posizionamento assoluto rispetto al contenitore principale.

## Struttura del Progetto

* `flag.html` — Struttura semantica degli elementi della bandiera.
* `style/style.css` — Stili, proporzioni in `vh` e posizionamento `absolute`.
