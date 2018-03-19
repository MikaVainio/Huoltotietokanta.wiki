# Javascript
Ohjelmointikieli, joka on alunperin suunniteltu selainten ohjelmointikieleksi. Se soveltuu sekä funktionaaliseen ohjelmointiin että olio-ohjelmointiin. Kielen ensisijaisena tarkoituksena on ollut reagoida käyttäjän tekemiin toimintoihin, kuten hiiren painamiseen web-sivun elementin päällä. Lisäksi sen avulla on ollut mahdollista siirtää suuri osa web-sovelluksen koodista asiakaslaitteen suoritettavaksi. 
Javascript vaatii tulkin, joka sisältyy kaikkiin nykyaikaisiin selaimiin.

# JSON
Javascipt Object Notation on tietorakenne, jonka avulla javascipt-objektin tiedot voidaan lähettää tekstimuodossa palvelimen ja asiakkaan välillä ja tarvittaessa muuttaa takaisin objekteiksi. W3Schools-sivustossa voi tehdä [harjoituksia](https://www.w3schools.com/js/js_json_intro.asp), joiden avulla oppii nopeasti JSON:n käytön.
```javascript
// Ludoaan javascipt-olio
const jsObject = { id:12345, tech:'Jakke Jäynä' }; // huom. puolilainausmerkit
// Luodaan javascipt-oliosta JSON-olio
const asJson = JSON.stringify(jsObject);
console.log('JSON näyttää tältä: ' + asJson); // JSON-käyttää lainausmerkkejä
// Javascipt-olion luonti JSON-oliosta
const asJsObject = JSON.parse(asJson);
// Tutkitaan olion ominaisuuksia
console.log('Takaisin js-objektiksi; id-ominaisuus on ' + asJsObject.id +
' ja tech-ominaisuus on ' + asJsObject.tech);
```
# jQuery
Javascript-kirjasto, jonka avulla voidaan nopeuttaa sovelluskehitystä. Kirjaston funktioilla voidaan muokata HTML-dokumenttien rakennetta ja sisältöä. Se sovelultuu myös CSS-määritysten muokkaamiseen, tietojen vaihtoon selaimen ja palvelimen välillä XML-muodossa (AJAX). [W3Schools:n jQuery](https://www.w3schools.com/jquery/default.asp)-sivuilla voi opiskella perusteet.
# AJAX
Asynchronous JavaScript And XML on menetelmä, jossa tiedonsiirto asiakkaan ja palvelimen välillä tapahtuu XML-muodossa. Se tarjoaa paremmat mahdollisuudet monimutkaisten tietorakenteiden määrittelemiseen ja tietotyyppien kuvaamiseen. AJAX-menetelmää voi opiskella [W3Schools:n AJAX-sivuilla](https://www.w3schools.com/js/js_ajax_intro.asp).
## XML
Extensible Markup Language on esitystapa, jonka avulla voidaan kuvata rakenteista tietoa. 
```xml
<?xml version="1.0" encoding="UTF-8"?>
<history> <!-- XML-tiedoston juurielementti -->
  <service date="12/11/2017"> <!-- päiväys attribuuttina -->
    <tech>Jakke Jäynä</tech> <!-- Huoltajan nimi elementtinä -->
    <client>Mähönen Oy</client>
  </service>
  <service date="05/01/2018">
    <tech>Jakke Jäynä</tech>
    <client>Mähönen Oy</client>
  </service>
</history>
```
Elementtien tietotyypit ja niiden arvoja koskevat lisämääritykset voidaan kuvata erillisessä xsd-päätteisessä schema-tiedostossa:
```xml
<xs:element name="service">

<xs:complexType>
  <xs:sequence>
    <xs:element name="tech" type="xs:string"/>
    <xs:element name="client" type="xs:string"/>
  </xs:sequence>
</xs:complexType>

</xs:element>
```
# ES6
ECMAScript version 6 on European Computer Manufacturers Association -järjestön standardi, joka määrittelee javascript-koodin ominaisuudet ja syntaksin. Merkittävimmät erot aikaisempiin versioihin liittyvät muuttujien määrittelyyn ja uuteen tapaan määritellä callback-funktioita ns. nuolifunktion (arrow function) avulla. ES6:n koodinkirjoitustavan ja vanhempien versioiden kirjoitustavan erot kannattaa opetella tunnistamaan. Vanha koodi toimii kuitenkin edelleen, koska javascript-versiot ova aina alaspäin yhteensopivia.
> ES6 on vuodelta 2015. Tämän jälkeen versionumeroina on ryhdytty käyttämään vuosilukuja. Viimeisin versio on ES2017.

# Node
Node.js on selaimen ulkopuolella toimiva javascript-tulkki. Sen avulla voi luoda javasciptiin, HTML-kieleen ja CSS-tyylitiedostoihin perustuvia työpöytäsovelluksia. Node.js:n pääasiallinen käyttötarkoitus on kuitenkin toimia palvelinohjelmistojen javascript-tulkkina. Siihen liittyy laaja ekosysteemi, joka tarjoaa erilaisia kirjastoja ja työkaluja web-teknologioihin perustuvien palveluiden ohjelmointiin.

# MVC framework
Sovellusta luodaan kolmessa tasossa:
* Model (malli) - yhteydet tietovarastoihin (tietokantoihin) ja niiden vaatimat tietorakenteet
* View (näkymä) - sovelluksen käyttäjän näkymät tietoihin, esim. www-sivut
* Controller (ohjain) - reagointi käyttäjän pyyntöihin ja tiedonsiirto mallin ja näkymän välillä

![](https://github.com/MikaVainio/Huoltotietokanta/blob/master/Docs/ModelViewController.png)

# Event loop
Perinteiseen ohjelmointiin, esim. C-kieliin (C, C++ ja C#) tottuneelle Node.js-ohjelmointi tuntuu aluksi vieraalta. Ohjelmaa tehtäessä ei luoda varsinaista pääohjelmaa ja siihen liittyvää ikuista silmukkaa. Node.js on tapahtumapohjainen kieli. Siinä on ohjelmoijalle näkymätön silmukka Event loop, joka reagoi erilaisiin tapahtumiin, kuten HTTP-protokollalla verkon kautta palvelimelle lähetettyihin latauspyyntöihin. Ohjelmoijan tehtävänä onkin vain luoda koodia, jossa kerrotaan, miten näihin tapahtumiin reagoidaan. 
Sovelluskehittäjä voi halutessaan myös luoda itse omia tapahtumia. Helppoja harjoituksia löytyy [W3Schools-sivustosta](https://www.w3schools.com/nodejs/nodejs_events.asp)

# HTTP protocol
Hyper Text Transfer Protocol määrittelee selaimen ja web-palvelimen välisen liikenteen muodon. Selain lähettää palvelimelle erilaisia pyyntöjä (request), joista tärkeimmät ovat:
* Get - sivun tai tietojen latauspyyntö asiakassovellukseen
* Post - lomakkeen tai tietojen lähetyspyyntö palvelinsovellukselle
* Put - tietojen päivityspyyntö palvelinsovellukselle
* Delete - tietojen poistopyyntö palvelinsovellukselle

Palvelin vastaa (response) pyyntöihin lähettämällä web-sivun tai tiedot asiakassovellukselle. Mikäli pyyntö on virheellinen, asiakassovellukselle lähetetään virheilmoitus (virhekoodi ja mahdollisesti sivu, jossa kerrotaan virhe käyttäjälle ymmärrettävässä muodossa.

HTTP-protokollan määrittelydokumentaatio löytyy [täältä](https://tools.ietf.org/html/rfc2616)

Node.js-pohjainen palvelin saadaan reagoimaan pyyntöön esimerkiksi seuraavan koodinkatkelman mukaisesti:

```javascript
const server = http.createServer((request, response) => {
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
Perinteiset web-palvelimet luovat säikeen (thread) jokaiselle pyynnölle. Jos käyttäjiä on paljon, se saattaa johtaa palvelimen resurssien loppumiseen. Node.js käyttää yhtä säiettä. Ohjelmoija joutuu huolehtimaan siitä, että  I/O-toiminnoissa käytetään sopivia rutiineja, jotka eivät jää odottamaan tehtävän valmistumista, vaan ohjelman suoritus jatkuu ohjelmakoodin seuraavasta vaiheesta. Node.js-sovelluksessa ohjelmoijan ei tarvitse huolehtia säikeistyksestä.

Sovelluksenkehittäjän on kuitenkin rakennettava sovellus siten, että I/O-operaatioiden valmistumista tai monimutkaiseten funktioiden suorituksen päättymistä ei tarvitse jäädä odottamaan, vaan koodin suoritus voi jatkua. Tähän käytetään asynkronisia I/O-operaatioita, callback-funktioita tai promise-mekanismia.
## Callback function
Perustekniikkana pääsäikeen keskeytymättömän suorituksen varmistamiseen käytetään callback-funktioita. Ne ovat funktioita, jotka voidaan antaa toisen funktion parametreiksi. Ne mahdollistava asynkronisen koodin suorittamisen. Seuraavassa koodikatkelmassa on esimerkki callback-funktiosta:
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
> :bulb: ES2017-spesifikaation mukaisessa javascript-koodissa ohjelmoija voi luoda omia asynkronisia funktioita. Yksinkertainen esimerkki löytyy [täältä](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Statements/async_function).

## Promise
Monimutkaisessa sovelluksessa saatta olla useita kymmeniä callback-funtioita, joista osa on sisäkkäisiä. Koodista tulee vaikeasti luettavaa ja muutosten tekeminen saattaa muuttua painajaiseksi. Tällaisesta ohjelmasta käytetään yleisesti termiä callback hell. Uusimmissa javascript-ohjelmissa on käytetty promise-objektia liiallisten callback-funktioiden välttämiseksi. Seuraavassa koodikatkelmassa on esimerkki:

```javascript
// Luodaan promise-objekti
const promise = new Promise((resolve, reject) => {
// Tehdään jotain aikaavievää...
// Tutkitaan onnistuiko tehtävä
if (success) {
  resolve(value); // Palautetaan arvo
  }
else {
  reject(error); // Annetaan virheilmoitus
  }
});

// Käytetään promise-objektia
promise.then(result => console.log('Tulokseksi saatiin ${result}'));

```

# Routing
Web-sovelluksessa tarvitaan polut www-sivuihin tai API-kutsujen URL-osoitteisiin. Näitä kutsutaan Node.js ympäristössä reiteiksi (route). Kun käyttäjä kirjoittaa selaimen osoiteriville osoitteen tai asiakassovellus lähettää pyynnön johonkin URL-osoiteeseen, palvelimen on annettava siihen liittyvän sivu tai dynaaminen sisältö.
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
Web/REST-palvelin on laaja kokonaisuus. Ohjelmakoodia ei ole järkevää kirjoittaa yhteen tiedostoon. Koodin erilaiset toiminnalliset osat kirjoitetaan usein omiin tiedostoihinsa. Ne toimivat moduleina, joihin kirjoitettua koodia hyödynnetään `require()`-viittauksilla. Modulia ei kuitenkaan voi käyttää, ellei sitä tai sen sisältämiä koodirakenteita julkaista. Julkaiseminen tapahtuu `module.exports`-komennolla.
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
Julkaistua funktiota voidaan tämän jälkeen käyttää toisessa modulissa, esim tiedostossa `main.js`. Node.js-ekosysteemiin kuuluvat valmiit kirjastot asennetaan `npm`-ohjelmalla ja niihin liittyvät riippuvuudet merkitään `package.json`-tiedostoon. Kirjastoja käytettäessä polkua ei merkitä. Omia moduleita käytettäessä polku on kirjoitettava tiedoston nimen eteen. Jos modulit ovat samassa hakemistossa, poluksi merkitään `./`.
```javascript
// Käytetään modulin errormessages.js julkaistuja funktioita
var errorMsg = require('./errormessages.js');
console.log(errorMsg.wrongPWMessage)
```
# View Engine
Selainkäytössä tarvitaan näkymiä tai dynaamisia web-sivuja, jotka näyttävät tietokantapalvelimelta saadut tiedot käyttäjälle. Näkymiä voidaan käyttää myös asiakassovelluksen lähettämien tietojen näyttämiseen käyttäjälle. Node.js-ekosysteemissä voidaan käyttää useita eri kirjastoja näkymien luomiseen ja hallintaan.
Dynaaminen sisältö luodaan muuttujien avulla. Seuraavassa esimerkissä on katkelma tiedostosta `welcome.ejs`. Se on ejs-pätteellä tallennettu html-dokumentti, johon on sijoitettu objektimuuttujan avulla käyttäjätunnus ja työmaaid:
```html
<p> Tervetuloa huoltojärjestelmään <%=data.username%> </p>
<p> Seuraavan huoltokohteen ID on <%=data.id%> </p>
```
Sivulle sijoitettujen muuttujien arvot määritellään sivua muodostettaessa seuraavan koodikatkelman mukaisesti:
```javascript
// Määritellään EJS View Engine
server.set('view engine', 'ejs');
// Määritellään Welcome URL:n toiminnoksi dynaamisen näkymän lähetys
server.get('/Welcome', (request, response) => {
  var dynamicData = {username:'Admin', id: 123};
  response.render('welcome', {data: dynamicData});
});
```
Express-sovelluksessa luodaan Views-hakemisto, johon .ejs-näkymätiedostot tallennetaan. Sen polkua ei anneta `render`-komennossa.
## Partial
Sivuilla on usein toistuvia osia, kuten navigointiin tarvittava valikko. Sitä ei kannata kirjoittaa jokaiseen näkymään erikseen, vaan se voidaan tallentaa omana tiedostonaan Views-hakemistoon ja viitata tähän tiedostoon näkymässä.
```html
<% include /menus/mainmenu %>
```
