# Resultaten Lighthouse-test

Deze Lighthouse-test is uitgevoerd op de desktop-versie van [de website van bever](bever.nl).

<img width="530" height="660" alt="Een score van 81 op de Lighthouse-test van Bever.nl" src="https://github.com/user-attachments/assets/05eeedf5-e665-4f6a-ae31-14a5b32b2656" />

De site krijgt een score van 81. Een paar opvallende problemen zijn uit de test naar voren gekomen:

* Knoppen hebben geen toegankelijke naam: dit betekent dat schermlezers geen goede beschrijving kunnen geven waar de knop in kwestie over gaat. Een goede oplossing voor dit probleem is te realiseren door de knoppen een titel toe te kennen die de functionaliteit van de knop omschrijft. 

`<button class="YourClassHere">Lees meer</button>`

Hiermee kunnen gebruikers van een website die afhankelijk zijn van een schermlezer de knop goed gebruiken, doordat ze nu weten wat de knop daadwerkelijk doet op de site.


* Links hebben geen herkenbare naam: door gebruik te maken van linktekst kun je duidelijk maken aan gebruikers die afhankelijk zijn van een schermlezer waar een bepaalde link naartoe leidt, waardoor de link als gevolg bruikbaar wordt voor die groep gebruikers. Een mogelijke oplossing hiervoor is het toekennen van een aria-label aan knoppen waarin beschreven wordt waar de link toe dient. Bijvoorbeeld:

`<a href="bever.nl/wandelschoenen/wandelschoen_lowa_1" aria-label="Meer informatie over wandelschoen 1 van het merk Lowa"></a>`

Gebruikte bron voor oplossing: [Deque University: Links must have discernible text](https://dequeuniversity.com/rules/axe/4.10/link-name)

* Kopelementen worden niet weergegeven in aflopende volgorde: er wordt als eerste heading een h4 gebruikt. Dit zou logischerwijs een h1 moeten zijn, aangezien die als eerst dient te komen. Een simpele oplossing zou zijn om dit te vervangen door een h1 en om die dan met verschillende soorten styling aan te passen naar wens.


De Lighthouse-test heeft echter ook een paar opvallende dingen wél als goed bevonden. Een paar daarvan zijn de volgende:

* button- link en menuitem-elementen hebben toegankelijke namen: hoewel sommige buttons als niet toegankelijk werden bevonden, hebben de buttons met links en menuitem-elementen wél een toegankelijke naam gekregen. Dit is vooral fijn voor gebruikers die afhankelijk zijn van een schermlezer.

* De contrastverhouding van achtergrond- en voorgrondkleuren is voldoende: in Sprint 3 hebben we geleerd dat kleur ook een onderdeel is van hoe toegankelijk een website nou precies is. In het contrast-gedeelte van de Lighthouse-test is dit als 'voldoende' bevonden.

* html-element bevat een [lang]-kenmerk: het bestand heeft een geldig [lang]-kenmerk, waardoor gebruikers die afhankelijk zijn van een schermlezer de pagina correct aangekondigd krijgen door hun schermlezer. Anders gaat de schermlezer namelijk door in de standaardtaal die gedefinieerd is voor de schermlezer, waardoor de pagina een stuk minder bruikbaar wordt voor de gebruiker.

* Afbeeldingselementen hebben geen [alt]-kenmerken die overbodige tekst bevatten: een goede [alt]-tekst hoort bij iedere afbeelding, zodat ook gebruikers met een schermlezer goed kunnen begrijpen waar de foto over gaat, zelfs als ze de foto niet kunnen zien. Maar sommigen raken overijverig en schrijven daarbij al snel te veel tekst bij een afbeelding uit. Het is verrassend om te zien dat dat bij bever.nl niet het geval is.



# Testresultaten van de handmatige tests

## Keyboard tabbing test

Bij het tabben door de website zie je aanvankelijk in de navbar dat de geselecteerde elementen onderstreept worden. Het liefst zie je natuurlijk een volledige outline. Nadat je echter de navbar passeert in de tab-volgorde, is het visueel totaal niet meer duidelijk welk element er nou geselecteerd is met de tab-knop. Af en toe verspringt een element met een paar pixels, maar zelfs met het blote oog is dit verschil nauwelijks te zien, laat staan voor iemand die echt afhankelijk is van een schermlezer. Tenslotte is het zo dat de tabvolgorde te vaak blijft steken op plekken waarvan gebruikers zouden zweren dat ze er al minstens twee keer voorbij zijn getabd.

Daarbij moet gezegd worden dat de geselecteerde elementen wél allemaal interactief horen te zijn, dus er worden geen elementen geselecteerd waar de gebruiker zelf niks mee kan.

<img width="1918" height="994" alt="Een screenshot van de site van Bever, waar geen focus outlines te zien zijn" src="https://github.com/user-attachments/assets/64df4f63-40e9-41c6-a70a-8fb8c6eeabd7" />


## Screen reader-test

De test begint met iets opvallends: het logo van Bever (de gele bever) wordt eerst correct opgelezen als "Bever logo groen". Als je echter met de muis hovert over de letters in het logo, zegt de screen reader "image link (uitgesproken als 'iemaazje link')". Dit duidt op een slechte naam die is meegegeven met het logo, waardoor een afhankelijke gebruiker nu niet weet wat de 'image link' eigenlijk is (of waar hij heen leidt). Dit komt meerdere keren voor op de pagina, ook bij aanbieding-cards. Opvallend is ook dat de screen reader pas voorleest wat de afbeelding zou moeten voorstellen op het moment dat de gebruiker er op klikt, wat eigenlijk veel te laat is.

Vervolgens test ik de navbar, waar de screen reader correct ieder item op de navbar voorleest. Een gebruiker met een screen reader zal dus geen problemen ondervinden bij het navigeren van de navbar. Ook alle sub-items worden correct voorgelezen. Een gebruiker van deze site kan dus in ieder geval vinden wat diegene zoekt.

Op de aanbiedingen-slideshow worden de 'volgende'- en 'terug'-knoppen respectievelijk opgelezen als 'next slide knop' en 'previous slide knop'. Aangezien deze website in het Nederlands is en het een uitsluitend Nederlandse winkelketen betreft, is het neerzetten van Engelse beschrijvingen op de site niet wenselijk, aangezien de gebruiker hoogstwaarschijnlijk Nederlands spreekt. Hier zou Bever nog wat aan kunnen doen.

Op individuele artikel-cards wordt de titel van het artikel correct voorgelezen. Wat wél opvalt, is dat de prijzen wél correct worden opgelezen, maar dat in het geval van bijvoorbeeld een aanbieding niet duidelijk is welk bedrag nou de originele prijs is en welk bedrag de nieuwe prijs is.

Ten slotte worden de social media links voorgelezen als 'bevernl link'. Ook dit kan makkelijk verholpen worden door de links een toegankelijke naam te geven.

## _Interactive elements_- en _headings/landmarks_-test

De interactieve elementen worden grotendeels maar niet allemaal gelezen door de screen reader. Met name de losse product-cards lijken overgeslagen te worden door de screen reader. Dit heeft hoogstwaarschijnlijk te maken met welke tags die HTML-elementen zijn gemaakt.

Daarna de headings. Die beginnen niet met een h1-element zoals dat verwacht zou worden volgens de richtlijnen, maar met een h2-element. Voor de rest wordt wel iedere heading correct voorgelezen door de screen reader, met nuttige beschrijvingen voor de gebruiker. Over het algemeen zou een gebruiker dus over de hele site moeten kunnen navigeren om te vinden wat ze zoeken.