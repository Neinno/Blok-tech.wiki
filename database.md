# Database Structure
Als ik nu mijn server start kan ik data toevoegen, en deze ook echt zien. Het probleem is dat als ik mijn server uit zet, dan is alles weer weg. Dit kan ik oplossen door een database te gebruiken.

De inputs van het form worden nu opgeslagen in de database. Al deze inputs zijn strings.

Ik heb MongoDB gebruikt als database.

## Database:
```
 Slug: Kenteken (string)
 Merk: (string)
 Type: (string)
 Kleur: (string)
 Locatie: (string) 
```

[[/wikiImages/mongo.png|database]]

- MongoDB maakt zelf een ID voor mij aan.
- De Slug is het zelfde als het kenteken van de auto
- Kenteken, Merk, Type en Kleur zijn allemaal required.

Bron:
- MongoDB: https://www.mongodb.com/docs/

