# API's
Tijdens de les van frontend heb ik gekeken naar potentiele API's die ik kan gaan gebruiken voor mijn project. Ik heb gekeken naar:

### Intersection Observer
Als je scrolled kan ik nieuwe dingen laten zien. Hij kijkt dan of iets in beeld is.
- https://developer.mozilla.org/en-US/docs/Web/API/IntersectionObserver

### Geolocation
Om locatie op te vragen van de gebruiker.
- https://developer.mozilla.org/en-US/docs/Web/API/Geolocation


### Fetch
Op data uit een API op te halen
- https://developer.mozilla.org/en-US/docs/Web/API/Fetch_API


### Keuze
Ik ga gebruik maken van de Geolocation API. Dit kan mij gaan helpen om het form sneller, en makkelijker te maken. Dit is dan ook gelijk progessive enhancement. Met gebruik van Geolocation ga ik de longitude en latitude opvragen van de gebruiker. Op die manier kan ik nauwkeurig de locatie bepalen en dan deze laten zien op een kaart. 

Fetch ga ik gebruiker voor mijn third-party API. Dit ga gebruiken om het Json bestand uit te lezen van de API en op die manier de data te gebruiken.

Intersection Observer ga ik niet gebruiken. Op de pagina's van mijn feature kan je eigenlijk bijna niet scrollen. Dan zou de intersection observer alleen gebruikt worden als er meerde auto's te vinden zijn op een pagina. Het gebruik is daarom minimaal, en zie ik geen goede functionaliteit die ik daar aan kan koppelen.

Om gebruik te maken van de Geolocation heb ik de code gepakt van MDN en deze zelf aangepast naar wat ik nodig heb.
```javascript
  function success(pos) {
  var crd = pos.coords;

  console.log(`location : ${crd.latitude}, ${crd.longitude}`);
  let locatieForm = document.getElementById("locatie");
  locatieForm.setAttribute("value", `${crd.latitude}, ${crd.longitude}`);
}

function error(err) {
  console.warn(`ERROR(${err.code}): ${err.message}`);
}

navigator.geolocation.getCurrentPosition(success, error);
```




## Third party API
Voor mijn third party API heb ik gekozen voor een kenteken API. Voor nederlandse kentekens zijn er twee. Er is er een van de overheid. Hier heb je een API key voor nodig. De tweede optie is van het RDW.

Kenteken Overheid
- https://overheid.io/documentatie/voertuiggegevens

Kenteken RDW
- https://opendata.rdw.nl/Voertuigen/Open-Data-RDW-Gekentekende_voertuigen/m9d7-ebf2

De data van het RDW kreeg ik niet volledig werkend. Ik kon bijvoorbeeld kentekens niet vinden. De API van de overheid had alle kentekens. Ik heb dus uiteindelijk gekozen voor deze.

### Werking
Om de API werkend te krijgen heb ik gebruik gemaakt van Fetch. Fetch heb je nodig om de data van de API op te halen. De volgende code is gebruikt om de API aan te roepen, en mijn progessive enhancement compleet te maken.

```javascript
async function fetchData() {
    let fetchValue = document.getElementById("kenteken").value;
    const url = "https://api.overheid.io/voertuiggegevens/" + fetchValue;
    let response = await fetch(url, {method:"GET", headers: {"ovio-api-key": "773164d38a56bd1212a472e6f01210a124120d654e5c4ae8c67a1b7dbefbcca5"}});
    let fetchLog = await response.json();

    if(fetchLog.error) {
        return false;
    }
    
    if(fetchLog.merk) {
        merkInput.value = fetchLog.merk;
    }

    if(fetchLog.eerste_kleur) {
        kleurInput.value = fetchLog.eerste_kleur;
    }

    if(fetchLog.handelsbenaming) {
        typeInput.value = fetchLog.handelsbenaming;
    }

    if(fetchLog.kentekenplaat) {
        kentekenInput.value = fetchLog.kentekenplaat;
    }

    console.log(fetchLog);
}

const kentekenInput = document.querySelector("input[name='kenteken']");
const merkInput = document.querySelector("input[name='merk']");
const kleurInput = document.querySelector("input[name='kleur']");
const typeInput = document.querySelector("input[name='type']");

kentekenInput.addEventListener("input", fetchData);
```
### Uitleg
Eerst maak ik een variable aan zodat ik de link van de API kan veranderen. De link moet ik veranderen voor ieder kenteken. Op die manier is de value die mensen invullen in het form deel van de link. Daarna voeg ik alles bij elkaar. De variabele response is dan de hele link die nodig is om het request te maken. Ik gebruik de fetchLog om vervolgens de data in het form te krijgen.

### Resultaat
[[/wikiImages/resultaatAPI.png|APIresult|width:"250px"]]

