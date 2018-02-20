# Huoltotietokanta wiki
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
# Kaksi tapaa kirjoittaa koodia