## Dinsdag

### Opdracht 1

Ik heb hier geleerd hoe ik verschillende soorten data als nummers kan krijgen met data.map.
```Javascript
const data = [
	1,
	2,
	"3",
	"4",
	5
]

function convertArrayStringsToNumbers() {
	let newData = data.map(item => {
		 return parseInt(item, 10);
	})

	console.log(newData);
}

convertArrayStringsToNumbers();
```

### Opdracht 2

Hier moesten we de volgende namen in data in normale tekst weergeven, met alleen eerste letter hoofdletter.
```Javascript
function convertArrayStringsToCapitalized() {
  const data = [
    "robert",
    "vincent",
    "lAuRa",
    "Cas",
    "wIMER",
    "rOOs"
  ];

  const capitalizedData = data.map(name => {
    //map door data heen, maak de eerste letter hoofdletter, de rest lowercase
    return name.charAt(0).toUpperCase() + name.slice(1).toLowerCase();
  });

  console.log(capitalizedData);
}

convertArrayStringsToCapitalized();

```

### Opdracht 3
Pas de data die binnenkomst aan
```Javascript
function transformArrOfObj() {
  const transformedData = data
    .map(person => {
      //de naam naar hoofdletters voor de eerste letter en kleine letters voor de rest
      const normalizedName = person.name.charAt(0).toUpperCase() + person.name.slice(1).toLowerCase();

      //leeftijd naar een getal veranderen
      const age = parseInt(person.age);

      //return object met nieuwe gegevens
      return {
        name: normalizedName,
        age: age,
        residence: person.residence,
      };
    })
    .filter(person => {
      //filter de personen op basis van leeftijd
      return person.age < 30;
    });

  console.log(transformedData);
}

transformArrOfObj();

```

## Donderdag
