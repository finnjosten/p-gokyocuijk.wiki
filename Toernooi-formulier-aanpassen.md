Start door in de file manager naar `informatie > inschrijven` te gegaan, open hier de `index.php`

Scroll totdat je `<h2>Inschrijven Toernooien:</h2>` ziet staan, dit is waar de formulieren staan.


Om een formulier aan te passen moeten we eerst het volgende hebben:
 - Een link naar het formulier heb.
 - De eind datum van het inschrijven.
 - Een klein tekstje wat de toernooi is en waar het is.

Als je dat hebt kunnen we naar het volgende gaan en dat is het invoegen.
Bedenk eerst op welk van de 2 blokken je het wilt invoegen. 
Je hebt er 2 onder elkaar staan en kunt ze herkennen aan de `<?php ?>` haakjes.

Je kunt 2 formulieren in het totaal laten zien, als je blok 1 al hebt gebruikt pak dan blok 2.
Begin altijd met blok 1 als blok 2 nog niet gebruikt is.

***

Om het formulier in te voegen neem je de volgende stappen:
1. Ga naar `$expDate` in het block dit is de verval datum, tussen de "" de datum is. Het formaat is jjjj/mm/dd.
2. Ga naar `$formLink` in het block dit is waar je het formulier link moet invoegen tussen de "". Je mag gewoon de hele link invoegen.
3. Ga naar 
```
<h3>[Toernooi Naam]:</h3>
<p>
    Wil jij je inschrijven voor de [Toernooi Naam] doe dat dan hieronder!
    <br>
    Dit toernooi vind zich plaats in [toernooi plaats] op [toernooi datum]. Inschrijven is mogenlijk tot '.$expDate.'.
</p>
```
Vervang de [Toernooi Naam] voor de naam van het toernooi.
Dan kun je de kleine tekst tussen de `<p> </p>` haakjes invoegen. 
Wil je tekst op een nieuwe regel hebben? voeg dan `<br>` toe, wil je een regel ertussen hebben voeg dan `<br><br>` toe.

***

Als het goed is heb je nu alles ingevoegd. Sla nu het bestand op en ga naar de website om het te check!!!
Het formulier word vanzelf weg gehaald van de site als het na de verval datum komt.