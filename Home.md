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

# Vanha ja uusi tapa kirjoittaa koodia
Ensimmäisiä kertoja javascipt-kieleen tutustuva ohjelmoija saattaa hämmästellä verkosta ladattujen esimerkkien kirjoitusasujen erilaisuutta. Tämä johtuu siitä, että kielen kirjoitustapaa on muutettu E
