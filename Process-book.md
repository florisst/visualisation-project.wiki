Welcome to the visualisation-project wiki!
# Maandag 8-06-2015#
* CSV bestanden met het weer zijn omgezet in JSON bestanden.
* Het script op de pagina is zo aangepast dat het de benodigde data laadt, afhankelijk van welke knop in het keuze menu er uiteindelijk aangeklikt wordt. De wedstrijd "Westelijke 2015, zaterdag, voorwedstrijden" zal de standaard zijn.
* De eerste stapjes in de visualisatie zijn gemaakt, de assen invoegen.

# Dinsdag 9-06-2015#
### Vandaag gerealiseerde punten zijn: ###
* Als de pagina geladen wordt ziet men voorlopig een leeg SVG vlak.
* Zodra er een wedstrijd en een dag gekozen worden wordt er een scatterplot getekend in dit SVG vlak.
(Afhankelijk van een gekozen wedstrijd worden de betreffende JSON bestanden ingeladen. Afhankelijk van een gekozen dag wordt er een selectie van de data gemaakt en gebruikt voor de grafiek.

### Eerst volgende stappen ###
* Volgende stap is de tooltip in orde maken
* Daarop volgende stap is het maken van een variabele pijl in de windroos.

# Woensdag 10-06-2015#
* Koste wat tijd om de tooltip voor een hele heat te updaten omdat de hele heat bij elkaar gezocht moest worden vanuit de data.
Niet helemaal gelukt de tooltip voor elkaar te krijgen vandaag

Code review: veel verschillende functies waarvan het wel duidelijk is wat er gebeurt door de gekozen namen maar wel lastig het hele plaatje te volgen. In de HTML de scipts bovenaan zetten.

# Donderdag 11-06-2015#
* Verder gegaan met de half werkende tooltip van een hele heat. Omdat een aantal dingen gister al uitgezocht waren ging dit redelijk voorspoedig.
* Als men met de muis over een ploeg gaat verschijnt er een tweede tooltip, naast de ander. Deze tooltip bevat informatie over een specifieke ploeg. De inhoud wordt geupdate maar lijkt nog niet helemaal te kloppen dus is nog een dingetje om naar te kijken.

##To do##
* Er moet een pijl worden getekend in de windroos, de svg zit al op de juiste plek en staat voorlopig op een opacity van 0.5 zodat tijdens constructie goed te zien is of de pijl goed zit of niet.
Als de pijl werkt is het de bedoeling dat alleen de pijl zichtbaar is en het svg-element zelf niet.

* Er  moet nog een selectie mogelijkheid komen voor het type wedstrijd.

# Vrijdag 12-06-2015#
* Bij het kiezen van een wedstrijd wordt er een pijl getekend in de windroos en gedraaid naar de windrichting.
* Bij een muis beweging over een data punt wordt nu een extra tooltip getoond met daar in informatie over de betreffende ploeg. Namelijk de positie op de 500, 1000, 1500 en de 2000 meter gecombineerd met de tijden.
NADEEL: niet altijd wordt de juiste ploeg weergegeven.

Uit de presentatie kwam naar voren dat het misschien een goed idee is om de scatter plot te draaien zodat deze verticaal staat in plaats van horizontaal.

# Maandag 15-06-2015#
*  Scatter plot is 90graden gedraaid waardoor hij verticaal staat in plaats van horizontaal. Er moeten nog een aantal dingen aan de scatter plot geschaafd worden, zo heeft de Y-as nu geen duidelijke as.
* Het probleem met de specifieke tooltip van ploegen in opgelost, er wordt nu correct de ploeg weergegeven.
* Er is een beetje geschoven met de verschillende onderdelen op de html pagina. Het is de bedoeling om de header op de zelfde plek te houden zodat ten alle tijden de windroos zichtbaar is. Voorlopig lukt dit nog niet helemaal.

# Dinsdag 16-06-2015#
* Nieuwe functies aangemaakt waardoor een type wedstrijd gekozen moet worden voordat de grafiek getekend wordt. Schakeling tussen alleen voorwedstrijden dan wel finales en voorwedstrijden en finales verloopt soepel, de  juiste grafiek wordt getekend.

# Woensdag 17-06-2015#
### code review ###
* Er zijn meerdere load-functies die gebruik maken van een queue, kan ook in 1 keer.
* Er staan grote functies en helper functies door elkaar, geordend op wanneer ze zijn toegevoegd en niet zo zeer op relevantie. Code een stuk leesbaarder als dit geordend wordt op relevantie.
* commentaar en namen van variabelen houden het leesbaar  

### werk verzet ###
* Een nieuwe pijl (groen) wordt getekend in de windroos en is doorzichtig, wanneer men met de muis over de scatter plot beweegt wordt de tijd die bij die muis-coördinaten hoort gebruikt om de windrichting per uur uit een array te lezen. De richting van de groene pijl in de windroos wordt aangepast op dat uur.

* Bij het navigeren door de verschillende wedstrijden en dagen komt het voor dat er meerdere grafieken over elkaar getekend worden waar een grote chaos ontstaat. Het hele script is op een andere manier opgeschreven (in drawscatter.js ipv WillemAlexander.js) Het lijkt er op dat het nu opgelost is. De data wordt hier in 1x ook ingeladen in het script ipv per wedstrijd.

# Donderdag 18-06-2015#
* Indeling van de crew-tooltip aangepast: Nu een div in een div waarvan de content aangepast wordt.
* Variabelen die in de crew-tooltip aangepast: nu losse variabelen voor zowel de positie als de tijd van de intervallen 500m, 1000m, 1500m en finish. Zodat deze los in de verschillende div's gezet kunnen worden.
* in de functie updateHeatTooltip zijn de verschillende ploegnamen in 1 array gezet met de naam baan. De array wordt afgelopen en voor elke baan waar er geen ploegnaam in staat wordt de waarde ----- zodat dit kan worden weergegeven in de tooltip ipv "undefined".
* Als men over de pagina scrollt was het de bedoeling dat de header vast zou blijven staan op zijn plaats en de section hier onder door schoof. 
Echter bleek dit niet de beste oplossing dus is er voor gekozen om de header mee te laten scrollen met de rest van de pagina. Hierdoor is meer van de visualisatie te zien.
* Als men de muis over de scatter beweegt was er al een verandering in richting van de pijl te zien maar nu is er ook in de infobox een update van de windsnelheid en de maximale windstoot.

# Vrijdag 18-06-2015#
* Een conclusie blokje staat onderaan de pagina weergegeven
* Bij het kiezen van een dag werd de data van het hele weekend weggegooid. Bedacht je toch de andere dag te willen zien, werd er een lege grafiek getekend. Dit is aangepast waardoor de data behouden blijft.
* Bij het selecteren van een andere wedstrijd wordt de windinformatie en de windpijl weggehaald omdat er geen dag geselecteerd is.


# Dinsdag 23-06-2015#
* Tooltips omgedraaid omdat men leest van links naar rechts. de heat-tooltip is het meest zichtbaar en staat nu links georiënteerd.
* Padding toegevoegd aan de tooltip.
* kleuren zijn iets aangepast.
* De SVG wordt nu weggehaald op het moment dat er een nieuwe wedstrijd aangeklikt wordt. Dit om te voorkomen dat een tooltip te zien zou kunnen zijn op het moment dat er geen grafiek wordt weergegeven

# Woensdag 24-06-2015#
Code onder de loop genomen na aanleiding van de code review.
* aantal variabelen bovenaan global gedefinieerd.
* vaker white space tussen blokjes code en comment wat dat stukje doet.
* multiline comments boven functies.

# Donderdag 24-06-2015#
Twee kleine bugs zijn uit de visualisatie gehaald.
* De muis moest op precies de juiste plek staan om correct de twee verschillende tooltips te laten zien, althans met gelijke data. Zodra de muis net onder het midden van een data punt stond rekende hij dit al alsof je het datapunt voorbij was en dus naar de volgende heat keek. Dit is opgelost door de y-coördinaten van de muis met 10 pixels te verschuiven alvorens terug te rekenen naar de tijd en de data.
* De heat-tooltip werkte niet voor de eerste heat in de grafiek omdat de functie een index mee krijgt en voor 5 plekken voor en na deze index in de data array kijkt of deze punten dezelfde heat betreffen. Echter voor de eerste heat krijgt de functie een index van 0 mee. Met een ingebouwde if-statement dat als de index lager dan 6 is er alleen 5 plekken verder gekeken hoeft te worden en terug tellen niet nodig is werkt de tooltip wel voor de eerste heat al.