# Code style

Onze manier van coderen wordt in dit document vastgesteld. Wij zullen ons hieraan houden, om schone en overzichtelijke code als resultaat te houden. Omdat wij met elkaar samenwerken is het van belang dat de code duidelijk is, zodat een ander met de code verder kan werken zonder onduidelijkheden.

## ES5 of es6
Wij zullen gebruik maken van de functionaliteiten van es6, omdat dit een wat nieuwere versie is dan 5 en meer functionaliteiten biedt, waaronder arrow functions en classes. Wij zijn ook van mening dat es6 een stuk netter oogt dan es5, zie voorbeeld hieronder. 

`// ES6
console.log('Hello ${name}, today is ${today}'); `

`// ES5
console.log('Hello ' + name + ', today is ' + today)`

## Wat voor functies?
Wij hebben gekozen voor promises, omdat wij dit logisch vinden ogen en prettig vinden werken.
Omdat je in 1 oogopslag kunt begrijpen wat er gaat gebeuren is dit voor ons belangrijker, omdat er hierdoor weinig extra commentaar nodig is voor een ander om te begrijpen. 


## Linters
Een script met (vaak zelf) opgestelde regels die zorgen dat jij je code netjes blijft schrijven. Het is geen error-handler, maar zorgt dat jij je aan de regels houdt. Dit is nodig, omdat je als developer vaak met anderen in 1 bestand werkt en jullie allemaal een andere stijl hebben. Om het dan bijvoorbeeld consistent te houden kies je voor een linter. De linter kan bijvoorbeeld ingesteld worden om altijd een ; te gebruiken na iedere afsluiting en om te kiezen voor single of double quotes

### Onze linter
Wij gebruiken ESlint, omdat vaak met de meest voorkomende ook de meeste support en tips te vinden zijn op het internet. 

Wij hebben ervoor gekozen om altijd ; te gebruiken en single quotes' Dit omdat wij het netter eruit vind zien met single quotes en je door ; duidelijk kunt zien waar een functie of regel stopt.


### De rules
`'rules': { 'linebreak-style': [ 'error', 'unix' ], 'quotes': [ 'error', 'single' ], 'semi': [ 'error', 'always' ] `