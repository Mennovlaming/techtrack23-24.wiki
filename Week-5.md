Deze week is er een workshop gegeven over geo data, helaas was ik ziek deze week en heb ik hier niet bij kunnen zijn. Wel heb ik hier even research naar gedaan om bij te blijven. 

https://www.d3indepth.com/geographic/
https://www.youtube.com/watch?v=FsDyelH58F0
https://www.youtube.com/watch?v=urfyp-r255A

## Pie chart
Om verder te gaan met het project, heb ik besloten dat ik nog een grafiek wil hebben, dit keer een pie chart. Na wat research en filmpjes gekeken te hebben, zie ik dat het op ongeveer dezelfde manier werkt als de bar chart, alleen doe ik deze wat minder uitgebreid.


```Javascript
const width = 250;
  const height = 250;
  const radius = Math.min(width, height) / 2;

  //kleurenschema
  const color = d3.scaleOrdinal().range(["#3b3b3b", "#FDCF57"]);

  //maak de piechart
  const pie = d3.pie().value(d => d.value);

  //maak een 'arc' met de bepaalde radius
  const arc = d3.arc()
    .outerRadius(radius - 10)
    .innerRadius(0);

  //maak de SVG-container
  const svg = d3.select(`#pie-chart-${index}`).append("svg")
    .attr("width", width)
    .attr("height", height)
    //.attr, .append, hetzelfde als de barchart
    .append("g")
    .attr("transform", `translate(${width / 2},${height / 2})`);

  //hier wordt de chart getekend
  const arcs = svg.selectAll(".arc")
    .data(pie(pieData))
    .enter().append("g")
    .attr("class", "arc");

  //vul met de desbetreffende kleur
  arcs.append("path")
    .attr("d", arc)
    .style("fill", d => color(d.data.label));
}
```

