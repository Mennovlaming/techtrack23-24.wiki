## Async Js

Javascript code word normaal gesproken synchroon uitgevoerd, regel voor regel. 
Met Async js kan je ervoor kiezen om bepaalde taken al uit te voeren als andere nog niet helemaal klaar zijn. Dit kan handig zijn als je bijvoorbeeld data in moet laden van een database of moet fetchen van een API. 

### Callback
Een hoofdonderdeel hiervan is een callback functie, deze callback functie word als een argument aan een andere functie doorgegeven zodat deze pas word uitgevoerd als een bepaalde taak klaar is.


### Promises
Een promise is een object dat representeert of een bepaalde taak is voltooid of is mislukt.

### Async/Await
Met async te plaatsen voor een functie markeer je een functie als asynchroon, en met await wacht je op de voltooiing van een promise.

## Barchart maken D3js

ik ben begonnen met het maken van een barchart in D3js. ik heb data die ik wil gebruiken in een sheets bestand gezet, vanuit hier heb ik het in mijn JS bestand als JSON:  
```JSON
[
  { "edition": "ADE 2016", "visitors": 375000, "artists": 1800, "locations": 120, "outside": 20, "events": 450, "arests": 250 },
  { "edition": "ADE 2017", "visitors": 395000, "artists": 2200, "locations": 160, "outside": 30, "events": 500, "arests": 120 },
  { "edition": "ADE 2018", "visitors": 400000, "artists": 2500, "locations": 200, "outside": 40, "events": 550, "arests": 74 },
  { "edition": "ADE 2019", "visitors": 400000, "artists": 2400, "locations": 200, "outside": 40, "events": 500, "arests": 80 },
  { "edition": "ADE 2020 online", "visitors": 100000, "artists": 0, "locations": 0, "outside": 0, "events": 0, "arests": 0 },
  { "edition": "ADE 2021 online", "visitors": 100000, "artists": 0, "locations": 0, "outside": 0, "events": 0, "arests": 0 },
  { "edition": "ADE 2022", "visitors": 450000, "artists": 2500, "locations": 140, "outside": 20, "events": 450, "arests": 100 },
  { "edition": "ADE 2023", "visitors": 500000, "artists": 2900, "locations": 200, "outside": 40, "events": 1000, "arests": 200 }
]
```

Een interessant filmpje dat ik heb bekeken is deze: https://www.youtube.com/watch?v=BDpBAFvdjYo
Hier word stap voor stap uitgelegd hoe je een barchart kan maken met D3JS. Mijn barchart ziet er nu zo uit: 
//plaats hier screenshot

```Javascript
svg.append('g')
  .selectAll('rect')
  .data(jsonData.sort((a, b) => d3.ascending(+a.edition.match(/\d+/), +b.edition.match(/\d+/))))//sorteren op waarde
  .append('rect')
  .attr('x', (d, i) => x(i))
  .attr('y', height - margin.bottom)
  .attr('width', x.bandwidth())
  .attr('class', 'rectangle')
  .attr('height', 0)
  
  })
  //bepaal de hoogte (y-as) op basis van de visitors
  .attr('y', (d) => y(d.visitors))
  .attr('height', (d) => height - margin.bottom - y(d.visitors));
``` 

Ik wil per editie van ADE verschillende secties hebben, dit heb ik in mijn HTML zo gedaan (per sectie):
```HTML
<section id="section-1">
      <h2></h2>
      <div class="articles">
        <article>
          <h3>Artists</h3>
          <p id="artists-1"></p>
          <h3>Arests</h3>
          <p id="arests-1"></p>
        </article>
        <article>
          <h3>Locations</h3>
          <p id="locations-1"></p>
        </article>
        <article>
          <h3>Events</h3>
          <p id="events-1"></p>
        </article>
      </div>
    </section>
``` 

Vervolgens wil ik vanaf de barchart door kunnen linken naar de desbetreffende section, daar zal ik dus op de een of andere manier anchor point op moeten krijgen. dit was simpel op te lossen met ```Javascript .join('a') ```.
Vervolgens moet op deze anchor points een href komen om deze door te linken naar de juiste section: 
```Javascript
svg.selectAll('a')
  .on('click', function (event, d) {
    event.preventDefault();
    const sectionId = this.getAttribute('href').substring(1);
    const section = document.getElementById(sectionId);
    section.scrollIntoView({ behavior: 'smooth' });
  })
```

Nu ik een basis heb staan, wil ik dat ik de data van de ADE edities dynamisch ik kan laden, het liefst vanaf een externe file. Ik heb een file aangemaakt genaamd data.json en hier de data in verplaatst.

```Javascript
d3.json('./data.json').then((data) => {
``` 
Op deze manier word eerst de data geladen, dan gaat hij met deze data verder door de code heen.


