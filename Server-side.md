## Templating enigine
Om dit project te kunnen maken heb ik uiteraard een templating engine nodig In deze tijd is er zo veel keuze dat je keuze stress kan krijgen. Om dit te voorkomen heb ik twee templating engines gepakt en bekeken, zodat ik een beter beeld kreeg bij deze templating engines en daardoor de juiste keuze voor mij kon maken. Ik heb gekozen om Handlebars en ejs te bekijken, omdat deze templating engines erg populair zijn.

### ejs
| Voordelen  | Nadelen |
| -------- | ----------- |
| Het heeft een hele goede ingebouwde error systeem waardoor je super snel je fouten kunt vinden| Het is lastiger lezen door <%%>|
| Het is een enorm snelle template engine| Je kunt stukken code niet hergebruiken|
| Als je goed bent in javascript kun je ejs ook makkelijk leren wat het lijkt op elkaar| |


### handlebars
| Voordelen  | Nadelen |
| -------- | ----------- |
| Het is een stuk makkelijker lezen door  {{}}| Er zijn niet veel text editors support, zoals autocomplete |
| Er valt veel over te vinden op het internet| In andere talen heb je er niet veel aan omdat het alleen html code is|
| Je kan makkelijk code van het internet kopiëren en plakken| |


Ik kies voor handlebars. Vooral omdat ik nog nooit met een templating engine heb gewerkt. Het is voor mij dus echt belangrijk dat het leesbaar is, want ik vind nogal lastig allemaal. Het zou dus niet verstandig zijn voor mij om ejs te kiezen want <% %> overal in je code zien staan is een stuk minder overzichtelijk dan {{}}. Ook merk ik dat anderen handlebars kiezen. Dus zou het handig zijn als ik ook handlebars heb zodat ik beter hulp kan krijgen van mijn docent, maar ook van mijn medestudenten. En er is veel uitleg te vinden op het internet over handlebars wat ik ook weg goed kan gebruiken als noob.

Bronnen: 
* https://www.slant.co/options/181/~handlebars-js-review
* https://www.slant.co/options/184/~ejs-review

## Database structure
Om dit project werkende te krijgen heb ik een database gebruikt. Een database is een soort grote ladekast met allemaal informatie. Binnen de ladekast heb je laatjes en in die laatjes zit nog meer informatie/data. Je kunt dan zelf kiezen welke informatie je nodig hebt uit de database en deze koppelen aan jouw applicatie. 

In mijn geval heb ik ook informatie nodig uit de database. Ik maak een filter functie, dus moet ik alles een label kunnen geven, zodat er gefilterd kan worden op de juiste informatie. Dit doe ik met strings. In deze string sla ik informatie van de gebruikers op zoals hun naam, leeftijd maar ook hun doel. Dat is het belangrijkste stukje informatie, want op basis daarvan filter je dus. De gebruikers hebben allemaal een doel. Zodra er gefilterd wordt, vraag ik dus eigenlijk aan de data base of hij alleen nog maar de informatie wilt weergeven van alle accounts die de zelfde doelen hebben. 

Ook kun je zelf informatie terugsturen naar de database. Dit doe ik met een delete functie via de client-side. In plaats van dat je data vraagt van de data base, stuur je deze op. Met dat stukje informatie wat jij opstuurd met dat knopje, kun je een gebruiker permanent verwijderen uit mijn database. Dat stukje informatie is ook een string. Je zegt dan eigenlijk "iedereen die .. heet moet uit de database". De hele database gaat zichzelf af en verwijdert alles wat overeenkomt met jouw opgestuurde stukje informatie.

Dus hoe ziet het er dan uit in een afbeelding?
<img width="911" alt="database" src="https://user-images.githubusercontent.com/94406320/158055610-71deeabd-017c-4bff-81c3-d6b6dcc0dfa6.png">
