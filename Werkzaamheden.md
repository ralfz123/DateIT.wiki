Er wordt veel gedaan deze tijd. Hier staat opgesomd wat er per week gedaan wordt.
# Week 6
Dit was de eerste call van het team. Kennismaking zat er niet echt bij, omdat we elkaar al kenden. Tijdens deze call is vooral gesproken over wat de opdracht in houdt en hoe we het gaan aanpakken. Ralf is vervolgens bezig geweest om goede afspraken te maken over wanneer we de calls gaan doen en wat er dan besproken wordt (dat kun je hier zien). We hebben de feature van Rodney gekozen als startpunt van ons concept, omdat hij het meest logische en nette code had. Ralf zorgt ervoor dat het geavanceerder wordt en Nina voegt haar feature liken & matchen toe.

Ralf heeft Rodney zijn repository ge-forked en Rodney en Nina toegevoegd als contributors.


Vandaag wordt de feature van Nina gemerged met de feature van Rodney.

# Week 7
- Ralf heeft zijn multi form en daarbij horende client-side JavaScript toegevoegd aan het team project.  
- Omdat bij Ralf zijn individuele repo Session al is gelukt, gaat Ralf even kijken omdat ook toe te voegen in de team repo
- En Nina moet de wireframes Desktop en Mobiel nog aanpassen. Er moeten pijlen worden toegevoegd die van scherm naar scherm gaan. En een extra pagina voor zowel dekstop en mobiel om bij het registreren meer gegevens in te kunnen vullen. (Profiel foto, bio, functie)[wireflow](https://github.com/ralfz123/dating-app-feature/wiki/Design-and-describe-MVP#wireflow)
In de like feauture zelf moeten de buttons nog aangepast worden zodat ze netjes naast elkaar staan. En dat ze werken, dus wanneer je klikt een volgende gebruiker te zien krijgt met een apart JavaScript bestandje. (swipen.js)
- Iedereen kiest zijn/haar topic.  
- Features samenvoegen --> tot probleem geleid. 
- Ralf gaat client-side javascript toepassen om het registratieformulier op te splitsen in 2 stappen
- We gaan samen kijken naar het uploaden van afbeeldingen naar de database (lukte bij individuele opdracht niet)
- Nina gaat kijken naar het matchen en de profielpagina's + koppeling met een database (staat nu lokaal). Nu als je naar de overzichtspagina gaat van al je matches, staan alle gebruikers die in de database staan. De like en dislike knoppen zijn nog niet gelinkt met de database. Ook moeten de gegevens nog toegevoegd worden aan de database. We gebruiken de Mongo DB Atlas van Rodney. Het gaat hier om de gegevens zoals: Voornaam, achternaam, e-mail, foto, functie, bio, gender, leeftijd. En vervolgens een Array voor het liken en disliken.  
- Rodney zal een kijkje nemen naar het afhandelen van errors aan de client-side, omdat nu alleen nog de errors in de server console staan.
- Ralf gaat het registratie formulier proberen te fixen, dat alle data naar de database gestuurd wordt.
- Nina gaat de errors afhandelen om de data te pushen naar de database. De gegevens en arrays zijn aangemaakt in de db en de code is geschreven om iets te pushen naar die array toe. Ik heb er gekozen om i.p.v. _id te gebruiken te gaan voor het e-mailadres. Ik krijg nog verschillende errors die ga afhandelen zoals undefined etc. 
- Rodney gaat in de wiki aan de slag en gaat helpen waar nodig.


# Week 8
- Ieder teamlid (feature) had zijn eigen branche. Maar we hebben de branches ```development``` en ```staging``` toegevoegd inclusief Branch protecting rules, omdat dat het proces makkelijker maakt. De features hebben we bovendien ook opgesplitst in meerdere branches, waardoor het werken eraan veel makkelijker wordt. Eerst worden er Pull Requests ingediend bij de ```development``` branche. Er is dan een Review vereist van een van de andere teamleden. Hierna kan pas de Pull Request gemerged worden met de ```development``` branche. Als het concept af lijkt te zijn (```development``` branche), wordt de ```development``` branche gemerged naar de ```staging``` branche. Hier wordt de app getest en gecontroleerd op codestandaarden (ESlinting en es5/es6). Als de app hier goed functioneert en ready-to-use is, wordt de app gemerged naar de ```master``` branche. 
- We hebben Nina haar branch gemerged met de ```master``` branche en samen gekeken of alle routes nu werken.Vervolgens een nieuwe branche aangemaakt met de naam like/dislike. Zodat we alle stappen die we maken opdelen in wat kleinere deeltjes. [Branche like//dislike]( https://github.com/ralfz123/dating-app-feature/tree/Like/Dislike)
- Nina gaat verder met het doorklikken van profielen. Er wordt nog niks gestuurd naar de Arrays like en dislike van de gebruikers. Hij console log wel alles in de terminal, dus moet de error fixxen waarom hij nog niks pushed in de array.
- Er moet nog een functie worden geschreven, dat als je bent ingelogd je niet je eigen profiel te zien krijgt.
- Nu de like functie werkt, moet je ook mensen kunnen disliken en weer kunnen verwijderen. Ook deze handeling moet weer gepushed worden in een array in de DB. hasNotLiked. 

# Week 9 - Beoordeling
- Topic Deployen. Omdat ik veranderd ben van topic moet ik eerst nog onderzoek doen naar het deployen zelf. En de voordelen per hosting server op een rijtje zetten om te kiezen welke het beste bij onze applicatie past. [Deployen](https://github.com/ralfz123/dating-app-feature/tree/Like/Dislike)
- Registratieformulier multi step gefixt - Rodney  
- Foto uploaden naar database - Rodney  
- Dislike functie werkt nog niet. Hier moet ik nog even verder aan sleutelen, zodat het ook in de DB array terecht komt.  
- Navigatie bar gemaakt - Rodney  
- README gemaakt - Ralf  
- Routes gemaakt mbt profiel pagina en readytostart pagina - Ralf  
- Wiki in orde gemaakt - Ralf  
- Hashen van passwords   
- Styleguide Nina toepassen op app (CSS)
