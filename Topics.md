# Topics
## Week 6
Deze week zijn we begonnen met het kiezen van een topic. Bovendien is er ook research naar het topic gedaan. De topics die gekozen zijn, zijn:  
- [Hash the passwords you store in the database](https://github.com/ralfz123/dating-app-feature/wiki/Topics#hash-the-passwords-you-store-in-the-database---ralf)
- [Authenticate users with passport.js](https://github.com/ralfz123/dating-app-feature/wiki/Topics#niet-toegepast---authenticate-users-with-passportjs---rodney)
- [Handling Exceptions with connect-flash](https://github.com/ralfz123/dating-app-feature/wiki/Topics#handling-exceptions-with-connect-flash---rodney)
- [Use Helmet to set HTTP headers](https://github.com/ralfz123/dating-app-feature/wiki/Topics#niet-toegepast---use-helmet-to-set-http-headers---nina)
- [Deployment](https://github.com/ralfz123/dating-app-feature/wiki/Topics#deployment---nina)



## Hash the passwords you store in the database - Ralf
Een goede manier om nog meer jouw app/systeem te beveiligen is het hashen van passwords. Op deze manier wordt het voor inbrekers nog moeilijker om beveiligde informatie te achterhalen.

### Hashing passwords
Hashing passwords is het vertalen van een password naar een 'gecodeerde' password die niet meer terug geconverteerd ('unhashed') kan worden naar het originele password. Hiermee bedoel ik dat passwords die door de gebruiker op de website zijn ingevuld, vervormd zijn in de database van het systeem zodat hackers bijvoorbeeld moeilijk de wachtwoorden van gebruikers kunnen achterhalen.

> Hashing is de oplossing om wachtwoorden veilig op te slaan in de database.

Maar laat ik aan het begin beginnen. Stel, je bent een nieuwe gebruiker op een website en je wordt geacht een account aan te maken. Je maakt een account aan en vult hier persoonlijke gegevens in. Ook wel; **gevoelige informatie**. Wachtwoorden behoren tot deze gevoelige informatie. Je wilt niet dat deze informatie zomaar op het web terecht komt, daarom wil je dat deze informatie in een beschermde en beveiligde omgeving bewaard wordt. Dit is om te voorkomen dat hackers/inbrekers jouw persoonlijke informatie en dus wachtwoord kunnen achterhalen.

Hieronder zie je een overzichtelijke weergave wat zo'n Hashing Algoritme doet:  
<img src="https://cdn.auth0.com/blog/hashing-one-way-road-to-security/hash-flow.png" width="400" />

Maar...hoe doe je dit? Nou door het principe Hashing passwords toe te passen. Dat gaat als volgt in zijn werk. De gebruiker voert client-side zijn wachtwoord op de website in en slaat zijn gegevens op. De server ontvangt dit wachtwoord server-side (plain text) en haalt dit wachtwoord door de _Hash function_ heen. De Hash function zorgt ervoor dat het wachtwoord vervormd wordt tot data dat eigenlijk niet te achterhalen valt voor anderen. Dit vervormde (hashed) wachtwoord wordt opgeslagen in het account van de user in de database.

Soorten hashing algoritmes zijn:
- MD5  
- SHA-1  
- SHA-2  

MD5 en SHA-1 zijn kwetsbaar, dus het is verstandig om SHA-2 te gebruiken.

Er zijn een aantal packages die hashing passwords doen, namelijk:
- [bcrypt](https://www.npmjs.com/package/bcrypt)
- [password-hash](https://www.npmjs.com/package/password-hash)
- [bookshelf-bcryptjs](https://www.npmjs.com/package/bookshelf-bcryptjs)
- [argon](https://www.npmjs.com/package/argon2)

Ik kies voor ```bcrypt```, omdat ik daar veel goede recensies over lees en omdat deze npm package het meest gebruikt wordt bij dit doeleinde. Bovendien wordt er ook veel uitgelegd over bcrypt op [YouTube](https://www.youtube.com/?gl=NL&hl=nl) en andere media. Na het zien van tutorials en lezen over bcrypt, merk ik ook dat bcrypt de meest toegankelijke package is.

> So it **looks** like a random string, but it's not an random string. [Vincent Lab](https://www.youtube.com/watch?v=0vazJyRps3U)

### Waarom wil ik dit implementeren en hoe?
De reden dat ik dit wil implementeren is omdat ik het een zeer interessant onderwerp vind en tegelijkertijd ook zeer urgent. Op het moment dat je je aanmeldt bij een website en persoonlijke gegevens aan hun geeft, vertrouw jij de organisatie achter de website erop dat ze er netjes mee omgaan. Het gaat hier om een vertrouwelijk gevoel. Daarom vind ik het ook essentieel om dit onderwerp te implementeren in onze app, omdat het gewoon noodzakelijk is om wachtwoorden te 'beveiligen'.

### Hoe wil ik dit implementeren?
1. Ik ga eerst de package ```bcrypt``` installeren van NPM. Hiermee kun je de hash van elk veld genereren. Dan zal ik deze library toepassen op elke ```input type="password"``` zodat ze allemaal gehashed worden in combinatie met salt.  
```
npm i bcrypt
```
2. bcrypt package requiren.  
```
bcrypt = require('bcrypt');
```
3. bcrypt toepassen bij het aanmaken van een gebruiker. Hier vul je als client een wachtwoord in en de functie maakt van jouw wachtwoord een hashed wachtwoord en slaat die op bij de user in de database.  
```
    const hashedPassword = await bcrypt.hash(req.body.wachtwoord, saltRounds)

    ...

Gebruikers
    .insertOne({
            ...

            wachtwoord: hashedPassword,

            ...
        })
```

4. Op het moment dat je inlogt, moet de app zien dat je ingevulde wachtwoord overeenkomt met de hashed wachtwoord. Dat doet deze regel code:  
```
bcrypt.compare(req.body.wachtwoord, user.wachtwoord)
```  
Deze regel code wordt met een promise of async/await verder uitgewerkt. 

### Resources  
- Hashing Passwords: One-Way Road to Security. (2019, 30 september). Geraadpleegd van https://auth0.com/blog/hashing-passwords-one-way-road-to-security/

- Vincent Lab. (2019). Hashing passwords in Node.js [Videobestand]. Geraadpleegd van https://www.youtube.com/watch?v=0vazJyRps3U. 


## NIET TOEGEPAST - Authenticate users with passport.js - Rodney
### Wat is passport js?
Passport maakt het authenticeren van gebruikers gemakkelijk door 480 verschillende opties (strategy’s) aan te bieden. Zelfs de authenticatiemogelijkheden van Facebook zijn te gebruiken.
Passport houdt zich niet aan vooringestelde routes of database schema’s, dus het is voor de developer volledig naar wens in te stellen. Passport biedt ook opties voor als het authenticeren niet gelukt is, zoals een error-handler bijvoorbeeld. 

### Waarom zou je het gebruiken?
Gebruikers die wijzingen willen aanbrengen eerst te laten verifiëren door passportjs, zodat er geen ongewenste handelingen kunnen worden uitgevoerd.

### Hoe ga ik het implementeren?
Ik wil het toepassen door op een 'post'  van het inlogformulier de  betreffende gebruiker te controleren of ze wel Bestaan en of het juiste wachtwoord ingevuld is. De ‘strategy’ die ik wil gaan toepassen is waarschijnlijk de standaard authenticatie, maar dit kan later nog veranderen als dat nodig is.

### Resources 
- Passport js official. (z.d.). Geraadpleegd op 26 maart 2020, van http://www.passportjs.org/
- Learn how to handle authentication with Node using Passport.js. Geraadpleegd op 26 maart 2020, van https://www.freecodecamp.org/news/learn-how-to-handle-authentication-with-node-using-passport-js-4a56ed18e81e/
- Npm: passport. (2019, 9 december). Geraadpleegd op 26 maart 2020, van https://www.npmjs.com/package/passport
## Handling exceptions with connect-flash - Rodney

### Wat is connect-flash?
Connect flash is een NPM package die ervoor zorgt dat je flashberichten door kunt geven aan de client-side. Flash is een speciaal gedeelte van de session vrijgelaten voor berichten. De berichten worden getoond aan de gebruiker en vervolgens weer verwijderd uit de sessie (geflashed) dus.Sessions zijn dus nodig om deze berichten te tonen. Flashberichten worden gebruikt in combinatie met een redirect of render.

### Waarom zou je het gebruiken?
Om de gebruiker zelf ook van feedback te voorzien. De errors en succes berichten staan momenteel alleen nog in de terminal van de server, dus de gebruiker weet niet wat er fout of goed gegaan is, omdat hij dit niet te zien krijgt. Hiervoor gebruik je flash. Je geeft de berichten door naar de client-side om ze ook aan de gebruiker te tonen.

### Hoe ga ik het implementeren?
Door connect-flash te installeren via de terminal en te requiren in de code. Vervolgens in de EJS-templates een functie te schrijven om de berichten om te zetten naar HTML. Daarna bij een error of succes een flashbericht mee te geven met een redirect. Het bericht wordt verwerkt in het EJS template van de redirect naar html. Het flashbericht wordt bijvoorbeeld een class meegegeven van error of succes, zodat dit met CSS verschillend gemaakt kan worden. Onderstaand is een voorbeeld van de code.

`req.flash('succes', 'Hoi ' + req.session.user.voornaam);`

`res.render('readytostart');`

Er wordt een hier flashbericht meegegeven aan de render met een class: 'succes' + een bericht 'voornaam van ingelogde gebruiker'.

### Resources
Npm: connect-flash. (2013, 13 mei). Geraadpleegd op 14 april 2020, van https://www.npmjs.com/package/connect-flash

Lesson 22. Adding sessions and flash messages · Get Programming with Node.js. (z.d.). Geraadpleegd op 14 april 2020, van https://livebook.manning.com/book/get-programming-with-node-js/chapter-22/14
## NIET TOEGEPAST - Use Helmet to set HTTP headers - Nina

### Wat is helmet?
Helmet is een verzameling van 12 kleine middleware-functies die HTTP-responsheaders instellen. HTTP-headers zorgen ervoor dat de client en de server aanvullende informatie doorgeven, zowel response als request. Door Helmet op de juiste manier om je app/website toe te passen, beschermt het tegen enkele bekende webkwetsbaarheden door HTTP-headers op de goede manier in te stellen.

### Waarom zou je het gebruiken?
Het is handig om te gebruiken om je webapplicaties te beveiligen en te vergrendelen. 
Helmet bevat de volgende modules:

-	contentSecurityPolicy, for setting Content Security Policy
-	dnsPrefetchControl, controls browser DNS prefetching
-	expectCt, for handling Certificate Transparency
-	featurePolicy, to limit your site’s features
-	frameguard, to prevent clickjacking
-	hidePoweredBy, to remove the X-Powered-By header.
-	hsts, fot HTTP Strict Transport Security
-	ieNoOpen, set X-Download-Option for IE8+
-	noSniff, to keep clients from sniffing the MIME type.
-	permittedCrossDomainPolicies, for handling Adobe products’ crossdomain requests.
-	referrerPolicy, to hide the Referer header.
-	xssFilter, adds some small XSS protections.

### Hoe ga je het implementeren?
Je begint met: run npm install helmet –save

Vervolgens schrijf je in de code:

Const express = require (‘express’)

Const helmet = require (‘helmet’)

Const app = express()

App.use(helmet())


Je kunt helmet ook afzonderlijk gebruiken:

app.use(helmet.xssFilter())

app.use(helmet.frameguard())


Het is het beste om helmet vroeg in de stack met middelware te gebruiken, zodat de headers goed zijn ingesteld. 


### Resources:
-	Helmet. (z.d.). Geraadpleegd op 25 maart 2020, van https://helmetjs.github.io/
-	Npm: helmet. (2020, 24 maart). Geraadpleegd op 25 maart 2020, van https://www.npmjs.com/package/helmet
-	Security Best Practices for Express in Production. (z.d.). Geraadpleegd op 25 maart 2020, van https://expressjs.com/en/advanced/best-practice-security.html#use-helmet
-	Smith, S. (2014, 21 september). Protect Your Node App’s Noggin With Helmet - Scott Smith. Geraadpleegd op 25 maart 2020, van http://scottksmith.com/blog/2014/09/21/protect-your-node-apps-noggin-with-helmet/

_Na een call met Danny toch gekozen voor een andere topic: Deployen. We willen natuurlijk uiteindelijk wel dat onze applicatie ook online komt te staan. Helmut dus niet toegepast._

## Deployment - Nina
### Wat is deployment?
Een Web Application Deployment is het online zetten van je applicatie. Er zijn verschillende hosting servers om je Node JS online te zetten. Ik heb de volgende 3 onderzocht: Glitch, Heroku en AWS. 

### Waarom zou je het gebruiken?
Wanneer je je applicatie klaar hebt en deze online wilt zetten om aan de wereld te laten zien. Tijdens het maken van de applicatie gebruik je Localhost en vervolgens de port. Door te deployen krijg je een URL, die door iedereen is te bezichtigen.

**1.Glitch**

Voordelen: 
-	Het is gelinkt aan Github 
-	gratis
-	Je kan je applicatie makkelijk deployen door “Clone from Git Hub”
-	Glitch bevat een eigen code editor 
-	Glitch hoef je niet eerst te installeren 
-	Vriendelijke interface
-	Als je iets aanpast lokaal, of op github alles is in sync
![Glitch Tekening](https://github.com/ralfz123/dating-app-feature/blob/Like/Dislike/Doc/GLITCH.jpg)
**2.Heroku**

Voordelen:
-	Heeft een eigen CLI
-	Gratis 
-	Geen .env file nodig (Heroku config)
-	Heel veel online tutorials
-	Bevat veel gratis plugins
-	Bevat naast Node. Js nog heel veel andere talen  
Nadelen:  
-	Github en Heroku praten niet met elkaar
![Heroku Tekening](https://github.com/ralfz123/dating-app-feature/blob/Like/Dislike/Doc/Heroku.jpg)
**3.AWS**

Voordelen AWS:
-	Makkelijk te gebruiken (ook met Git Hub)
-	Lage kosten
-	Eigen AWS CLI
- Eerste 12 maanden gratis

### Hoe ga je het implementeren?

We hebben er voor gekozen om verder te gaan met Heroku, omdat hiervan heel informatie online is te vinden en YouTube video tutorials. 

Stappenplan om te implementeren:

1. Maak een account aan op: [https://signup.heroku.com](https://signup.heroku.com)
2. Klik als ‘language’: Node js aan.
3. Klik op de button Create a new app. En vul een app-name in.
4. Vervolgens installeer je heroku locaal zodat je met de eigen CLI kan werken.
5. In je terminal van je code editor schrijf je:  $ heroku login
6. Omdat we al een repository hebben typ je: $ heroku git:remote -a datingapplicatie
7. $ git push heroku master8. $ heroku git:remote -a datingapplicatie
9. Vervolgens krijg je in de terminal de url terug.

_optioneel_
10. Het kan zijn dat je .env bestand niet mee is gestuurd naar Heroku. 
11. Typ in je terminal: $ heroku config
En vervolgens kan je bijvoorbeeld je API_KEY toevoegen met heroku config:  set API_KEY=en hier je key.


### Resources:
- Singh, N. (2020, 20 januari). 11 Best Hosting Platform for Node.js Application. Geraadpleegd op 13 april 2020, van Https://geekflare.com/nodejs-hosting-platform/
- Team, D. (2018, 15 september). AWS Advantages & Disadvantages | Advantages of Cloud Computing. Geraadpleegd op 13 april 2020, van https://data-flair.training/blogs/aws-advantages/
- Jonny Kalambay. (2018, 21 juli). Deploy your first App with Heroku and Node.js. Geraadpleegd op 13 april 2020, van https://www.youtube.com/watch?v=MxfxiR8TVNU
The Coding Train. (2019, 28 juni). 3.5 Web Application Deployment (Glitch and Heroku) - Working with Data and APIs in JavaScript. Geraadpleegd op 13 april 2020, van https://www.youtube.com/watch?v=Rz886HkV1j4&list=PLRqwX-V7Uu6YxDKpFzf_2D84p0cyk4T7X&index=20



