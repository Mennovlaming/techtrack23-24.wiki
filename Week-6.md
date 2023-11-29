## Live zetten met Vercel 

Om het live te zetten met Vercel, hoef je blijkbaar alleen in te loggen met Github, en de juiste repo te selecteren om deze vervolgens te builden. 

Tijdens het live zetten kreeg ik problemen met het laden van de data.json, deze leek hij niet te vinden, ik heb meerdere keren de links aangepast om te kijken of het daar niet aan ligt maar niks leek te werken. 

Ik heb nu als oplossing alle data die ik wil gebruiken weer in het desbetreffende JS bestand gezet, niet de mooiste oplossing die mijn voorkeur heeft, maar op deze manier werkt het nu wel en staat het ook live op Vercel.


```Javascript
const jsonData = [
  { "edition": "ADE 2016", "visitors": 375000, "artists": 1800, "locations": 120, "outside": 20, "events": 450, "arests": 250 },
  { "edition": "ADE 2017", "visitors": 395000, "artists": 2200, "locations": 160, "outside": 30, "events": 500, "arests": 120 },
  { "edition": "ADE 2018", "visitors": 400000, "artists": 2500, "locations": 200, "outside": 40, "events": 550, "arests": 74 },
  { "edition": "ADE 2019", "visitors": 400000, "artists": 2400, "locations": 200, "outside": 40, "events": 500, "arests": 80 },
  { "edition": "ADE 2020 online", "visitors": 100000, "artists": 0, "locations": 0, "outside": 0, "events": 0, "arests": 0 },
  { "edition": "ADE 2021 online", "visitors": 100000, "artists": 0, "locations": 0, "outside": 0, "events": 0, "arests": 0 },
  { "edition": "ADE 2022", "visitors": 450000, "artists": 2500, "locations": 140, "outside": 20, "events": 450, "arests": 100 },
  { "edition": "ADE 2023", "visitors": 500000, "artists": 2900, "locations": 200, "outside": 40, "events": 1000, "arests": 200 }
];
```

Ik heb het vermoeden dat er iets niet goed ging met Async javascript, want aan de link kan het haast niet liggen. Dit is wel iets wat ik in de toekomst nog uit wil zoeken.


### Could haves/ Would haves
Ik zou graag nog dingen uit willen breiden aan dit project, waar ik nu gewoon de tijd niet meer voor heb, ik ga hier wel mee verder om er nog meer uit te halen en dingen te leren. Dingen die ik in de toekomst toe zou willen voegen:

- Fixen van data.json als een extern bestand.
- Meer animaties in de charts, mogelijk met GSAP.
- Ook charts maken voor de andere data. 
- De optel functie laten resetten als er op een link word geklikt.

