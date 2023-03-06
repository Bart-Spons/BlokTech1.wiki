Version control is een systeem waarbij je versies van een bestand/project kan opslaan. Als je dus verschillende versies van je code wilt opslaan is een version control systeem hier heel handig voor. Naast het terugvinden van een vorige versie, kan je ook makkelijk je code opslaan, code vergelijken, zien wie wat heeft aangepast. Ook kan je issues aanmaken, dit is handig als mensen je werk af te toe bekijken wat je hebt gedaan. Als je iets perongeluk verwijderd of een fout hebt gemaakt in je code kun je dit makkelijk oplossen.

## Git

Voor versiebeheer gebruik ik [GIT](https://git-scm.com/). Dit is een gratis en open-source versiebeheersysteem voor het bijhouden van wijzigingen in de broncode tijdens de softwareontwikkeling. Git kun je gebruiken in de terminal om commits te maken en je code pushen. Je kunt dus aan de code werken zonder deze te veranderen op github mocht het niet lukken of stel je loopt vast. Als je je code goed hebt aangepast en het een redelijk grote verandering is in je project raad ik je aan op dit dan te _pushen_ naar je github.

## Git stategie
Je kan voor jezelf kiezen hoevaak je commits maakt. Hoe maak je commits en hoe en wanneer werk je met welke branches?

**Commits**
Ik ga veel commits doen om te voorkomen dat ik te veel aanpas in één keer. Kleine aanpassingen maken iedere keer lijkt mij beter omdat je werkende code altijd veilig moet zetten.

Wat belangrijk is bij commits:
- Kort en duidelijke
- Gebruik alleen kleine letters
- Je commit moet voor andere ook logisch zijn

## 🤖 Git gebruiken

Bestanden uploaden naar github via de terminal
1. Zorg dat je in de juiste folder zit (gebruik `cd` om daar te komen)
1. `Git add .` Als je een `.` gebruikt doe je de verandering van alle bestanden selecteren, je kunt ook een specifiek bestand aanpassen. Dit doe je door de de `.` te vervangen door de naam van het bestand.

1. `Git status` 
Er is iets nieuw (groen).

1. `Git commit -m “bericht”` "Bericht" moet je vervangen voor een korte duidelijke omschrijving van de aanpassing.

1. `Git remote -v` Dit is je link naar github.

1. `Git push` Als je geen error krijgt zijn de veranderingen te zien op github!

## ❓ Hoe ziet dit uit in de terminal
<img width="890" alt="image" src="https://user-images.githubusercontent.com/62010539/223102962-85cef6e2-56e3-4f84-aa04-82625767a1b8.png">


