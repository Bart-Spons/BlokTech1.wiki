## Wat is een API?
Een API (Application Programming Interface) is een hulpmiddel waarmee softwaretoepassingen met elkaar kunnen communiceren en gegevens kunnen uitwisselen. Het fungeert als een interface tussen verschillende softwareprogramma's, waardoor ze met elkaar kunnen samenwerken en gegevens kunnen uitwisselen op een gestructureerde en gecontroleerde manier.

## Een simpel voorbeeld
Een website maken die de locatie van een bedrijf op een kaart laat zien. In plaats van zelf een kaart te maken, kan de website gebruikmaken van de API van Google Maps om de kaartfunctionaliteit te integreren in de website. Dit bespaard moeite en de gegevens blijven up-to-date.

Met behulp van de API kan de website gemakkelijk communiceren met de servers van Google Maps en gegevens uitwisselen, zodat de kaart correct wordt weergegeven op de website. 

## 👨‍💻 Mijn API
Mijn idee was om een API toe te voegen die motiveren quotes laat zien. Een motiverende quote kan handig zijn in een voetbalapp doordat het spelers kan inspireren en motiveren om hun prestaties te verbeteren. Voetbal is een sport waarbij motivatie en mentale kracht net zo belangrijk zijn als fysieke vaardigheden, dus het is essentieel om spelers te helpen gemotiveerd te blijven en zich te concentreren op hun doelen.

Een motiverende quote kan spelers herinneren aan hun doelen, hen aanmoedigen om harder te werken en hun focus scherp houden. Bijvoorbeeld, een citaat van een succesvolle voetballer of coach kan spelers inspireren om hun vaardigheden te verbeteren en hun prestaties op het veld te maximaliseren. Een citaat over doorzettingsvermogen en volharding kan spelers helpen om te blijven werken aan hun doelen, zelfs als het even tegenzit.

## 💻 Hoe moet je mijn API gebruiken?
Stappenplan
1. Ga naar [api-ninjas.com](https://api-ninjas.com)
1. maak een account en ontvang jouw persoonlijke api key
1. Ga naar [api-ninjas.com/api/quotes](https://api-ninjas.com/api/quotes) en kies je een onderwerp voor de quotes
1. Onderaan de pagina zie je de code
<img width="926" alt="image" src="https://user-images.githubusercontent.com/62010539/223698127-a766d560-3f54-4af9-83f8-f24cbd40b3db.png">

**!! Als ik dit laat starten krijg ik het in de terminal te zien, er moet dus nog iets gebeuren om dit in de applicatie te laten zien !!**

5. Hieronder is mijn code te zien
<img width="1036" alt="image" src="https://user-images.githubusercontent.com/62010539/223700782-1f855389-0df2-4aa9-a06b-f8f59011ab6d.png">

6. Ik wil op de 'liked' pagina de quote laten zien, in het node.js bestand zet je de volgende code: `{ quotes }`
<img width="886" alt="image" src="https://user-images.githubusercontent.com/62010539/223701380-38fb872b-e5c6-4aa4-9348-30eeeb64f502.png">

7. Voeg in het ejs bestand de volgende code toe:  `<%= quotes %>`
<img width="435" alt="image" src="https://user-images.githubusercontent.com/62010539/223701900-8f9f1299-e040-4096-adfa-e7bdbcb7d4d8.png">

8. Hieronder staat de uitkomst.
<img width="368" alt="image" src="https://user-images.githubusercontent.com/62010539/223701837-28c788d2-0b52-41bd-a7c9-860c3ce8fae5.png">





