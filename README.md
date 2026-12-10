# Mijn Receptenboek

Een eenvoudige, responsive receptenwebsite voor GitHub Pages. De site gebruikt alleen HTML, CSS, JavaScript en `recipes.json`; er is geen server of betaalde hosting nodig.

## Lokaal bekijken
Open `index.html` in een browser. Voor het ophalen van `recipes.json` werkt een lokale webserver het betrouwbaarst (bijvoorbeeld de Live Server-extensie in VS Code).

## Gratis publiceren met GitHub Pages
1. Maak op GitHub een repository aan, bijvoorbeeld `mijn-receptenboek`.
2. Upload alle bestanden en mappen uit deze projectmap naar de hoofdmap van de repository.
3. Open **Settings → Pages**.
4. Kies bij **Build and deployment**: `Deploy from a branch`.
5. Selecteer branch `main` en map `/ (root)`, en klik op **Save**.
6. Na publicatie staat de website op `https://JOUWGEBRUIKERSNAAM.github.io/mijn-receptenboek/`.

## Recepten toevoegen
Open `recipes.json` en voeg een receptobject toe. Gebruik een unieke `id` (kleine letters en koppeltekens), een `category` die overeenkomt met een categorie-ID en geef de velden op:
- `name`: naam van het gerecht
- `category`: `voorgerechten`, `hapjes`, `desserts`, `sauzen`, `soepen` of `hoofdgerechten`
- `time`: bereidingstijd
- `servings`: aantal personen
- `description`: korte omschrijving
- `image`: afbeeldings-URL (https)
- `ingredients`: lijst van strings of objecten met `amount` en `name`
- `steps`: lijst met bereidingsstappen

Sla op en upload de wijziging naar GitHub. De gepubliceerde website wordt daarna bijgewerkt.

## Favorieten
Favorieten worden in de browser van de bezoeker opgeslagen met `localStorage`. Ze worden dus niet automatisch tussen verschillende apparaten gesynchroniseerd. De recepten zelf staan in `recipes.json` en zijn voor alle bezoekers hetzelfde.

## Afbeeldingen
De voorbeeldrecepten gebruiken afbeeldings-URL's als tijdelijke illustraties. Vervang die door eigen foto's of rechtenvrije afbeeldingslinks. Bij voorkeur plaats je eigen afbeeldingen in een map `images/` in de repository en verwijs je ernaar met bijvoorbeeld `images/lasagne.jpg`.
