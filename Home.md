# Home
Hier sammeln wir alle wichtigen Links und Infos bezüglich des Frontend-Projekts.

## Links
**React-Sweet-Progress**

Sehr coole Library für Progressbars -> evtl. interessant für die Statistiken

[https://www.npmjs.com/package/react-sweet-progress](https://www.npmjs.com/package/react-sweet-progress)

**React-Vis**

Die Library von Uber, zur grafischen Darstellung von Statistiken (als Graphen, Maps, Säulendiagramme uvm.)

[http://uber.github.io/react-vis/examples/showcases/plots](http://uber.github.io/react-vis/examples/showcases/plots)

Tutorial für React-Vis

[https://medium.com/dailyjs/data-visualization-with-react-vis-bd2587fe1660](https://medium.com/dailyjs/data-visualization-with-react-vis-bd2587fe1660)

**Google Charts**

Noch eine Lib für Statistiken, diesmal von Google.

[https://developers.google.com/chart/interactive/docs/gallery/piechart](https://developers.google.com/chart/interactive/docs/gallery/piechart)

## Lessons learned
Da `npm start` beide Projekte (Front/Backend) auf dem gleichen Port (3000) starten möchte, muss man den Port, auf welchem gelauscht wird umstellen. UPDATE: Zum Umstellen des Ports muss eine lokale environment Datei angelegt werden. Dazu einfach eine neue Datei anlegen mit dem Namen '.env' - in dieser muss sich lediglich eine Zeile befinden mit `PORT=3001`

Damit sollte das Frontend-Projekt auf Port 3001 gestartet werden.

