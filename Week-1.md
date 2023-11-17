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

Pas de data die binnenkomt aan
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

### Opdracht 1

```Javascript
const data = [
	{
		id: 1,
		name: 'Robert',
		kaas: true,
	},
	{
		id: 2,
		name: 'Vincent',
		kaas: false,
	},
	{
		id: 3,
		name: 'Laura',
		kaas: true,
	},
]

function generateTable() {
/* Always define variables at the top of your scope! */

	let table = document.querySelector('table'); // Grab the entire table
	let theading = document.querySelector('thead tr'); // Grab the row in the thead
	let tbody = document.querySelector('tbody') // Grab the body
	/* We start by taking the property _keys_ instead of the values, we can do this 
		when we are sure the array has normalized data, so all objects are identical in structure
	*/

	/* This looks like magic, but when we dissect it, it's actually quite simple,
		We call on the Object.keys() method with as parameter, the first object in our data array.
		Next, we loop over this using forEach, which yields the 'key' parameter (we can name this whatever
		we want, but key is the most descriptive). Now we have a loop over all object property names / keys!
	*/

	Object.keys(data[0]).forEach(key => {

		/* We have three operations, let's go over them in detail:
			First, we generate a new HTML element, a <th> or table heading. For every entry in the forEach loop
			After that, we insert the name of the key with .textContent, so the <th> has some actual content
			Finally, we append the <th> to the heading, appendChild() will automatically append it to the bottom
		*/

		let newElement = document.createElement('th');
		newElement.textContent = key;
		theading.appendChild(newElement);
	})

	/* This gives us the headings for our table, great! Now for the content...
		As you can see, I name the parameter "obj", short for Object, this time,
		this is because every individual item in the loop now is an object, not the key of an object
	*/
data.forEach(obj => {

		/* First, for every object in the array, we need a new <tr> or table row, let's make it. */

		let tr = document.createElement('tr');
		tbody.appendChild(tr);

		/* The next part is what we call a for...in loop, fed by Object.entries(), you can read more about
			this here https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object/entries
		*/

		for (const [key, value] of Object.entries(obj)) {
			/* If you were to console.log() key and value here, you could see the actual data being
				presented here, we're not going to do so, and rather immediately show it in the HTML
			*/

			let td = document.createElement('td');
			td.textContent = value; // Use the value, not the property / key!
			tr.appendChild(td) // And append it to the row we just made.

		}

	})

}

generateTable();
```


### Opdracht 2

```Javascript
const data = [
	{
		id: 1,
		name: 'ROBERT',
		kaas: false,
		coords: {
			lat: "52.3676",
			long: "4.9041"
		}
	},
	{
		id: "2",
		name: 'viNcent',
		kaas: "true",
		coords: {
			lat: "52.3676",
			long: "4.9041"
		}
	},
	{
		id: 3,
		name: 'laura',
		kaas: true,
		coords: {
			lat: "52.3676",
			long: "4.9041"
		}
	},
]

function generateTable() {
  
  // EDIT THE DATA
  // TURN ID'S INTO NUMBERS, CORRECTLY FORMAT NAMES
  
  const modifiedData = data.map(obj => {
    obj.id = parseInt(obj.id, 10);
    obj.name = obj.name[0].toUpperCase() + obj.name.slice(1).toLowerCase();
    obj.kaas = obj.kaas.toString();
    obj.coords = `lat: ${obj.coords.lat}, long: ${obj.coords.long}`;
    
    return obj;
    
  });
  
  
  // MAKING THE TABLE
  
	// var entireTable = document.getElementsByTagName("table");
  var tableHeading = document.querySelector("thead tr");
  var tableBody = document.querySelector("tbody");
  
  Object.keys(data[0]).forEach(key => {
    let newElement = document.createElement('th');
    
    newElement.textContent = key;
		tableHeading.appendChild(newElement);
  })
  
  data.forEach(obj => {
		let tr = document.createElement('tr');
		tableBody.appendChild(tr); 
    
    for (const [key, value] of Object.entries(obj)) {
			let tableData = document.createElement('td');
			tableData.textContent = value;
			tr.appendChild(tableData);
		}
	})
}

generateTable();
```

### Vrijdag: SVG opdracht
Vrijdag kregen wij les over SVG, hoe dit in grote lijnen werkt, en hoe je deze kan aanpassen en zou kunnen gebruiken in bijvoorbeeld een datavis. Als opdracht mochten wij in codepen een emoji namaken.

https://codepen.io/mennovlaming/pen/vYbBWaG

<img width="1104" alt="image" src="https://github.com/Mennovlaming/techtrack23-24/assets/24406793/f23109f5-c8c0-4a72-a7b2-ed797e36d07d">


