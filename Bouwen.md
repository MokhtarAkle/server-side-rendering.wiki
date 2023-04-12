## Opzet bestanden structuur

Om mijn statische project over te zetten naar een node omgeving leek het mij belangrijk om te leren hoe je die omgeving van 0 opzet. We hadden uiteraard de optie om 1 van de vorige voorbeelden over te kopieren maar terwijl ik de express documentatie aan het lezen was kwam ik tegen de express generator. Deze functionaliteit maakt een bestanden structuur naar je wensen met gebruik van een view engine zoals gewenst. Om de generator te kunnen gebruiken had ik een leeg project nodig waarna ik gebruik heb gemaakt van `npm install` om de standaard node modules te installeren en een package.json te maken. Vervolgens heb ik `$ npm install -g express-generator` gebruikt om de express generator te downloaden en installeren en ten slotte heb ik gebruik gemaakt van `express --view=ejs myapp` om de generator de bestanden structuur aan te laten maken met gebruik van EJS als view engine.

De volgende structuur wordt aangemaakt:

.  
├── app.js  
├── bin  
│   └── www  
├── package.json  
├── public  
│   ├── images  
│   ├── javascripts  
│   └── stylesheets  
│       └── style.css  
├── routes  
│   ├── index.js  
│   └── users.js  
└── views  
    ├── error.ejs  
    ├── index.ejs  
    └── layout.ejs  
  
7 directories, 9 files  

Deze structuur is grotendeels correct maar heeft wat extra bestanden en functionaliteiten waar ik niet veel aan heb. Deze bestanden en code heb ik vervolgens verwijderd waarna ik begon met het kopierën van de bestanden naar de correcte locaties. Uiteraard was het niet zo simpel als gewoon over kopiëren maar gelukkig had de generator voor het grootste deel het probleem al opgelost door een statische map aan te geven met:

`app.use(express.static(path.join(__dirname, 'public')));`

Dit zorgt ervoor dat statische code en bestanden gebruikt kunnen worden zolang die zich in de 'public' map bevinden. De verschillende foto's en mijn statische javascript en css bestanden heb ik hier geplaatst. Het probleem was uiteraard dat de source routes niet meer overeen kwamen en de voorgestelde routes in VScode gaven geen resultaten terug. Na wat verschillende variaties van ./ ../ gebruikt te hebben, probeerde ik de bestanden in de browser zelf te openen. Hier realiseerde ik me dat het enige path dat werkte, een directe route was dus bijvoorbeeld: `/images/example.jpg`. Mijn misverstand was denken dat ik hier /public voor moest zetten maar de site wordt gerendered met de public map als een source dus dat is verder niet nodig. Na alle routes aan te passen had ik mijn site online in dezelfde staat als de statische versie.

## Server-side aanpassingen

Het is eerste waar ik aan ging werken was het linken van mijn API aan mijn project. Dit wordt gedaan doormiddel van de GET methode en een fetchJson functie die is aangeboden. Hier wordt zoals in de vorige sprint een url meegegeven waar de data wordt opgehaald die vervolgens wordt meegegeven aan een pagina voor de render. De code hiervoor zag er zo uit:

```
router.get('/', function(req, res, next) {
  let smartUrl = url 
  console.log(smartUrl)

  fetchJson(url).then((data) => {
    res.render('index', data)
  })
});
```
Hiermee kan ik doormiddel van EJS de data gebruiken in de HTML door smartzones.value te gebruiken om data op te halen. Met deze opzet kon ik beginnen met mijn code meer efficiënt maken door gebruik te maken van loops en de API data om herhalende code te verkorten.

Voorbeelden hiervan:

```
Van: 

                        <p>Filter Op: </p>
                        <span class="dynamicCard"></span>
                        <span class="dynamicCard"></span>
                        <span class="dynamicCard"></span>
                        <span class="dynamicCard"></span>
                        <span class="dynamicCard"></span>
                        <span class="dynamicCard"></span>
                        <span class="dynamicCard"></span>
                        <span class="dynamicCard"></span>
                        <span class="dynamicCard"></span>
                        <span class="dynamicCard"></span>
                        <span class="dynamicCard"></span>
                        <span class="dynamicCard"></span>
                        <span class="dynamicCard"></span>
                        <span class="dynamicCard"></span>
                        <span class="dynamicCard"></span>

naar: 

                        <p>Filter Op: </p>
                        <% for(let i = 0; i < 14; i++){ %>
                        <span class="dynamicCard"></span>
                            <% } %>
```

