# MVC framework
Sovellusta luodaan kolmessa tasossa:
* Model (malli) - yhteydet tietovarastoihin (tietokantoihin) ja niiden vaatimat tietorakenteet
* View (näkymä) - sovelluksen käyttäjän näkymät tietoihin, esim. www-sivut
* Controller (ohjain) - reagointi käyttäjän pyyntöihin ja tiedonsiirto mallin ja näkymän välillä

![](https://github.com/MikaVainio/Huoltotietokanta/blob/master/Docs/ModelViewController.png)

# Event loop

# HTTP protocol
Hyper Text Transfer Protocol määrittelee selaimen ja web-palvelimen välisen liikenteen muodon. Selain lähettää palvelimelle eriliaisia pyyntöjä (request), joista tärkeimmät ovat:
* Get - sivun tai tietojen latauspyyntö asiakassovellukseen
* Post - lomakkeen tai tietojen lähetyspyyntö palvelinsovellukselle
* Put - tietojen päivityspyyntö palvelinsovellukselle
* Delete - tietojen poistopyyntö palvelinesovellukselle

Palvelin vastaa (response) pyyntöihin lähettämällä web-sivun tai tiedot asiakassovellukselle. Mikäli pyyntö on virheellinen, asiakassovellukselle lähetetään virheilmoitus (virhekoodi ja mahdollisesti sivu, jossa kerrotaan virhe käyttäjälle ymmärrettävässä muodossa.

HTTP-protokollan määrittelydokumentaatio löytyy [täältä](https://tools.ietf.org/html/rfc2616)

Node.js-pohjainen palvelin saadaan reagoimaan pyyntöön esimerkiksi seuraavan koodinkatkelman mukaisesti:

```javascript
const server = http.createServer((request, response] {
  response.statusCode = 200;
  response.setHeader('Content-Type', 'text/plain');
  response.end('Tässä pyydetyt tiedot\n');
});
```

# Middleware
Sovellus tai koodilohko, joka suorittaa toimintoja HTTP-pyynnön ja siihen liittyvän vastauksen välissä. Seuraavassa esimerkissä on käytetty Express-kirjaston body-parser-middlewaren  koodia URL-osoitteen ja siihen sisältyvän käyttäjätunnuksen tulkintaan.
```javascript
// Otetaan Express-kirjasto ja body-parser Middleware käyttöön
const express = require('express');
const bodyParser = require('body-parser');

// Luodaan palvelin Express-sovelluksena
const server = express();

// Luodaan JSON-parseri
const jsonParser = bodyParser.json();

// Luodaan application/x-www-form-urlencoded -parseri
const urlencodedParser = bodyParser.urlencoded({ extended: false });

// Dekoodataan URL-osoitteeseen /login  tulevien POST-pyyntöjen body-osat
server.post('/login', urlencodedParser, function (request, response) {
  if (!request.body) return response.sendStatus(400); //Virhe puuttuvasta body-osasta
  response.send('Tervetuloa, ' + request.body.username);
});
```

# Nonblocking code
Perinteiset web-palvelimet luovat säikeen (thread) jokaiselle pyynnölle. Jos käyttäjiä on paljon, se saattaa johtaa palvelimen resurssien loppumiseen. Node.js käyttää yhtä säiettä. I/O-operaatioissa käytetään alisäikeitä, jolloin pääsäikekeen suoritus voi jatkua samalla, kun alisäie huolehtii esim. tiedoston lukemisesta palvelimen kiintolevyltä. Ohelmoija joutuu huolehtimaan siitä, että  I/O-toiminnoissa käytetään sopivia rutiineja, jotka eivät jää odottamaan alisäikeen tehtävän valmistumista. Node.js-sovelluksessa ohjelmoijan ei tarvitse huolehtia säikeistyksestä.

Sovelluksehittäjän on kuitenkin rakennettava sovellus siten, että I/O-operaatioiden valmistumista tai monimutkaiseten funktioiden suorituksen päättymistä ei tarvitse jäädä odottamaan, vaan koodin suoritus voi jatkua. 
## Callback function
Peustekniikkana pääsäikeen keskeytymättömän suorituksen varmistamiseen käytetään callback-funktioita. Ne ovat funktioita, jotka voidaan antaa toisen funktion parametreiksi. Ne mahdollistava asynkronisen koodin suorittamisen. Seuraavassa koodikatkelmassa on esimerkki callback-funktiosta:
```javascript
// Otetaan tiedostojenkäsittelykirjasto käyttöön
const fs = require('fs');

/* Määritellään Callback-funktio, joka palauttaa tiedoston tekstinä
tai antaa virheilmoituksen jos tiedoston luku ei onnistu
*/
fs.readFile(__dirname + '/README.md', function (err, data) {
   if (err) return console.error(err);
   console.log(data.toString());
});

// Ilmoitetaan milloin seuraava vaihe ohjelmassa käynnistyy
console.log("seuraava vaihe käynnistyi");
```
Koodia suoritettaessa havaitaan, että ohjelma ilmoittaa ensin seuraavan vaiheen käynnistyneen ja vasta sen jälkeen konsoli-ikkunaan tulostuu README.md-tiedoston sisältö.

### Callback-funktion yleinen malli
Toimivan Node.js-sovelluksen kirjoittaminen ilman call-back-funktioita on lähes mahdotonta. Seuraavassa on yleinen malli:
```javascript
// Määritellään callback-funktio, joka annetaan toisen funktion parametriksi
// Tarkoituksena suorittaa se toisen funktion sisällä
var callbackFunction = function(data) {
  // Funktion toiminnot, esim. otsikko ja tiedot konsolille
  console.log('Huoltoilmoitus: ' + data);
};

// Määritellään varsinainen funktio, joka saa parametrikseen callback-funktion
var mainFunction = function(callback) {
  // Funktion toiminnot, esim. tietojen määritys (on callback-funktion data-parametri)
  callback('Öljynsuodatin vaihdettu 12.12.2017');
};

//Annetaan varsinaisen funktion parametsiksi callback-funktio
mainFunction(callbackFunction);
```
Esimerkissä varsinainen funktio kutsuu callback-funktiota ja välittää sille data-parametrin arvoksi callback-parametrin.

Node.js-ohjelmissa ei yleensä käytetä perinteistä try-catch-virheenkäsittelyä. Virheenkäsittely rakennetaan callback-funktioihin seuraavasti:
```javascript
// Määritellään callback-funktio, joka saa parametrikseen virheen ja datan
var callbackFunction = function(err, data) {
  if (err) throw err; // Annetaan virheilmoitus, jos varsinainen funktio antaa virheen
  console.log('Huoltoilmoitus: '+ data); // Suoritetaan toiminnot
};
```
## Asyncronous operations
I/O-operaatioita varten on usein käytettävissä sekä synkroninen että asynkroninen metodi. Synkronista metodia käytettäessä operaatio suoritetaan loppuun ennen kuin siirrytään seuraavaan toimintoon. Asynkronisessa toiminnossa seuraava toiminto voidaan suorittaa heti, vaikka I/O-operaatiota ei olisi vielä saatu päätökseen. Uusimmat Node.js-versiot eivät enää salli asynkronisten toimintojen käyttöä ilman callback-funktiota.
```javascript
// Otetaan tiedostonkäsittelykirjasto käyttöön
const fs = require('fs');

// Luetaan tiedosto synkronisesti muuttujaan --Blocking code
var content = fs.readFileSync(__dirname + '/README.md', 'utf-8');

//Ilmoitetaan konsolilla prosessin eteneminen
console.log(content);
console.log('seuraava tehtävä alkoi')

/* Luetaan tiedosto asynkronisesti ja palautetaan sisältö
   käyttämällä Callback-funktiota --NonBlocking code */
   fs.readFile(__dirname + '/README.md', function (err, data) {
      if (err) return console.error(err);
      console.log(data.toString());
   });

//Ilmoitetaan konsolilla prosessin eteneminen
console.log('seuraava tehtävä alkoi')
```
# Routing
Web-sovelluksessa tarvitaan reitit www-sivuihin tai API-kutsujen URL-osoitteisiin. Näitä kutsutaan Node.js ympäristössä reiteiksi (route). Kun käyttäjä kirjoittaa selaimen osoiteriville osoitteen tai asiakassovellus lähettää pyynnön johonkin URL-osoiteeseen, palvelimen on annettava siihen liittyvän sivu tai dynaaminen sisältö.
Reititys voidaan koodata suoraan tai käyttää siihen sopivaa kirjastoa. Huoltotietokannassa käytetään Express-kirjastoa.
```javascript
const express = require('express');
const server = express();

// Lähetetään juuriosoitteesta teksti-ilmoitus
server.get('/', function (request, response) {
  response.send('Olet aloitussivulla');
});
// Lähetetään ohjesivulta teksti-ilmoitus
server.get('/ohjeet', function (request, response) {
  response.send('Täältä löytyvät käyttöohjeet');
});
```

# REST - Representational State Transfer
[REST](https://en.wikipedia.org/wiki/Representational_state_transfer)- tai RESTful-teknologian avulla mahdollistetaan tietojen vaihto palvelimen ja asiakkaan välillä. Tiedot voidaan koodata sopivaan muotoon, esimerkiksi tekstiksi, hypertekstiksi, json- tai XML-rakenteiksi. Tietojen vaihto tapahtuu pääasiassa HTTP-pyyntöjen avulla. Ne läheteään API-kutsuina. Tavallisesti palvelimeen rakennetaan reititys API-kutusille, esimerkiksi `http://www.huolto.fi/api`. Asiakasohjelmisto lähettää API-kutsun HTTP Get -pyyntönä esimerkiksi seuraavasti: `http://www.huolto.fi/api/vuosihuollot/12345` halutessaan vuosihuoltotiedot kohteesta 12345.

# Module
Web/REST-palvelin on laaja kokonaisuus. Ohjelmakoodia ei ole järkevää kirjoittaa yhteen tiedostoon. Koodi kirjoitetaan usein osina omiin tiedostoihinsa. Ne muodostavat omat modulinsa, joihin kirjoitettua koodia hyödynnetään `require()`-viittauksilla. Modulia ei kuitenkaan voi käyttää, ellei sitä tai sen sisältämiä koodirakenteita julkaista. Julkaiseminen tapahtuu `module.exports`-komennolla.
Seuraavassa esimerkissä on on tiedosto `errormessages.js`, jonka sisältämät funktiot julkaistaan muissa moduleissa käytettäväksi.
```javascript
// Julkaistaan funktiot 
module.exports = {
  // Funktio, jolla tuotetaan virheilmoitus väärästä käyttäjätunnuksesta
  missingUserMessage: function() {
    return "Käyttäjätunnusta ei löydy";
  },
  // Funktio, jolla tuotetaan virheilmoistus väärästä salasanasta
  wrongPWMessage: function() {
    return "Salasana virheellinen";
  }
}; // Julkaistavien tietojen loppu

```
Julkaistua funktiota voidaan tämän jälkeen käyttää toisessa modulissa, esim tiedostossa `main.js`.
```javascript
// Käytetään modulin errormessages.js julkaistuja funktioita
var errorMsg = require('./errormessages.js');
console.log(errorMsg.wrongPWMessage)
```
# Partial