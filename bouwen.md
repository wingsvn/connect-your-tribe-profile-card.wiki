# profile card in node (1)
Ik heb mijn oude visitekaartje overgezet naar Node door:
* mijn css bestanden en images te kopiëren naar de ```/public```map in mijn nieuwe repository "connect-your-tribe-profile-card". 
* in html link ik naar deze bestanden door te verwijzen naar ```/style/style.css``` en ```images/name123.png```
* ik heb vervolgens mijn html code van mijn oude visitekaartje uit elkaar gehaald en in 3 delen/bestanden opgesplitst. Deze heb ik in dit nieuwe project verdeeld over ```/views/partials/head.ejs```, ```/views/index.ejs``` en ```/views/partials/foot.ejs```. Door het gebruik van ```/views/partials/head.ejs``` en ```/views/partials/foot.ejs```hoef ik mijn code niet te herhalen.
* in ```/views/index.ejs``` laat ik de regels  ```<%- include('./partials/head') %>``` en ```<%- include('./partials/foot') %>``` staan. Dit geeft namelijk aan dat de inhoud van deze bestanden meegenomen moeten worden.

#  profile card with REST API and JSON
Voordat ik ben begonnen met het bouwen van mijn nieuwe visitekaartje heb ik even gecontroleerd of mijn gegevens goed uit de WHOIS API database opgehaald kan worden. Dit heb ik gedaan door in :
* in ```server.js``` te linken naar mijn id en vervolgens 
* in ```views/index.ejs``` ```<h1> <%= data.name %> <h1>``` in te toetsen voor het ophalen van mijn naam en ```<h1> <%= data.surname %> <h1>```  voor het ophalen van mijn achternaam.
* met ```npm start``` en ```^c``` test ik of dit goed wordt doorgevoerd in de browser.

## html
Ik heb mijn html opgezet door gebruik te maken van de .ejs bestanden: ```/views/partials/head.ejs```, ```/views/index.ejs``` en ```/views/partials/foot.ejs``` om een idee te krijgen hoe ik hiermee te werk kan gaan. Mijn visitekaartje bestaat uit een div.container met daarin een div.card, deze is opgedeeld in een div.card-front en in een div.card-back, omdat ik een flip-animatie wilde toevoegen. De voorkant van het visitekaartje heb ik vervolgens min of meer opgedeeld zoals in mijn breakdownschets. Ik heb ook gelijk een aantal gegevens gekoppeld vanuit de database.

```
<h1> <%= name %> <%= surname %> </h1>
<h2> <%= github_handle %> </h2>
```

## css 
Ik heb als eerst mijn font geïmporteerd met @font-face.

Vervolgens heb ik de container een fixen ```width``` en ```height``` gegeven. Om  de container op te vullen heb ik div.card een ```width``` en ```height``` van 100% gegeven.

Daarna heb ik de rest van de statische design/layout gecodeerd.

```
.card {
  width: 100%;
  height: 100%;
  position: relative; /* to stack the front and back on top of each other */
  transition: transform 2s; /* tijd van de transformatie */
  transform-style: preserve-3d; /* om de 3D te behouden tijdens het transformeren*/
} 
```

### css flip-card animation by button click
Nadat de layout zo goed als af was ben ik gaan kijken hoe ik de flip-animatie kon toepassen op mijn visitekaartje. Hiervoor heb ik een aantal tutorials gekeken. Een aantal belangrijke stappen:
* ik heb de parent ```div.card``` een ```position: relative``` gegeven en de children ```div.card-front``` en ```div.card-back``` een position: absolute```. Hiermee zorg ik ervoor dat de kaarten uit de flow gaan dat de 2 kaarten op elkaar worden gestapeld.
* met ```backface-visibility: hidden``` zorg ik ervoor dat de achterkant van de 2 kaarten verborgen wordt.

```
.card-front, .card-back {
  width: 100%;
  height: 100%;
  background-color: var(--body-color);
  border-radius: 1rem;
  position: absolute; /* kaarten op elkaar door ze uit de flow te halen */
  backface-visibility: hidden; /* de zichtbaarheid van de achterkant van de kaarten verbergen */
} 
```

in eerste instantie had een card-flip animatie op hover gebouwd (vanuit de tutorial) door

```
.container:hover .card {
  transform: rotateY(180deg); /* horizontale draai van element bij het hoveren op de container */
} 
```

het lukte in eerste instantie niet om de card-flip animatie op button click te krijgen, omdat button een child is van ```div.card```. Met de ```:has()``` selector heb ik dit wel kunnen toepassen. Met de ```:has()``` selector kan ik namelijk een vanuit de child de parent aansturen.

```
.card:has(.flip-button:focus) {
  transform: rotateY(180deg);
}
```


