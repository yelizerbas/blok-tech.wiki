**Het is niet responsie dus je moet het bekijken door te inspecteren en op een iphonw formaat te doen, het liefst iphone 12 pro**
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