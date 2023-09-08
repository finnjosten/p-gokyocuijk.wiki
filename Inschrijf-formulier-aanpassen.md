## Aanpassen van het inschrijf formulier
Hoewel het niet de bedoeling is dat je het hoofd schrijf forumlier voor de club veranderd moet het toch ooit gebeuren. Stel het formulier is veranderd van link of werkt niet meer, Of je hebt een nieuw formulier.

***

## DOE DIT ALLEEN ALS HET ECHT NOODZAKELIJK IS


Start door in de file manager naar `informatie > inschrijven` te gegaan, open hier de `index.php`

Scroll totdat je `<h2>Inschrijven bij Gokyo Cuijk:</h2>` ziet staan, dit is waar de formulieren staan.

Hier onder staan deze 3 regels.
```
<iframe src="https://docs.google.com/forms/d/e/1FAIpQLScTfKRPGl39syvFFTRcVk7qqIdYKJacRQhKnB5Nfx2SPnA-qw/viewform"></iframe>
                <a class="tele-btn" href="https://docs.google.com/forms/d/e/1FAIpQLScTfKRPGl39syvFFTRcVk7qqIdYKJacRQhKnB5Nfx2SPnA-qw/viewform">Open formulier</a>
                <p class="help-text" id="toernooi">Laad of werkt het formulier niet? Klik dan <a href="https://docs.google.com/forms/d/e/1FAIpQLScTfKRPGl39syvFFTRcVk7qqIdYKJacRQhKnB5Nfx2SPnA-qw/viewform" target="_blank">hier</a></p>
```

Bij de `<iframe></iframe>` pas je de `src=""` aan. haal eerst de oude link weg en vul tussen de "" de nieuwe link in.  
Ga nu naar de `<a></a>` op de 2e regel pas hierbij de `href=""` aan. opnieuw haal de oude link weg en plak de nieuwe tussen de "".
Nu op de derde regel staat iets verder naar rechts ook een `<a></a>`. doe hiermee het zelfde als de vorige.