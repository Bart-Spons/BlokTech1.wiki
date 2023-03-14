# 📊 Wat is een database?

Een database is een zorgvuldig geordende verzameling van doorgaans omvangrijke gegevens die opgeslagen zijn op een computer en van daaruit toegankelijk zijn. Het gebruik van een database kan bijvoorbeeld van pas komen bij het archiveren of wijzigen/verwijderen van gegevens via een app. Zo bevatten grote databases zoals die van Twitter bijvoorbeeld alle accounts en de daarbij behorende gegevens en tweets. Uiteraard zijn deze beveiligd om te voorkomen dat gegevens uitlekken. Dit is heel belangrijk aangezien het onwenselijk is dat iedereen zomaar bij deze gegevens van andere mensen kan komen.

## 💁‍♂️ Mijn database
Ik maak voor mijn database gebruik van [MongoDB](https://www.mongodb.com/). Deze database kregen we aangeraden van school. Ik heb door deze reden geen andere databases uitgetest omdat ik hier ook nog niet bekend mee was. We konden kiezen of we gebruik gingen maken van MongoDB of Mongoos, ik heb voor MongoDB gekozen. Mijn database bestaat uit een collection namelijk de voetballers met hun bijbehorende informatie. Iedere voetballer krijgt:
* Een unieke ID van MongoDB 
* Positie (op voetbalveld)
* Woonplaats  

<img width="643" alt="image" src="https://user-images.githubusercontent.com/62010539/224481219-0eeeb567-4a12-47b2-a865-15fd64d0858f.png">

## Via EJS
Je kunt natuurlijk via MongoDB gegevens invoeren maar ik heb mijn database met node.js verbonden aan mij project en het is ook mogelijk om via de add.ejs pagina een gebruiker te te voegen. Ik dit voorbeeld voeg ik Johan toe, een aanvaller uit Amsterdam. Vervolgens ga ik naar de zoek pagina en ga ik filteren op aanvallers. Dan is Johan te zien in de lijst

![johan](https://user-images.githubusercontent.com/62010539/224481616-aa84f2b7-85e0-4ab7-8c97-178861928e5a.png)



