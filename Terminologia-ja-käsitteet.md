# MVC framework
Sovellusta luodaan kolmessa tasossa:
* Model (malli) - yhteydet tietovarastoihin (tietokantoihin) ja niiden vaatimat tietorakenteet
* View (näkymä) - sovelluksen käyttäjän näkymät tietoihin, esim. www-sivut
* Controller (ohjain) - reagointi käyttäjän pyyntöihin ja tiedonsiirto mallin ja näkymän välillä

![](https://github.com/MikaVainio/Huoltotietokanta/blob/master/Docs/ModelViewController.png)

# HTTP protocol
Hyper Text Transfer Protocol määrittelee selaimen ja web-palvelimen välisen liikenteen muodon. Selain lähettää palvelimelle eriliaisia pyyntöjä (request), joista tärkeimmät ovat:
* Get - sivun tai tietojen latauspyyntö asiakassovellukseen
* Post - lomakkeen tai tietojen lähetyspyyntö palvelinsovellukselle
* Put - tietojen päivityspyyntö palvelinsovellukselle
* Delete - tietojen poistopyyntö palvelinesovellukselle

Palvelin vastaa (response) pyyntöihin lähettämällä web-sivun tai tiedot asiakassovellukselle. Mikäli pyyntö on virheellinen, asiakassovellukselle lähetetään virheilmoitus (virhekoodi ja mahdollisesti sivu, jossa kerrotaan virhe käyttäjälle ymmärrettävässä muodossa.

HTTP-protokollan määrittelydokumentaatio löytyy [täältä](https://github.com/MikaVainio/Huoltotietokanta/blob/master/Docs/ModelViewController.png)

Node.js-pohjainen palvelin saadaan reagoimaan pyyntöön esimerkiksi seuraavan koodinkatkelman mukaisesti:

```javascript
const server = http.createServer((request, response) => {
  response.statusCode = 200;
  response.setHeader('Content-Type', 'text/plain');
  response.end('Tässä pyydetyt tiedot\n');
});
```

# Middleware
Sovellus tai koodilohko, joka suorittaa toimintoja pyynnön ja siihen liittyvän vastauksen välissä. Seuraavassa esimerkissä on käytetty Express-kirjaston body-parser-middlewaren  koodia URL-osoitteen ja siihen sisältyvän käyttäjätunnuksen tulkintaan.
```javascript
// Otetaan Express-kirjasto ja body-parser Middleware käyttöön
var express = require('express')
var bodyParser = require('body-parser')

// Luodaan palvelin Express-sovelluksena
var server = express()

// Luodaan JSON-parseri
var jsonParser = bodyParser.json()

// Luodaan application/x-www-form-urlencoded -parseri
var urlencodedParser = bodyParser.urlencoded({ extended: false })

// Dekoodataan URL-osoitteeseen /login  tulevien POST-pyyntöjen body-osat
server.post('/login', urlencodedParser, function (request, response) => {
  if (!request.body) return response.sendStatus(400) //Virhe puuttuvasta body-osasta
  response.send('welcome, ' + request.body.username)
})
```
# Non blocking code

# Routing

# REST

# Module

# Partial