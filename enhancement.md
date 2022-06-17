# Progressive Enhancement

### Wat is een Progressive Enhancement?
Een Progressive Enhancement is het toevoegen van functionaliteiten. Een website is met basis functionaliteiten nog steeds bruikbaar, maar door meer toe te voegen zoals het gebruik van javascript en API's kan de gebruikerservaring verbeteren

[[/wikiImages/enhance.png|width=750px|Enhancement]]

## Mijn enhancement
Ik wil mij volledig gaan focussen op het form waar de gebruiker zijn auto moet invullen. Ik wil ervoor zorgen dat de gebruiker zo min mogelijk hoeft in te vullen. Mijn input velden zijn nu de volgende:

[[/wikiImages/inputs.png|width=500px|Inputs]]

### Data van de auto
Ik kan data ophalen uit een API zodat de gebruiker alleen maar zijn kenteken hoeft in te vullen. Ik kan er dan voor zorgen met Javascript dat de rest vanzelf gaat.


### Locatie
De gebruiker moet een locatie invoeren, er kan dan gekeken worden hoe ver een match van jou vandaan is. Dit kan gedaan worden met Geolocation. De browser vraagt of jij je locatie wilt delen. Als je daar toestemming voor geeft zal het automatisch ingevuld worden.

### Fallback
Als Javascript niet beschikbaar is is de website nog steeds prima bruikbaar. Het form moet dan wel handmatig ingevuld worden. De locatie word nu opgehaald doormiddel van Geolocation. Dit zijn dan coördinaten. Deze coördinaten gebruik ik om een kaartje te laten zien van google maps met de locatie erbij. Doormiddel van Geolocation zijn deze precies. Als je dit zelf moet invullen word het dat niet meer.

### Locatie met Geolocation
[[/wikiImages/locatieDetail.png|locatie]]

### Locatie handmatig (Zoek Amsterdam)
[[/wikiImages/locatieAmsdam.png|locatie]]
