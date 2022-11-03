Welcome to the all-human-wcag-audit wiki!

# Lighthouse test
Ik heb de lighthouse test uitgevoerd op de website Diemernieuws. (https://www.diemernieuws.nl/) 
Dit is een website waar al het nieuws in de omgeving Diemen, mijn woon- en geboorteplaats, wordt verspreid. Uit de test kwam een accessibilty van 87.

<img width="347" alt="Schermafbeelding 2022-10-26 om 10 58 38" src="https://user-images.githubusercontent.com/112861069/197981655-872e3db7-f169-489d-b95c-b6d505434976.png">

Uit de test bleek dus dat er zich wat problemen bevonden in de website. 

### 1. Buttons do not have a accessible name
Dit houdt in dat wanneer mensen met een beperking, in dit geval blinde mensen, een screenreader gebruiken. Dat de screenreader elke button, 'button' noemen. Voor blinde mensen is het dan natuurlijk lastig om te begrijpen wat de button voor functie heeft. 
Om dit op te lossen in code zou ik de button een classnaam geven. Om een voorbeeld te geven, een button die ervoor zorgt dat je weer naar de home-pagina gaat, de naam 'home-button' geven. 

### 2. Links do not have a discernible name
Dit is nogmaals een probleem voor mensen die een screenreader gebruiken. Blinde mensen kunnen namelijk geen foto's zien, op de website van Diemernieuws heeft de foto geen omschrijving gekregen. Stel je voor de screenreader leest een artikel voor over een tennistoernooi en er staat een foto bij, is het handig als er in de code een omschrijving van de foto. Zodat de gebruiker een beeld in zijn of haar hoofd heeft van de foto. In code zou ik dit op lossen door alt text toe te voegen bij de image. 

### 3. Background and foreground colors do not have a sufficient contrast ratio
Nog een probleem wat uit de test kwam is dat sommige text moeilijk te lezen zal zijn voor sommige gebruikers. Ik denk dat dit makkelijk op te lossen is in code door kleuren te gebruiken die meer van elkaar verschillen.


## Keyboard navigatie
Ik heb handmatig een keyboard navigatie test uitgevoerd. Dit doe je door enkel je keyboard, dus niet je muis, te gebruiken bij de website. De bedoeling is dan om te kijken of je alleen met een keyboard alles kan bereiken op een website. Op de website van Diemernieuws is dit gelukt, ik kwam overal terecht door TAB en ENTER te gebruiken. 


## Headings and Landmark test
Een headings and Landmark test, test de navigatie op een website. Wanneer een blind persoon een naar een onbekende website gaat word er natuurlijk gebruik gemaakt van een screenreader. Een screenreader zoekt in het eerste geval altijd naar een heading, denk hierbij aan h1, h2, etc. Dit doet de screenreader op volgorde. Vervolgens gaat de screenreader door naar nav of main elementen. 

Ik ben eens naar de code wezen kijken van Diemernieuws. Hier word enkel gebruik gemaakt van H4 en in de header word een nav gebruikt wat dan weer wel handig is. 

Ik ben er van overtuigd dat hier wel verbetering inzit, door ook H1, H2 en eventueel H3 te gebruiken. Dit maakt het voor de screenreader duidelijk wat belangrijk is en minder. Ook leest de screenreader alles in de juiste volgorde voor. 


## interactive elements test
Door deze test te doen check je of je jezelf kan navigeren op een website doormiddel van een toetsenbord, screenreader, voice control, etc. Dit is volledig functioneel op deze website. Hier zit dus geen verbetering in.
