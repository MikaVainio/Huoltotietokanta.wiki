# Huoltotietokanta-harjoituksen wiki
Huoltotietokanta on Node.js-pohjainen web/[REST](https://github.com/MikaVainio/Huoltotietokanta/wiki/Terminologia-ja-k%C3%A4sitteet#rest---representational-state-transfer)-palvelin, jonka avulla voidaan käsitellä PostgreSQL-tietokantaan tallennettuja huoltotietoja ja huolto-ohjeita. Asiakasohjelmistoina toimivat Android-pohjaiset [NFC](https://nfc-forum.org/)-sovellukset ja web-selain.

![](https://github.com/MikaVainio/Huoltotietokanta/blob/master/Docs/Huoltoj%C3%A4rjestelm%C3%A4.png)

## Palvelimen arkkitehtuuri
Palvelin rakennetaan seuraavien ohjelmistojen ja kirjastojen avulla:
* [Node.js](https://nodejs.org/en/) - web/REST-palvelimen javascript-ajoympäristö
* [Express](https://expressjs.com/) - web-sovellusympäristö, jonka avulla toteutetaan useimmat [middleware](https://github.com/MikaVainio/Huoltotietokanta/wiki/Terminologia-ja-k%C3%A4sitteet#middleware)-toiminnot
* [Pg-promise](https://github.com/vitaly-t/pg-promise/wiki) - kirjasto PostgreSQL-tietokannan käyttöön
* [EJS](http://www.embeddedjs.com/) - kirjasto näkymien (dynaamisten web-sivujen) luomiseen ks. [view engine](https://github.com/MikaVainio/Huoltotietokanta/wiki/Terminologia-ja-k%C3%A4sitteet#view-engine) 

Node.js on Google Chrome V8 -moottoriin perustuva javascript ajoympäristö palvelimella suoritettavaa javascript-koodia varten. Siihen sisältyy oma pakettienhallintajärjestelmä `NPM`, jonka avulla asennetaan muut sovelluksen vaatimat kirjastot.
## Alkutoimet
Ensin asennetaan Node.js kehittäjäyhteisön [lataussivulta](https://nodejs.org/en/). Asennuksen jälkeen otetaan käyttöön muut tarvittavat kirjastot NPM-pakettiehallinnan avulla. Node.js lisää NPM-pakettienhallinnan tietokoneeseen.

Seuraavaksi luodaan hakemisto sovellusta varten. Se kannattaa tehdä suoraan kehitysympäristössä, kuten Visual Studiossa tai Atom-editorissa. Hakemistoon luodaan sovellusta varten javascript.tiedosto, esim. `server.js`.

Sovelluksen vaatimat kirjastot (riippuvuudet) määritellään `package.json` tiedostoon. Se luodaan komentokehotteesta tai kehitysympäristön terminaali-ikkunasta komennolla `npm init` Komento kysyy käyttäjältä sovellusta koskevat perustiedot. Komennon tarkempi dokumentaatio löytyy [täältä](https://docs.npmjs.com/cli/init).

Komennon suorittamisen jälkeen projektin hakemistoon syntyvä riippuvuustiedosto näyttää seuraavalta:

```javascript
{
  "name": "huoltotietokanta",
  "version": "1.0.0",
  "description": "Web/REST-palvelin huoltotietojen hallintaan",
  "main": "server.js",
  "scripts": {
    "test": "echo \"Error: no test specified\" && exit 1",
    "start": "node server.js"
  },
  "repository": {
    "type": "git",
    "url": "git+https://github.com/MikaVainio/Huoltotietokanta.git"
  },
  "keywords": [
    "Node.js",
    "REST"
  ],
  "author": "Mika Vainio",
  "license": "ISC",
  "bugs": {
    "url": "https://github.com/MikaVainio/Huoltotietokanta/issues"
  },
  "homepage": "https://github.com/MikaVainio/Huoltotietokanta#readme"
}
```
 
Sovelluskehityksen aikana palvelinkoodiin tehdyt muutokset näkyvät välittömästi asiakassovelluksissa käyttämällä `nodemon` sovellusta. Se asennetaan seuraavasti: `npm install nodemon --save-dev`. Parametri `--save` lisää nodemon-sovelluksen riippuvuuksiin. `-dev`-parametrilla riippuvuus merkitään sovelluskehityksen aikana tarvittavaksi kirjastoksi. Komennon dokumentaatio löytyy [täältä](https://docs.npmjs.com/cli/install).

Komennon suorittaminen lisää `package.json`-tiedostoon riippuvuussuhteen ilmaisevan määrityksen:
```javascript
"devDependencies": {
    "nodemon": "^1.15.0"
  }
```

Sovelluskehittäjän kannattaa kuitenkin asentaa nodemon globaalisti, jolloin se on käytettävissä eri projekteissa. Globaali asennus tehdään komennolla `npm install nodemon -g`. Kehitteillä oleva sovellus käynnistetään komennolla `nodemon sovellus.js`. Kun sovellukseen liittyvä tiedosto tallennetaan, muutokset näkyvät asiakassovelluksessa, esim. selaimessa välittömästi. Sovelluksen uudelleenkäynnistäminen tapahtuu komennolla `rs`. Suorituksen voi pysäyttää näppäinyhdistelmällä `CTRL` `C`.

### Valmistelut suuremman sovelluksen rakentamiseksi
Express-kirjasto tarjoaa työkalun, jonka avulla voi helposti rakentaa suuremman sovelluksen vaatiman hakemistorakenteen. Työkalu on erittäin käyttökelpoinen dynaamisia web-sivuja käyttävän palvelimen luomisessa.
Komento `npm install express-generator -g` asentaa komentopohjaisen työkalun, jolla voidaan luoda tarpeelliset hakemistot ja ottaa Express-kirjastoja käyttöön.

Komennolla `express --view=ejs server` luodaan sovellus samaan hakemistoon, jossa komento annetaan. Komento luo sovelluksen hakemiston (server) siihen pääohjelman nimellä `app.js`. Siirry hakemistoon komennolla `cd server`. Suorita seuraavaksi komento `npm install`.
Viimeistele asennus komennolla `set DEBUG=server:* & npm start`.

Sovellus käynnistyy ja kuuntelee TCP-porttia 3000. Sovelluksen toiminnan voi tarkistaa selaimella osoitteesta `//localhost:3000/`


# Kaksi tapaa kirjoittaa koodia