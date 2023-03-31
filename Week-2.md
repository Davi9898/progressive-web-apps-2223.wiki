# Week 2 | Service worker
Tijdens de tweede week ben ik bezig gegaan met het implementeren van een service worker in mijn progressive web application. Een service worker is een stukje software dat op de achtergrond draait in je webbrowser en speciale functies kan uitvoeren. Het idee is dat deze service worker je website sneller en betrouwbaarder kan maken, zelfs als je offline bent.

Stel je bijvoorbeeld voor dat je een online winkel hebt. Als je een service worker gebruikt, kan deze bepaalde delen van je website opslaan op de computer van de gebruiker(Caching), zodat de website sneller laadt de volgende keer dat de gebruiker je website bezoekt. Ook kan de service worker bijvoorbeeld zorgen dat de gebruiker een melding krijgt als er nieuwe producten beschikbaar zijn, zelfs als de gebruiker niet actief op de website is.

Een ander voorbeeld van wat een service worker kan doen, is het bijhouden van veranderingen in de internetverbinding. Als de gebruiker bijvoorbeeld offline gaat, kan de service worker bepalen wat er moet gebeuren met de informatie die de gebruiker heeft ingevuld in een formulier op de website. Als de gebruiker weer online gaat, kan de service worker deze informatie automatisch versturen.

Wanneer een service worker bepaalde delen van je website opslaat, worden deze opgeslagen in een zogenaamde "cache". Een cache is eigenlijk gewoon een tijdelijke opslagplaats voor gegevens die je website nodig heeft om goed te kunnen werken.

Wanneer een gebruiker je website bezoekt, kan de service worker de nodige delen van je website downloaden en opslaan in deze cache. De volgende keer dat de gebruiker je website bezoekt, kan de service worker deze opgeslagen delen uit de cache gebruiken in plaats van ze opnieuw te downloaden. Dit kan de laadtijd van je website aanzienlijk verkorten, omdat de browser niet opnieuw alle informatie hoeft op te halen van de server.

### Hoe werkt mijn Service worker.

```
const CORE_CACHE_NAME = 'cache-v1';
const RUNTIME_CACHE_NAME = 'runtime-cache';
const CORE_ASSETS = [
  '/offline',
  '/css/styles.css',
  '/js/script.js',
]
```
Het eerste deel van de code definieert de namen van de caches die worden gebruikt om de assets van de website op te slaan. CORE_CACHE_NAME bevat de assets die nodig zijn om de basisfunctionaliteit van de website te garanderen, terwijl RUNTIME_CACHE_NAME wordt gebruikt voor assets die dynamisch worden gegenereerd.

De CORE_ASSETS-array bevat de URL's van de assets die in het CORE_CACHE_NAME-cache moeten worden opgeslagen.

```
self.addEventListener("install", (event) => {
  event.waitUntil(
    caches.open(CORE_CACHE_NAME)
      .then(cache => cache.addAll(CORE_ASSETS))
      .then(() => self.skipWaiting())
  );
}); 
```
De install-eventlistener opent het CORE_CACHE_NAME-cache en voegt de CORE_ASSETS-array toe aan de cache. Vervolgens roept het skipWaiting() aan, waardoor de service worker onmiddellijk geactiveerd kan worden.

```
self.addEventListener('activate', (event) => {
  event.waitUntil(
    caches.keys()
      .then(cacheNames => {
        return Promise.all(
          cacheNames.map(cacheName => {
            if (cacheName !== CORE_CACHE_NAME && cacheName !== RUNTIME_CACHE_NAME) {
              return caches.delete(cacheName);
            }
          })
        )
      })
  )
})
```
De activate-eventlistener wordt geactiveerd wanneer er een nieuwe versie van de service worker beschikbaar is. In dit geval worden alle caches behalve CORE_CACHE_NAME en RUNTIME_CACHE_NAME verwijderd.

```
self.addEventListener('fetch', (event) => {
  const path = new URL(event.request.url).pathname

  if (event.request.headers.get('accept').includes('text/html')) {
    event.respondWith(
      caches.open(RUNTIME_CACHE_NAME)
        .then(cache => cache.match(event.request))
        .then(response => response || fetchAndCache(event.request))
        .catch(() => caches.open(CORE_CACHE_NAME)
          .then(cache => cache.match('/offline')))
    )
  } else if (CORE_ASSETS.includes(path)) {
    event.respondWith(
      caches.open(CORE_CACHE_NAME)
        .then(cache => cache.match(path))
    )
  }
})
```
De fetch-eventlistener wordt geactiveerd wanneer een asset van de website wordt opgevraagd. Als de accept-header van de aanvraag text/html bevat, wordt er eerst gezocht naar de asset in het RUNTIME_CACHE_NAME-cache. Als de asset daar niet wordt gevonden, wordt deze opgehaald via het netwerk en in de cache opgeslagen. Als het ophalen van de asset via het netwerk mislukt, wordt de offline-pagina uit het CORE_CACHE_NAME-cache getoond.

Als de opgevraagde asset zich in de CORE_ASSETS-array bevindt, wordt deze gezocht in het CORE_CACHE_NAME-cache en, indien aanwezig, geretourneerd.
```
function fetchAndCache(request) {
  return fetch(request)
    .then(response => {
      const clone = response.clone()
      caches.open(RUNTIME_CACHE_NAME)
        .then(cache => cache.put(request, clone))

      return response
    })
}
```
De fetchAndCache-functie haalt de asset op via het netwerk en slaat deze op in het RUNTIME_CACHE_NAME-cache. Vervolgens wordt de asset geretourneerd aan de fetch-eventlistener.

### Resources
* https://developer.chrome.com/docs/workbox/service-worker-overview/
* https://web.dev/learn/pwa/service-workers/
* https://developer.mozilla.org/en-US/docs/Web/API/Service_Worker_API