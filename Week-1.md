# Week 1 | Server-side maken van WAFS / Web-pack mix 
Deze week ben ik begonnen met het serverside maken van mijn WAFS-applicatie: 'Kunstzoeker'. Ik ben begonnen met het runnen van het volgende in de command line:
```
npm init
```
Vervolgens ben ik al mijn client-side code gaan refactoren naar server-side code. Voor de templating heb ik gekozen voor Handlebars omdat ik de syntax hiervan overzichtelijker vind dan die van EJS. Ik moest beginnen met het correct krijgen van fetch zodat deze data konden returnen en ik deze kon gebruiken. Hiervoor moest ik node-fetch importeren zodat er een server side fetch kon worden uitgevoerd. Hieronder geef ik weer hoe deze fetch eruit is komt te zien:
```
import fetch from 'node-fetch';

export function fetchRijksApiList(query = 'vermeer') {

const urlApi = 'https://www.rijksmuseum.nl/api/nl/collection'
const apiKey = 'BQfKnS2c'
const ifImage = "imgonly=true";
const sortedBy = "relevance";
const resultAmount = "ps=20";

// String Interpolatie doormiddel van backticks
// Expressions zijn wrapped in ${}
const url = `${urlApi}/?key=${apiKey}&q=${query}&${resultAmount}&${ifImage}&s=${sortedBy}`;

// return Om Error state te testen.

return fetch(url)
    .then(response => {
        return response.json();
    })
    .then(data => {

        //data.artObjects.length <= 1
        // Images filteren die een image hebben en map roept het createListItem aan 
        return data.artObjects.filter(aObject => aObject.hasImage).map(aObject => {
            const imageUrl = aObject.webImage.url;
            const resizedImageUrl = `${imageUrl}?width=200&height=200&fit=crop`; // resize the image to 200x200 and crop it
            aObject.webImage.url = resizedImageUrl; // update the image URL in the artObject
            return aObject;
        });
    })
    .catch(error => {
        console.error('Probleem gedetecteerd:', error);
    });
}
```
Vervolgens in onze index.js renderen we de lijst met onze nieuwe server-side functie:
```
app.get('/search', (req, res) => {
    
    // Geven object ID mee en die returned data. Dan renderen we de view
    fetchRijksApiList(req.query.search)
    .then((data) => {
        res.render('results', { kunstObjectenLijst: data});
    })
    
})
```
Vervolgens gaan we loopen door de function zodat we alle list items kunnen weergeven:
```
{{#each kunstObjectenLijst}}

    <li class="kunstobject">
      <h3>{{this.title}}</h3>
      <a href="/kunstobject/{{ this.objectNumber}}">
        <div href="/kunstobject/{{ this.objectNumber}}" class="kunstobject__image">
          <img src="{{ this.webImage.url }}" alt="">
        </div>
      </a>
    </li>

  {{/each}}
```
Nu renderen we onze lijst zoals we dat deden bij WAFS, maar nu doen we het server-side. Vervolgens ben ik aan de slag gegaan om de detail pagina werkend te maken. Hiervoor heb ik een detail.handlebars view aangemaakt. En heb ik een nieuwe functie geschreven die fetched zodat we het ObjectID kunnen meegeven en dus een specifiek een detail scherm kunnen gaan renderen. 
```
import fetch from 'node-fetch';

export function fetchRijksApiObject(ObjectID) {

const urlApi = 'https://www.rijksmuseum.nl/api/nl/collection'
const apiKey = 'BQfKnS2c'

// String Interpolatie doormiddel van backticks
// Expressions zijn wrapped in ${}
const url = `${urlApi}/${ObjectID}?key=${apiKey}`;

// return Om Error state te testen.

return fetch(url)
    .then(response => {
        return response.json();
    })
    .then(data => {
        console.log(data)
        //data.artObjects.length <= 1
        // Images filteren die een image hebben en map roept het createListItem aan 
        return data;
        
    })
    .catch(error => {
        console.error('Probleem gedetecteerd:', error);
    });
}
```
Nu routen we in onze index.js en geven het ObjectID mee, en vervolgens roepen we de functie aan:
```
app.get('/kunstobject/:objectId', (req, res) => {

    // Geven object ID mee en die returned data. Dan renderen we de view
    fetchRijksApiObject(req.params.objectId)
    .then((data) => {
        res.render('detail', { kunstObject: data});
    })
    
})
```
Nu in onze detail.handlebars roepen we het 
volgende aan om de data te krijgen:
```
<a href="/">&lt; Terug</a>

<h1>DETAIL</h1>


Title: {{ kunstObject.artObject.title }}
<img src="{{ kunstObject.artObject.webImage.url }}" alt= "{{ kunstObject.artObject.title }}">
<p>{{ kunstObject.artObject.description }}</p> 

<ul>
{{#each kunstObject.artObject.objectTypes}}
    <li>{{ this }}</li>
{{/each}}
</ul>
```
Om onze search query correct te krijgen roepen we de FetchApiList() function weer aan en maken we een nieuwe view genaamd results.handlebars. Hier doen we eigenlijk precies hetzelfde als dat we deden op de homepage, alleen is de query anders. Vervolgens in onze index.js routen we het en roepen we de functie aan en requesten we de query en dan de search de naam van de input. Dit geven we mee als argument in de function om onze nieuwe pagina te renderen.
```
app.get('/search', (req, res) => {
    
    // Geven object ID mee en die returned data. Dan renderen we de view
    fetchRijksApiList(req.query.search)
    .then((data) => {
        res.render('results', { kunstObjectenLijst: data});
    })
    
})
```
Vervolgens ben ik bezig gegaan met de scripts die deze week aangekondigd waren. Hier is het de bedoeling dat we onze front-end minifyen naar een folder zodat deze bestanden kleiner worden en het netwerk ze dus sneller kan serveren. Ik heb gekozen om webpack-laravel mixer te gebruiken. De css en Js van de src map worden naar een dist map gekopieerd en compiled. Alles wat in static staat wordt niet minified. 

```
const fs = require("fs-extra");
const mix = require("laravel-mix");
const WatchExternalFilesPlugin = require("webpack-watch-external-files-plugin");

mix.setPublicPath("./dist");
mix.options({ manifest: false });

//Clean up the dist folder
let removeFolders = ["/dist/"];

removeFolders.forEach((folder) => {
  fs.rmSync(process.cwd() + folder, { recursive: true, force: true });
});

//---

//Add more entries as needed
mix.css("./src/css/styles.css", "dist/css");
mix.js("./src/js/script.js", "dist/js");

//--

//Trigger compile on every file change so they get copied from ./src to ./dist
mix.webpackConfig({
  plugins: [new WatchExternalFilesPlugin({ files: ["./src/**/*"] })],
});

mix.after((stats) => {
  //Bug in laravel-mix-copy-watched made me change to this solution
  fs.copy("./src/static",  "./dist", () => {});
});
```