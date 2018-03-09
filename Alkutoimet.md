# Kehitysympäristön luominen
Koodin kirjoittamiseen tarvitaan sopiva editori, esimerkiksi [Atom](https://atom.io/) tai VisualStudio. Lisäksi tarvitaan versionhallintaan, dokumentointiin ja projektinhallintaan soveltuvat työkalut. Harjoituksessa näihin tehtäviin käytetään [Github Desktop](https://desktop.github.com/) -sovellusta.

> :bulb: Jos käytät koodin kirjoittamiseen Atom-editoria, asenna siihen `Linter`, `Linter-jscs` ja `Linter-jshint` Atom-paketit. Nämä auttavat hyvän ja luettavan koodin kirjoittamisessa. Linter huomauttaa koodivirheistä ja hinter ohjaa oikeaan koodinkirjoitustapaan. Esimerkeissä ja harjoituksissa käytetään pääasiassa ES6-spesifikaation mukaista kirjoitustapaa. Jos et halua, että hinter huomauttaa siitä, lisää projektihakemiston juureen tiedosto `.jshintrc`. Kirjoita siihen koodilohko (aaltosulkeet) ja niiden sisälle teksti `"esversion": 6`. Windows-laitteessa Linter saattaa ilmoittaa virheellisestä rivinvaihdosta ensimmäisellä rivillä. Ilmoitukset poistuvat, kun rivinvaihtotapa muutetaan (ikkunan oikeassa alareunassa) `CR LF` -> `LF`.

## HTTP-pyyntöjen testaaminen
HTTP-pyyntöjen lähettämiseen ja niihin saatujen vastausten lukemiseen voidaan käyttää [cURL](https://curl.haxx.se/)-sovellusta tai graafisella käyttöliittymällä varustettua [Postman](https://www.getpostman.com/apps)-ohjelmaa. Harjoituksessa käytetään Postman-sovellusta. Sen voi myös asentaa Chrome-laajennuksena.

# Pienen sovelluksen vaatimat alkutoimet
Ensin asennetaan Node.js kehittäjäyhteisön [lataussivulta](https://nodejs.org/en/). Asennuksen jälkeen otetaan käyttöön muut tarvittavat kirjastot NPM-pakettiehallinnan avulla. Node.js lisää NPM-pakettienhallinnan tietokoneeseen.

> :bulb: Huoltotietokannan harjoituksissa tarvittavat kirjastot ladataan suorittamalla komento `npm install` harjoituksen paikallisen kopion hakemistossa. Jos olet kopioinut harjoitukset esim. hakemistoon `C:\Users\Paavo\Documents\Huoltotietokanta`, suorita komento tässä hakemistossa. 

Seuraavaksi luodaan hakemisto sovellusta varten. Se kannattaa tehdä suoraan kehitysympäristössä, kuten Visual Studiossa tai Atom-editorissa. Hakemistoon luodaan sovellusta varten javascript-tiedosto, esim. `server.js`.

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
> :bulb: Kun `package.json`-tiedostoa muokataan tai luodaan `node_modules`-hakemisto sovelluksen kirjastoille, luodaan samalla tiedosto `package-lock.json`. Siinä on tarkemmin kuvattu kirjastojen väliset riippuvuussuhteet (node_modules-hakemiston rakenne).

Sovelluskehityksen aikana palvelinkoodiin tehdyt muutokset näkyvät välittömästi asiakassovelluksissa käyttämällä `nodemon` sovellusta. Se asennetaan seuraavasti: `npm install nodemon --save-dev`. Parametri `--save` lisää nodemon-sovelluksen riippuvuuksiin. `-dev`-parametrilla riippuvuus merkitään sovelluskehityksen aikana tarvittavaksi kirjastoksi. Komennon dokumentaatio löytyy [täältä](https://docs.npmjs.com/cli/install).

Komennon suorittaminen lisää `package.json`-tiedostoon riippuvuussuhteen ilmaisevan määrityksen:
```javascript
"devDependencies": {
    "nodemon": "^1.15.0"
  }
```

Sovelluskehittäjän kannattaa kuitenkin asentaa nodemon globaalisti, jolloin se on käytettävissä eri projekteissa. Globaali asennus tehdään komennolla `npm install nodemon -g`. Kehitteillä oleva sovellus käynnistetään komennolla `nodemon sovellus.js`. Kun sovellukseen liittyvä tiedosto tallennetaan, muutokset näkyvät asiakassovelluksessa, esim. selaimessa välittömästi. Sovelluksen uudelleenkäynnistäminen tapahtuu komennolla `rs`. Suorituksen voi pysäyttää näppäinyhdistelmällä `CTRL` `C`.

# Valmistelut suuremman sovelluksen rakentamiseksi
Express-kirjasto tarjoaa työkalun, jonka avulla voi helposti rakentaa suuremman sovelluksen vaatiman hakemistorakenteen. Työkalu on erittäin käyttökelpoinen dynaamisia web-sivuja käyttävän palvelimen luomisessa.
Komento `npm install express-generator -g` asentaa komentopohjaisen työkalun, jolla voidaan luoda tarpeelliset hakemistot ja ottaa Express-kirjastoja käyttöön.

Komennolla `express --view=ejs server` luodaan sovellus samaan hakemistoon, jossa komento annetaan. Komento luo sovelluksen hakemiston (server) siihen pääohjelman nimellä `app.js`. Se käyttää [näkymien](https://github.com/MikaVainio/Huoltotietokanta/wiki/Terminologia-ja-k%C3%A4sitteet#view-engine) luontiin EJS-kirjastoa.

Siirry seuraavaksi komennon luomaan hakemistoon komennolla `cd server`. Suorita seuraavaksi komento `npm install`.
Viimeistele asennus komennolla `set DEBUG=server:* & npm start`.

Sovellus käynnistyy ja kuuntelee TCP-porttia 3000. Sovelluksen toiminnan voi tarkistaa selaimella osoitteesta `//localhost:3000/`

