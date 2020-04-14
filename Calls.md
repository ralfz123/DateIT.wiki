# Week 6
## 23 maart 15:00
#### Wat is er besproken/vastgelegd? Welke beslissingen zijn er gemaakt?
Dit was de eerste call van het team. Kennismaking zat er niet echt bij, omdat we elkaar al kenden. Tijdens deze call is vooral gesproken over wat de opdracht in houdt en hoe we het gaan aanpakken. Ralf is vervolgens bezig geweest om goede afspraken te maken over wanneer we de calls gaan doen en wat er dan besproken wordt (dat kun je [hier]() zien). We hebben de feature van Rodney gekozen als startpunt van ons concept, omdat hij het meest logische en nette code had. Ralf zorgt ervoor dat het geavanceerder wordt en Nina voegt haar feature liken & matchen toe.

Ralf heeft Rodney zijn repository ge-forked en Rodney en Nina toegevoegd als contributors.

## 26 maart 11:00
#### Wat is er besproken/vastgelegd? Welke beslissingen zijn er gemaakt?
We hebben vandaag nog een keer de opdracht besproken en een recap gehouden van de vorige call. Vandaag wordt de feature van Nina gemerged met de feature van Rodney.

___
# Week 7
## 30 maart 14:00
#### Wat is er besproken/vastgelegd? Welke beslissingen zijn er gemaakt?
Vandaag hadden we een team call met Danny om 15:10. We vonden het handig om als team daarvoor nog even samen te komen. We hebben gekeken naar de Wireframes van Nina. Er moeten nog pijlen worden toegevoegd en het chat scherm kan weg gehaald worden. Omdat we alleen de features: inloggen/registreren en liken/matchen hebben. 
Omdat bij Ralf zijn individuele repo Session al is gelukt, gaat Ralf even kijken omdat ook toe te voegen in de team repo. Rodney gaat even kijken om de foto's van de profielen toe te voegen aan de database. En Nina moet de wireframes nog aanpassen en de buttons aanpassen en dat je door kan klikken naar de volgende gebruikers. 

In de call met Danny hebben we besproken hoe het nu gaat als team en welke topics alle teamleden hebben gekozen.  

## 31 maart 12:00
#### Wat is er besproken/vastgelegd? Welke beslissingen zijn er gemaakt?
We gaan nu echt beginnen aan het project. We hebben de taken verdeeld en de probleempunten besproken. De problemen waren het mergen van de verschillende branches en het oplossen van database problemen. We gaan ook gelijk een start maken met onze topics. Nina heeft haar topic vanaf nu veranderd naar het deployen van het eindresultaat, omdat dit beter zou passen in de situatie. Rodney heeft zijn topic ook veranderd naar handling exceptions, omdat alle passport-tutorials werken met mongoose en dan alles omgegooid moet worden.

Wie gaat wat doen?
- Ralf gaat client-side javascript toepassen om het registratieformulier op te splitsen in 2 stappen
- We gaan samen kijken naar het uploaden van afbeeldingen naar de database (lukte bij individuele opdracht niet)
- Nina gaat kijken naar het matchen en de profielpagina's + koppeling met een database (staat nu lokaal)
- Rodney zal een kijkje nemen naar het afhandelen van errors aan de client-side, omdat nu alleen nog de errors in de server console staan.

## 3 april 15:00
#### Wat is er besproken/vastgelegd? Welke beslissingen zijn er gemaakt?  
Na de call vandaag met Janno van Project Tech, zijn we zelf nog een call begonnen. We hebben hier nog even overlegd hoe het allemaal gaat en welke stappen er gedaan moeten worden.  

Het concept - afspraken:  
- Ralf gaat het registratie formulier proberen te fixen, dat alle data naar de database gestuurd wordt.
- Nina gaat de errors afhandelen om de data te pushen naar de database.
- Rodney gaat in de wiki aan de slag en gaat helpen waar nodig.

Het samenwerken - afspraken:
- Vaak committen
- Code reviews bij elkaar doen
- Pull requests doen
- Na de code review en goedgekeurd, mergen naar ```master``` branch
___
# Week 8
## 6 april 13:00
#### Wat is er besproken/vastgelegd? Welke beslissingen zijn er gemaakt?
Zo...het individuele Back-end gedeelte is afgerond. We hebben nu meer tijd om aan het teamproject te zitten. We hebben afspraken gemaakt om vandaag aan de slag te gaan met:  

- Ralf gaat het registratie formulier proberen te fixen, dat alle data naar de database gestuurd wordt.
- Nina gaat de errors afhandelen om de data te pushen naar de database en Rodney helpt hierbij.

Vanmiddag om 16:30 hebben we nog een call om te bespreken hoe het gegaan is en of iemand ergens tegen aan is gelopen.

## 6 april 16:30
#### Wat is er besproken/vastgelegd? Welke beslissingen zijn er gemaakt?
We hebben besproken of alle taken van vandaag zijn gelukt. We hebben Nina haar branch gemerged met de master branche en samen gekeken of alle routs nu werken. Je komt nu na het registeren gelijk op de browse pagina van geregistreerde gebruikers. Alleen kan je nog niet doorklikken. Hier wordt morgen verder aan gewerkt.

