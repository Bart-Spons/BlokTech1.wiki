# Wat is Client-side Component?
Een client-side component is een stukje code dat op de computer van de gebruiker (in de webbrowser) wordt uitgevoerd en dat helpt bij het maken van interactieve en dynamische webpagina's. Het kan bijvoorbeeld bestaan uit HTML, CSS en JavaScript. Deze componenten worden vaak gebruikt in webontwikkelingsframeworks om grote webapplicaties in kleinere, herbruikbare delen op te delen. Dit maakt het gemakkelijker om de code te beheren en te onderhouden. Door meer van de verwerking aan de kant van de gebruiker te doen, kan de prestatie van webapplicaties verbeteren omdat er minder gegevens tussen de client en de server moeten worden uitgewisseld. Dit zorgt voor een betere gebruikerservaring omdat de pagina's sneller kunnen worden geladen en responsiever zijn.

***

# 🤔 Wat heb ik allemaal gemaakt voor de client?
- Filter, de client kan voetballers filteren op positie.
- Client kan voetballers toevoegen
- Tekst op de search pagina, "iedere" veranderd elke 5 seconden van kleur omdat dit een belangrijk woord is.
- [API](https://github.com/Bart-Spons/BlokTech1/wiki/API)
- Partials, header en footer gemaakt op apparte pagina's.

***

# ✅ Wat werkt zonder javascript?
- filter via back-end, werkt zonder javascript.
- mensen toevoegen via back-end, werkt zonder javascript.
- [API](https://github.com/Bart-Spons/BlokTech1/wiki/API), deze wordt via de backend ingeladen.
- De partials, gebruikt voor header en footer. 

Header: `<%- include ('header.ejs') %>`

Footer: ` <%- include ('footer.ejs') %>`

***

# ❌ Wat werkt niet zonder javascript?
- De tekst "iedere" op de Search pagina. Deze tekst krijgt om de 5 seconden een andere kleur om dit woord te benadrukken. Dit werkt niet als de javascript uitstaat. Dit is mijn [progressive enhancement](https://github.com/Bart-Spons/BlokTech1/wiki/Progressive-enhancement). Als de javascript uitstaat dan werkt de website naar behoren.

***

# ✅ CSS
- Ik heb rustige kleuren gebruikt. De kleur groen heb ik veel verwerkt, dit is natuurlijk gebaseerd op een voetbalveld. Een voetbalveld is ook groen dus daarom heb ik de keuze gemaakt om deze kleur veel te gebruiken in mijn applicatie.
- Navigatievalk. Ik heb deze zo gemaakt dat het blokje van de huidige pagina groen kleurt zodat de gebruiker altijd weet op welke pagina hij/zij zich bevind. Dit is handig als een gebruiker nog niet bekend is met mijn applicatie.
