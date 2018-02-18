# Huoltotietokanta wiki
Huoltotietokanta on Node.js-pohjainen web/REST-palvelin, jonka avulla voidaan käsitellä PostgreSQL-tietokantaan tallennettuja huoltotietoja ja huolto-ohjeita. Asiakasohjelmistoina toimivat Android-pohjaiset NFC-sovellukset ja web-selain.

## Palvelimen arkkitehtuuri
Palvelin on rakennettu seuraavien ohjelmistojen ja kirjastojen avulla:
* Node.js 
* Express
* Express body-parser

Node.js on Google Chrome V8 -moottoriin perustuva javascript ajoympäristö palvelimella suoritettavaa javascript-koodia varten. Siihen sisältyy oma pakettienhallintajärjestelmä `NPM`, jonka avulla asennetaan muut sovelluksen vaatimat kirjastot.
## Alkutoimet
Ensin asennetaan [Node.js](https://nodejs.org/en/). Asennuksen jälkeen asennetaan muut tarvittavat kirjastot NPM-pakettiehallinnan avulla. Node.js lisää NPM-pakettienhallinnan tietokoneeseen.
Sovelluksen vaatimat kirjastot (riippuvuudet) määritellään `package.json` tiedostoon. Se luodaan komennolla `npm init`
Sovelluskehityksen aikana palvelimelle tehdyt muutokset näkyvät välittömästi asiakassovelluksissa käyttämällä `nodemon` sovellusta. Se asennetaan seuraavasti: `npm install nodemon --save-dev`. Parametri `--save` lisää nodemon-sovelluksen riippuvuuksiin. `-dev`-parametrilla riippuvuus merkitään sovelluskehityksen aikana tarvittavaksi kirjastoksi.