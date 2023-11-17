## Week 1 
### Opdracht 1

Ik heb hier geleerd hoe ik verschillende soorten data als nummers kan krijgen met data.map.
`const data = [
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

convertArrayStringsToNumbers();`

### Opdracht 2

Hier moesten we de volgende namen in data in normale tekst weergeven, met alleen eerste letter hoofdletter.
`function convertArrayStringsToCapitalized() {`
  `const data = [`
    `"robert",`
    `"vincent",`
    `"lAuRa",`
    `"Cas",`
    `"wIMER",`
    `"rOOs"`
  `];`

  `const capitalizedData = data.map(name => {`
    `//met .map ga je door de hele data heen, de eerste letter maak je hoofdletter, de rest niet.
    `return name.charAt(0).toUpperCase() + name.slice(1).toLowerCase();`
  `});`

  `console.log(capitalizedData);`
`}`

`convertArrayStringsToCapitalized();`
