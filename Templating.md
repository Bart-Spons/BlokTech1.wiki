## Templating
Door middel van een template engine kan een developer content op een webpagina dynamische laten zien. Een templating engine wordt gebruikt om dynamische code naar HTML te 'vertalen'. Voor de gebruiker veranderd er niks, het is alleen een stuk gemakkelijker voor de developer. Voor mijn onderzoek heb ik naar drie verschillende template engines gekeken:

* handlebars
* express handlebars
* ejs

## Handlebars
Handlebars is een template engine die werkt met Node.js. Dit is een tool is die helpt bij het genereren van HTML-bestanden met dynamische inhoud. Ook kan statische data gebruikt worden. De engine maakt gebruik van een sjabloonbestand met tags en variabelen die later worden vervangen door de werkelijke waarden wanneer de pagina wordt gerenderd en eruit zien als normale HTML.


## Express handlebars
Tijdens mijn onderzoek van templating kwam ik op github [express-handlebars](https://github.com/ericf/express-handlebars) tegen. Ik had door de readme even doorgelezen en vond het eerste stukje dat de auteur geschreven had erg sterk. 

De auteur zei: 
_'I created this project out of frustration with the existing Handlebars view engines for Express. As of version 3.x, Express got out of the business of being a generic view engine — this was a great decision — leaving developers to implement the concepts of layouts, partials, and doing file I/O for their template engines of choice.'_

In eerste instantie was ik erg enthousiast over deze manier van werken van deze templating engine maar ik kreeg deze niet goed werkend. Ik wilde ook nog andere templating engine gaan testen en toen kwam ik uit bij ejs.

## Ejs
Uiteindelijk heb ik voor de templating engine ejs gekozen. Ejs is niet bij iedere developer en docent op school even geliefd maar tijdens het testen was ik hier positief verrast door. Ik heb niet veel problemen gehad met het installeren en testen van ejs in tegenstelling tot de andere twee templating engines die ik het getest.

![image](https://user-images.githubusercontent.com/62010539/223429443-d18e6a1b-e8bc-42c5-a7ea-b2ea0210e45b.png)