## 7 april 11:00 - Nina
#### Wat is er besproken/vastgelegd? Welke beslissingen zijn er gemaakt?
We hebben vandaag afgesproken om aan de slag te gaan met:
- Ralf verder met registeren/ foto's uploaden.
- Rodney gaat verder met de topic en help waar nodig is. 
- Nina gaat verder met het doorklikken van profielen. 

Verder moet er nog een functie worden geschreven, dat als je bent ingelogd je niet je eigen profiel te zien krijgt. 

Vanmiddag om 15:30 hebben we nog een call om te bespreken hoe het gegaan is en of iemand ergens tegen aan is gelopen.

## 9 april 13:00
#### Wat is er besproken/vastgelegd? Welke beslissingen zijn er gemaakt?
We hebben de hele werkwijze omgegooid. We gaan nu werken met master, staging en development branches. Onder de development branch gaan wij per feature/functie een branch aanmaken, zodat we die daarna kunnen mergen met development na een review. We hebben issues aangemaakt en gekoppeld aan projects en assigned aan teamleden, zodat iedereen weet wat hij moet doen.

Ralf gaat zich bezig houden met profielregistratie en uploaden van profielfoto's. 
Nina gaat beginnen aan de like/dislike functie en *optioneel aan matchfunctie
Rodney gaat beginnen aan het filteren van gebruikers en daarna *optioneel aan matchfunctie.

Ralf heeft de GitHub branche protecting gemaakt zodat er bij een Pull Request eerst code Review gedaan moet worden en dan pas gemerged kan worden naar de ```development``` branch. Directe merging naar ```development```, ```staging``` en ```master``` branch kan niet.

Rond 15:00 doen wij opnieuw een call om te bespreken hoe het ging en wat de voortgang is.

## 9 april 15:00
#### Wat is er besproken/vastgelegd? Welke beslissingen zijn er gemaakt?
We hebben een aantal functies opgelost en we hebben aan elkaar uitgelegd hoe het zit met de Pull Requests naar de ```development``` branch en het reviewen ervan en daarna mergen naar de ```development``` branch. Er is vandaag een hoop gedaan en we zijn erg vooruit gegaan. Er is nu tijd voor ontspanning, maar sommige teamleden gaan ook nog door. De volgende dag zal er als eerst dus een ```git pull``` moeten worden gedaan om de laatste update te hebben van de app. De volgende call is morgen om 12:00 uur. 

## 10 april 12:00 - Nina
#### Wat is er besproken/vastgelegd? Welke beslissingen zijn er gemaakt?

___
# Week 9 - Beoordeling
## 13 april 12:00 - Ralf
#### Wat is er besproken/vastgelegd? Welke beslissingen zijn er gemaakt?
We zijn vandaag flink bezig geweest met de app. We zijn heel ver gekomen. De doelen die vandaag behaald zijn, zijn:  
✅ Registratieformulier multi step fixen - Rodney  
✅ Foto uploaden naar database - Rodney    
✅ Like functie fixen - Nina  
✅ Navigatie bar gemaakt - Rodney  
✅ README gemaakt - Ralf  
✅ Routes gemaakt mbt profiel pagina en readytostart pagina - Ralf  
✅ Wiki in orde gemaakt - Ralf 

Ook moeten er nog een aantal dingen gefixt worden, namelijk:  
❌ Een match verwijderen uit je matchlijst   
❌ Het disliken van een user   
❌ Hashen van passwords (is al voor een deel gelukt)  
❌ Styleguide Nina toepassen op app (CSS)  
❌ Deployen van de app    

## 14 april 12:00 - Rodney
#### Wat is er besproken/vastgelegd? Welke beslissingen zijn er gemaakt?
We hebben samen de laatste aanpassingen gedaan aan de wiki. De teamleden hebben hun nieuwe topic bijgevoegd en de uitgevoerde werkzaamheden per week duidelijk omschreven. 
We hebben afgesproken dat wij alle 3 een reflectie schrijven en dat dit + wiki vóór 12:00 (deadline project) af moet. Na 12:00 gaan wij nog even verder aan de code:

- Nina gaat verder met de dislike-functie. Deze heeft wat kleine errors
- Ralf gaat verder met het hashen van passwords. Deze is ook bijna klaar op wat errors na.
- Rodney gaat beginnen aan de CSS, zodat de gehele APP eruit ziet zoals op de wireflows.

Vandaag(of morgenochtend) zal ook de gehele app getest worden(door team) in de staging-branch en na goedkeuring gedeployed worden (door Nina).

## 15 april 12:00 - Dingen doornemen als team - Nina
#### Wat is er besproken/vastgelegd? Welke beslissingen zijn er gemaakt?

## 16 april 12:00 - DAG VAN MONDELING
#### Wat is er besproken/vastgelegd? Welke beslissingen zijn er gemaakt?
