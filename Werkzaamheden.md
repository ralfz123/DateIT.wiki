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
Rodney: Het afhandelen met de errors/succes berichten heb ik gedaan met connect-flash. Deze NPM package stuurt flashberichten mee naar de client. Een voorbeeld: het inloggen is gelukt aan de server-kant, dus een succes-bericht moet zichtbaar zijn in de browser. In het EJS template staat een regel code die deze flashberichten vanaf de server omzet naar HTML DIV met een class die ik zelf mee geef bijvoorbeeld: error of succes + inhoud van het bericht.
[Pull request 2](https://github.com/ralfz123/dating-app-feature/pull/2)
- Ralf gaat het registratie formulier proberen te fixen, dat alle data naar de database gestuurd wordt.
- Nina gaat de errors afhandelen om de data te pushen naar de database. De gegevens en arrays zijn aangemaakt in de db en de code is geschreven om iets te pushen naar die array toe. Ik heb er gekozen om i.p.v. _id te gebruiken te gaan voor het e-mailadres. Ik krijg nog verschillende errors die ga afhandelen zoals undefined etc. 
- Rodney gaat beginnen met het instellen van sessies.
Rodney: Het is natuurlijk nodig om sessies te hebben als je werkt met inlogsystemen. De sessie wordt aangemaakt bij het inloggen. De gehele record van die gebruiker wordt opgeslagen onder req.session.user . Hierna kun je alles van die gebruiker oproepen zoals : 
req.session.user.voornaam of req.session.user._id bijvoorbeeld. Bij veel functies moet de gebruiker ingelogd zijn, dus wordt er bij de functies vaak gekeken of req.session.user wel bestaat. Als dit niet zo is wordt er weer doorverwezen naar de inlogpagina.
[Pull request 2](https://github.com/ralfz123/dating-app-feature/pull/2)

# Week 8
- Ieder teamlid (feature) had zijn eigen branche. Maar we hebben de branches ```development``` en ```staging``` toegevoegd inclusief Branch protecting rules, omdat dat het proces makkelijker maakt. De features hebben we bovendien ook opgesplitst in meerdere branches, waardoor het werken eraan veel makkelijker wordt. Eerst worden er Pull Requests ingediend bij de ```development``` branche. Er is dan een Review vereist van een van de andere teamleden. Hierna kan pas de Pull Request gemerged worden met de ```development``` branche. Als het concept af lijkt te zijn (```development``` branche), wordt de ```development``` branche gemerged naar de ```staging``` branche. Hier wordt de app getest en gecontroleerd op codestandaarden (ESlinting en es5/es6). Als de app hier goed functioneert en ready-to-use is, wordt de app gemerged naar de ```master``` branche. 
- We hebben Nina haar branch gemerged met de ```master``` branche en samen gekeken of alle routes nu werken.Vervolgens een nieuwe branche aangemaakt met de naam like/dislike. Zodat we alle stappen die we maken opdelen in wat kleinere deeltjes. [Branche like//dislike]( https://github.com/ralfz123/dating-app-feature/tree/Like/Dislike)
- Nina gaat verder met het doorklikken van profielen. Er wordt nog niks gestuurd naar de Arrays like en dislike van de gebruikers. Hij console log wel alles in de terminal, dus moet de error fixxen waarom hij nog niks pushed in de array.
- Er moet nog een functie worden geschreven, dat als je bent ingelogd je niet je eigen profiel te zien krijgt.
- Nu de like functie werkt, moet je ook mensen kunnen disliken en weer kunnen verwijderen. Ook deze handeling moet weer gepushed worden in een array in de DB. hasNotLiked. 
- Rodney gaat beginnen aan de matchfunctie, dus als er een wederzijdse like is.
Rodney: Als persoon A en persoon B elkaar liken moet er een match ontstaan. Deze match moet zichtbaar zijn op de match-pagina. Dit heb ik gedaan door bij de huidige gebruiker in de HasLiked array te kijken welke gebruikers daarin staan. Vervolgens check ik bij ieder van deze gebruikers of deze ook de huidige gebruiker hebben geliked. Als de like wederzijds is wordt deze data opgeslagen in een match-array. Deze array wordt getoond op de match-pagina. Vanaf hier is het mogelijk om de matches ook weer te verwijderen
[Pull request](https://github.com/ralfz123/dating-app-feature/pull/23)
- Rodney gaat beginnen aan het filteren van gebruikers op de like-pagina.
Rodney: Het is natuurlijk de bedoeling dat je alleen personen te zien krijgt die je nog moet liken of disliken. De filters heb ik zo ingesteld dat de huidige gebruiker, de gelikede en gedislikede gebruikers niet getoond worden, omdat dit anders voor fouten zou zorgen. De filter zoekt naar het id van de huidige gebruiker en mails van overige gebruikers in de hasLIked en hasNotLiked array van de huidige gebruiker om deze vervolgens te verbergen.
[Pull request](https://github.com/ralfz123/dating-app-feature/pull/17)



# Week 9 - Beoordeling
- Topic Deployen. Omdat ik veranderd ben van topic moet ik eerst nog onderzoek doen naar het deployen zelf. En de voordelen per hosting server op een rijtje zetten om te kiezen welke het beste bij onze applicatie past. [Deployen](https://github.com/ralfz123/dating-app-feature/tree/Like/Dislike)
- Registratieformulier multi step gefixt - Rodney  
Het registratieformulier willen wij in 2 stappen verdelen. De eerste stap is persoonsgegevens zoals personalia en email+wachtwoord en het tweede deel is het aanvullen van profieldata zoals bio, profielfoto, beroep etc. Dit heb ik gedaan met client-side javascript waaronder EventListeners etc. Het formulier heeft de stappen verdeeld over 2 fieldsets en met knoppen laat ik de ene fieldset verborgen. De gebruiker kan ook nog een stap terug als de gebruiker bij het tweede deel is. [Pull request](https://github.com/ralfz123/dating-app-feature/pull/37)

- Profielfoto uploaden via formulier naar database - Rodney
Rodney: In het registratieformulier is er ook een inputveld om profielfoto te uploaden. Tot op heden was het ons nog niet helemaal gelukt. Ik heb Multer (npm package) hiervoor gebruikt. Met multer kun je een opslagplaats vaststellen en bij een .post aangeven dat je bijvoorbeeld een file wilt opslaan. Wij slaan de bestandsnaam op in de database en de foto in een map op de server. Bij het gebruiken wordt dus de mapnaam aangeroepen en het bestandsnaam vanaf de database. Ook is er een bestandsfilter ingesteld, zodat alleen afbeeldingen geüpload kunnen worden met een max bestandsgrootte.[Pull request](https://github.com/ralfz123/dating-app-feature/pull/29)
- Dislike functie werkt nog niet. Hier moet ik nog even verder aan sleutelen, zodat het ook in de DB array terecht komt.  
- Navigatie bar gemaakt - Rodney
Rodney: Zodra de gebruiker ingelogd is moet er een navigatiebalk zichtbaar zijn met 3 opties. Profiel, home en matches. Hier heb ik een EJS template voor gemaakt met svg icons.[Pull request](https://github.com/ralfz123/dating-app-feature/pull/32)
  
- README gemaakt - Ralf  
- Routes gemaakt mbt profiel pagina en readytostart pagina - Ralf  
- Wiki in orde gemaakt - Ralf  
- Hashen van passwords   
- Styleguide Nina toepassen op app (CSS)
