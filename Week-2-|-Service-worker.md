Tijdens de tweede week ben ik bezig gegaan met het implementeren van een service worker in mijn progressive web application. Een service worker is een stukje software dat op de achtergrond draait in je webbrowser en speciale functies kan uitvoeren. Het idee is dat deze service worker je website sneller en betrouwbaarder kan maken, zelfs als je offline bent.

Stel je bijvoorbeeld voor dat je een online winkel hebt. Als je een service worker gebruikt, kan deze bepaalde delen van je website opslaan op de computer van de gebruiker(Caching), zodat de website sneller laadt de volgende keer dat de gebruiker je website bezoekt. Ook kan de service worker bijvoorbeeld zorgen dat de gebruiker een melding krijgt als er nieuwe producten beschikbaar zijn, zelfs als de gebruiker niet actief op de website is.

Een ander voorbeeld van wat een service worker kan doen, is het bijhouden van veranderingen in de internetverbinding. Als de gebruiker bijvoorbeeld offline gaat, kan de service worker bepalen wat er moet gebeuren met de informatie die de gebruiker heeft ingevuld in een formulier op de website. Als de gebruiker weer online gaat, kan de service worker deze informatie automatisch versturen.

Wanneer een service worker bepaalde delen van je website opslaat, worden deze opgeslagen in een zogenaamde "cache". Een cache is eigenlijk gewoon een tijdelijke opslagplaats voor gegevens die je website nodig heeft om goed te kunnen werken.

Wanneer een gebruiker je website bezoekt, kan de service worker de nodige delen van je website downloaden en opslaan in deze cache. De volgende keer dat de gebruiker je website bezoekt, kan de service worker deze opgeslagen delen uit de cache gebruiken in plaats van ze opnieuw te downloaden. Dit kan de laadtijd van je website aanzienlijk verkorten, omdat de browser niet opnieuw alle informatie hoeft op te halen van de server.

### Resources
* https://developer.chrome.com/docs/workbox/service-worker-overview/
* https://web.dev/learn/pwa/service-workers/
* https://developer.mozilla.org/en-US/docs/Web/API/Service_Worker_API
