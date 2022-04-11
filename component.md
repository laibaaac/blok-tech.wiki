# Component

## Progressive enhancement

**Wat is een progressive enhancement?**

Eerst begreep ik niet wat een progressive enhancement precies is. Ik heb onderzoek gedaan om achter te komen wat het precies betekent en dit is wat ik heb gevonden:
"Progressive enhancement is a design philosophy that provides a baseline of essential content and functionality to as many users as possible, while delivering the best possible experience only to users of the most modern browsers that can run all the required code." (Progressive Enhancement, MDN)

Bij een Progressive enhancement maak je gebruik van client side javascript. Dit betekent dat website op oude web browsers zonder javascript kunnen werken, omdat het bijvoorbeeld niet ondersteund wordt. Met een progressive enhancement verhoog ik de gebruikerservaring in nieuwe browsers. 

Ik had eerst voor mijn progressive enhancement het ophalen van je locatie en zonder javascript kan je het handmatig in een input veld invoeren. Ik ben jammer genoeg niet verder gegaan met dit enhancement, het was moeilijk te implementeren. Ik zou voor dit een web api gebruiken genaamd geolocation, zo haal je de longitude en latitude van de gebruiker op, om deze om te zetten naar bijvoorbeeld stad moet je reverse geocoding gebruiken. Dit was te ingewikkeld voor mij😅

Mijn nieuwe progressive enhancement is een confirm pop up, ik heb het op 2 formulieren toegepast. Bij de eerste formulier heb ik een pop up geplaatst via javascript, wanneer je een stad selecteert, wordt er gevraagd als de gebruiker zeker is van zijn code. 
Bij de tweede formulier kan je een restaurant zelf doorgeven, daar heb ik een pop up gezet dat het succesvol toegevoegd is.
Als ik de javascript uitschakel werkt het gewoon als normaal!

<img width="440" alt="Schermafbeelding 2022-04-11 om 06 34 35" src="https://user-images.githubusercontent.com/94360732/162665792-a1e0cf56-728a-4b23-a8fb-eb5565837b5a.png">


<img width="440" alt="Schermafbeelding 2022-04-11 om 06 35 03" src="https://user-images.githubusercontent.com/94360732/162665825-9f4c5e38-72ff-40d0-83c6-db35b2522cd3.png">

### Code

`const submit = document.querySelector('#Find');`


`function melding() {`
`confirm("Are you sure about this city?");`
`}`


`submit.addEventListener('click' , melding) ;`


## Feature
Ik wil een matching app maken, je matcht met restaurants die in dezelfde stad bevinden als jij. Ook geef ik de mogelijkheid om een nieuwe restaurant toe te voegen, zo kunnen restaurants zelf inschrijven om op mijn website vertoond te worden. 

Ik wou eerst de restaurants liken en disliken (feature), maar ik vond die heel moeilijk om uit te voeren. 
Nu is mijn feature filteren (op locatie) en het zetten van nieuwe restaurants in mijn database. Bij beide features heb ik een progressive enhancement gezet. 



## Api
Ik wou eerst een api gebruiken waar ik met locatie kan filteren, maar voor de meeste api's moet je een api key hebben en om die api key te maken moet je een betalingsmethode doorgeven. Dit ging dus niet werken. 

Ik had uiteindelijk een api gevonden waar je random maaltijden kan krijgen, zo heb ik een random meal generator gemaakt. 
Dit is de api: https://www.freecodecamp.org/news/creating-a-random-meal-generator/
Dit heb ik ook voor mijn code gebruikt, verder heb ik het stijlgegeven en kwam ik op dit uit!

<img width="385" alt="Schermafbeelding 2022-04-11 om 06 50 18" src="https://user-images.githubusercontent.com/94360732/162667021-cbf35c39-6a6d-49e1-a163-fbe669ac5ae5.png">

### Code 

`const get_meal_btn = document.getElementById("get_meal");`
`const meal_container = document.getElementById("meal");`



`//hier begint het`


`get_meal_btn.addEventListener('click', () => {`

  `fetch('https://www.themealdb.com/api/json/v1/1/random.php')`
    `.then(res => res.json())`
    `.then(res => {`
      `createMeal(res.meals[0]);`
    `})`
    `.catch(e => {`
      `console.warn(e);`
    `});`
`});`

`const createMeal = meal => {`
	`const ingredients = [];`

	`// Get all ingredients from the object. Up to 20`
	`for (let i = 1; i <= 20; i++) {`
		`if (meal[`strIngredient${i}`]) {`
			`ingredients.push(`
				``${meal[`strIngredient${i}`]} - ${meal[`strMeasure${i}`]}``
			`);`
		`} else {`
			`// Stop if there are no more ingredients`
			`break;`
		`}`
	`}`
	`const newInnerHTML = ``
		`<div class="row">`
			`<div class="foto">`
				`<img src="${meal.strMealThumb}" alt="Meal Image">`
			`</div>`
			`<div class="columns seven">`
				`<h4>${meal.strMeal}</h4>`
			
			`</div>`
		`</div>`
		
	``;`

	`meal_container.innerHTML = newInnerHTML;`
`};`




## Bron:https://developer.mozilla.org/en-US/docs/Glossary/Progressive_Enhancement