```
Van:

<li class="zoneInfo"><p>Smartzone: <span class="nameJSON"></span></p>
                        <p>Locatie: <span class="locJSON"></span></p>
                        <p>Functie: <span class="funJSON"></span></p>
                        <p>Grootte: <span class="sizeJSON"></span></p>
                        <p>Gebruik: <span class="useJSON"></span></p>
                        <button class="selectButton">Selecteer</button>
                        </li>
                    <li class="zoneInfo"><p>Smartzone: <span class="nameJSON"></span></p>
                        <p>Locatie: <span class="locJSON"></span></p>
                        <p>Functie: <span class="funJSON"></span></p>
                        <p>Grootte: <span class="sizeJSON"></span></p>
                        <p>Gebruik: <span class="useJSON"></span></p>
                        <button class="selectButton">Selecteer</button>
                    </li>
                    <li class="zoneInfo"><p>Smartzone: <span class="nameJSON"></span></p>
                        <p>Locatie: <span class="locJSON"></span></p>
                        <p>Functie: <span class="funJSON"></span></p>
                        <p>Grootte: <span class="sizeJSON"></span></p>
                        <p>Gebruik: <span class="useJSON"></span></p>
                        <button class="selectButton">Selecteer</button></li>
                    <li class="zoneInfo"><p>Smartzone: <span class="nameJSON"></span></p>
                        <p>Locatie: <span class="locJSON"></span></p>
                        <p>Functie: <span class="funJSON"></span></p>
                        <p>Grootte: <span class="sizeJSON"></span></p>
                        <p>Gebruik: <span class="useJSON"></span></p>
                        <button class="selectButton">Selecteer</button></li>
                    <li class="zoneInfo"><p>Smartzone: <span class="nameJSON"></span></p>
                        <p>Locatie: <span class="locJSON"></span></p>
                        <p>Functie: <span class="funJSON"></span></p>
                        <p>Grootte: <span class="sizeJSON"></span></p>
                        <p>Gebruik: <span class="useJSON"></span></p>
                        <button class="selectButton">Selecteer</button></li>
                    <li class="zoneInfo"><p>Smartzone: <span class="nameJSON"></span></p>
                        <p>Locatie: <span class="locJSON"></span></p>
                        <p>Functie: <span class="funJSON"></span></p>
                        <p>Grootte: <span class="sizeJSON"></span></p>
                        <p>Gebruik: <span class="useJSON"></span></p>
                        <button class="selectButton">Selecteer</button></li>
                    <li class="zoneInfo"><p>Smartzone: <span class="nameJSON"></span></p>
                        <p>Locatie: <span class="locJSON"></span></p>
                        <p>Functie: <span class="funJSON"></span></p>
                        <p>Grootte: <span class="sizeJSON"></span></p>
                        <p>Gebruik: <span class="useJSON"></span></p>
                        <button class="selectButton">Selecteer</button></li>
                    <li class="zoneInfo"><p>Smartzone: <span class="nameJSON"></span></p>
                        <p>Locatie: <span class="locJSON"></span></p>
                        <p>Functie: <span class="funJSON"></span></p>
                        <p>Grootte: <span class="sizeJSON"></span></p>
                        <p>Gebruik: <span class="useJSON"></span></p>
                        <button class="selectButton">Selecteer</button></li>
                </ul>

Naar: 

                    <% for(let i = 0; i < smartzones.length; i++){ %>
                      <li class="zoneInfo">
                        <p>Smartzone: <span> <%= smartzones[i].name %> </span></p>
                              <%- console.log(smartzones[i].reservations[i]) %>
                              
                          
                        <p>Locatie: <span> <%= smartzones[i].town %> </span></p>
                        <p>Adres: <span> <%= smartzones[i].address %> </span></p>
                        <p>Functie: <span><%= smartzones[i].utilization %></span></p>
                        <!-- <p>Grootte: <span> <%= smartzones[i].size %> </span></p> -->
                        <p>Gebruik: <span class="useJSON"></span></p>
                        <div class="buttonHolder">
                            <button class="selectButton">Selecteer</button>
                            <button class="reserveButton">Reserveer</button>
                        </div>
                        </li>
                      <% } %>
```

Ook heb ik hierdoor veel code kunnen verwijderen uit mijn statische javascript die hielpen om data uit mijn statische JSON bestand te weergeven. Een voorbeeld hiervan is te vinden in de Ontwerpen sectie van deze wiki.