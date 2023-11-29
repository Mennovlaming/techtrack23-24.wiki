In week 3 leerden we kennis maken met D3js, een Javascript library waarmee het maken van data visualisations door middel van SVG makkelijker word gemaakt. Hiermee kan je vanaf een externe databron of bijvoorbeeld JSON mooie data visualisations creëren. 

### Introductie D3

Om dit te begrijpen, ben ik op Youtube gaan kijken naar een uitleg video en heb ik op freecodecamp een paar opdrachten gemaakt om kennis te maken met simpele dingen ervan zoals hoe je een simpele barchart maakt.

```HTML
<style>
  .bar {
    width: 25px;
    height: 100px;
    /* Add your code below this line */

    
    /* Add your code above this line */
    display: inline-block;
    background-color: blue;
  }
</style>
<body>
  <script>
    const dataset = [12, 31, 22, 17, 25, 18, 29, 14, 9];

    d3.select("body").selectAll("div")
      .data(dataset)
      .enter()
      .append("div")
      .attr("class", "bar")
      .style("height", (d) => (d + "px")) // Change this line
  </script>
</body>
```