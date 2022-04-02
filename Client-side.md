**Het is niet responsie dus je moet het bekijken door te inspecteren en op een iPhone formaat te doen, het liefst iPhone 12 pro :) Als ik tijd had, had ik het ook responsive gemaakt, maar helaas!**
## Progressive enhancement
### Wat is progressive enhancement
Progressive enhancement is een verbetering in jouw ontwerp die de best mogelijke ervaring aanbiedt aan de gebruikers die de modernste browsers hebben. Het werkt dus niet voor iedereen. Jouw ontwerp en functionaliteiten moeten ook werken voor gebruikers die niet de modernste browsers hebben.

### Hoe heb ik het toegepast
Voor mijn progressive enhancement heb ik darkmode toegepast. Darkmode wordt met liefde gebruikt door enorm veel mensen, behalve door mij 👹👹. Ik merk dat mensen het erg vervelend vinden als apps en dergelijke geen darkmode functie hebben, dus heb ik het toegevoegd. Maar hoe is dit dan progressive enhancement? Als je zelf darkmode aan hebt staan in jouw instellingen staat mijn applicatie automatisch al op darkmode. Dus dan werkt het zonder javascript. Als je een moderne browser hebt, en jouw javascript staat aan, kun je het aan- en uitklikken op mijn applicatie zelf. Je kunt dan makkelijker switchen. Je hoeft je voorkeuren op jouw computer niet aan te passen. Dit is erg handig als je het alleen voor een specifieke moment wilt aanpassen, en niet jouw hele computerinstellingen wilt veranderen. Het werkt dus voor alle gebruikers, maar wel beter voor de gene met een moderne browser 😌. 

Ook heb ik een tweede functie toegevoegd. Eerst kon je op filter klikken en ging het door naar een lege pafgina zonder gebruikers. Nu kun je niet meer verder omdat het required is. Dit werkt zonder JavaScript, je krijgt dan een default melding. Met JavaScript aan krijg je ook een melding. De melding ziet er mooier uit en wordt ondersteund met JavaScript waardoor het de gebruikerservaring verbeterd.

Bronnen:
* https://developer.mozilla.org/en-US/docs/Glossary/Progressive_Enhancement


## JavaScript Concepts
Code blijft zich ontwikkelen. We zijn inmiddels alweer overgestapt van ES5 naar ES6. Hier komen natuurlijk wat verschillen bij kijken. Het eerste verschil is het aanmaken van variabelen. Eerst deden we dit met var, nu gebruiken we const en let. Ook Gebruikten we eerst " " of ' ', dit is nu veranderd naar ` `.

Voorbeeld van een oud stukje code:
```
// ES5
var menuButton = document.querySelector("nav button");
var crossButton = document.querySelector("nav ul button");
var navElement = document.querySelector("nav");

// ES6
const menuButton = document.querySelector(`nav button`);
const crossButton = document.querySelector(`nav ul button`);
const navElement = document.querySelector(`nav`);
```

Ook is er veradering gekomen in hoe we functies nu opschrijven en koppelen aan een eventlistener. Eerst schreef je de functie en eventlistener apart op, en voeg je ze samen tot een door ze aan elkaar te koppelen. In ES6 hoeft dit niet. Je kunt het samen schrijven in een geheel.

Voorbeeld van een oud stukje code:
```
// ES5
function onMenu() {
  navElement.classList.add("showMenu");
}

function offMenu() {
  navElement.classList.remove("showMenu");
}

menuButton.addEventListener("click", onMenu);
crossButton.addEventListener("click", offMenu);

// ES6
  menuButton.addEventListener("click", () => {
  navElement.classList.add(`showMenu`);
});

  crossButton.addEventListener("click", () => {
  navElement.classList.remove(`showMenu`);
});
```

## API
Om een API toe te passen in mijn applicatie moet ik natuurlijk eerst begrijpen wat het is. API staat voor Application Programming Interface. Een API zorgt ervoor dat twee applicaties tussen elkaar kunnen communiceren. Elke keer wanneer je een app gebruikt, maak je gebruik van een API. De app maakt een connectie met het internet en verzend data naar een server. Deze server haalt die gegevens op en stuurt dit terug naar je app. Denk bijvoorbeeld aan het boeken van een vlucht. Wanneer je online naar vluchten zoekt, zijn er een aantal keuzes die je kan maken. Je kiest de datum, stad, stoel bagage etc. Om je vlucht te boeken moet je toegang hebben tot die informatie uit de database van de luchtvaartmaatschappij. As die informatie wordt uit een een API gehaald en laten zien op jouw scherm.

Een API is dus een set instructies die ervoor zorgt dat softwareprogramma's onderling kunnen communiceren. Met een API is het dus gemakkelijker om een programma te ontwikkelen. Als ontwikkelaars code schrijven, hoeven ze niet vanaf nul te beginnen. Met API’s hoeven developers een stuk minder code schrijven. Het werkt dus een stuk sneller.

Ik vond het best lastig om een API te vinden die ging over sport of voeding die paste bij mijn concept. De API die ik heb gebruikt is: https://icanhazdadjoke.com. Dit is een API die dadjokes gegenereerd. Zo kan ik de gebruikers 'opvrolijken' als je geen leuke gymbuddy hebben kunnen vinden. Zo ziet het er dan uiteindelijk uit:

<img width="1207" alt="Schermafbeelding 2022-04-02 om 22 12 12" src="https://user-images.githubusercontent.com/94406320/161399604-c8510ef1-8495-495d-8bb1-b9e2ac09cd09.png">


Bronnen:
* https://icanhazdadjoke.com.
* https://codepen.io/FlorinPop17/full/dyyEvVV