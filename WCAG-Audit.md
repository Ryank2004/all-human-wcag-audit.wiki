 # Test op atleticoamsterdam.nl

De eerste stap was een lighthouse accesibility test uitvoeren op een zelf gekozen website.
Ik ben voor de website gegaan van mijn kickboks vereniging. Het is niet de mooiste website dus was erg benieuwd naar het resultaat.
In Dev Tools ben ik naar lighthouse gegaan en heb ik de test gedaan. Hier zijn de resultaten:
<img width="800" alt="Screenshot 2023-10-17 at 19 51 01" src="https://github.com/Ryank2004/all-human-wcag-audit/assets/25478764/1161ddc7-4f3a-4fe3-a4b6-d8af691d10c8">
<img width="800" alt="Screenshot 2023-10-17 at 20 05 40" src="https://github.com/Ryank2004/all-human-wcag-audit/assets/25478764/42d7fe92-69df-4ed1-adf3-403579f656de">

Uit de test blijkt dat de toegankelijkheid vrij goed is, maar er zijn er paar punten die verbeterd kunnen worden.
1. De tekst van de footer is slecht leesbaar. Het contrast moet hoger.
2. Niet alle links zijn goed toegankelijk voor bijvoorbeeld een screenreader.
3. Niet alle headers staan in de goede volgorde. Dit is nodig voor goede keyboard navigatie.

**Hoe los je dit op?**

1. Bij het eerste probleem kan je in CCS de kleur aanpassen van de tekst of de achtergrond. Check daarna weer of het contrast wel goed is,.
2. **href="taxhike.html" aria-label="Read more about Seminole tax hike">[Read more...**. Hier staat een voorbeeld van een goed toegankelijke link. De screenreader kan niet altijd de tekst van een Img lezen, daarom gebruik je "aria-label" om duidelijk te maken wat de screenreader kan oplezen.
3. Om de volgorde van de headers aan te passen moet je het in de HTML aanpassen. Je mag maar één h1 en hebben niet twee. Dit moet kloppen om een goede tab navigatie te hebben.


**De keyboard navigatie test**

Mensen die niet in staat zijn hun muis te gebruiken vanwege een handicap moeten nog steeds een website kunnen gebruiken door middel van keyboard navigatie. Dit word gedaan door met de tab knop door een website te kunnen gaan. Dit heb ik getest op de Atletico website. De eerst paar tabs werken in de navigatie bar, maar daarna houd het op. Om weer terug te gaan moet de de pagina refreshen. Dat kan natuurlijk ook via je keyboard met CNTRL + R, maar dat is niet zo netjes.

**Screenreader test**

Bij deze test maak ik gebruik van de VoiceOver van Mac. Hier mee test is het klopt wat de VoiceOver opleest en wat ik daadwerkelijk zie.
Alleen de titel werkt. De rest in de navigatie bar word opgelezen als "list with 5 items" en alle foto's worden opgelezen als "link".
Voor links moet je dus een Aria-label toepassen om te zorgen dat de screenreader iets opleest ipv "link".

**Interactive elements**

In deze test kijk ik of interactieve elementen zoals button en links te onderscheiden zijn van non interactie elementen. 
Een gebruiker moet weten of je ergens op kan klinken zonder de hover state te gebruiken voor als diegene geen muis kan gebruiken. Op de Atletico website maken ze soms gebruik van buttons op de foto's, maar dus niet altijd en dat zou wel moeten of tenminste een button eronder.

**Heading en Landmarks**

Zoals ik bij probleem 3 heb verteld staan de headers niet in de goede volgorde. Dit is belangrijk zodat een gebruiker die gebruikt maakt van keyboard navigatie goed door de site kan navigeren. 