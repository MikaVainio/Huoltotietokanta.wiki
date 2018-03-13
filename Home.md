# Huoltotietokanta-harjoituksen wiki
Huoltotietokanta on Node.js-pohjainen web/[REST](https://github.com/MikaVainio/Huoltotietokanta/wiki/Terminologia-ja-k%C3%A4sitteet#rest---representational-state-transfer)-palvelin, jonka avulla voidaan käsitellä PostgreSQL-tietokantaan tallennettuja huoltotietoja ja huolto-ohjeita. Asiakasohjelmistoina toimivat Android-pohjaiset [NFC](https://nfc-forum.org/)-sovellukset ja web-selain.

![](https://github.com/MikaVainio/Huoltotietokanta/blob/master/Docs/VikiSnippets/Huoltoj%C3%A4rjestelm%C3%A4.png)

## Palvelimen arkkitehtuuri
Palvelin rakennetaan seuraavien ohjelmistojen ja kirjastojen avulla:
* [Node.js](https://nodejs.org/en/) - web/REST-palvelimen javascript-ajoympäristö
* [Express](https://expressjs.com/) - web-sovellusympäristö, jonka avulla toteutetaan useimmat [middleware](https://github.com/MikaVainio/Huoltotietokanta/wiki/Terminologia-ja-k%C3%A4sitteet#middleware)-toiminnot
* [Pg-promise](https://github.com/vitaly-t/pg-promise/wiki) - kirjasto PostgreSQL-tietokannan käyttöön
* [EJS](http://www.embeddedjs.com/) - kirjasto näkymien (dynaamisten web-sivujen) luomiseen ks. [view engine](https://github.com/MikaVainio/Huoltotietokanta/wiki/Terminologia-ja-k%C3%A4sitteet#view-engine) 

Node.js on Google Chrome V8 -moottoriin perustuva javascript ajoympäristö palvelimella suoritettavaa javascript-koodia varten. Siihen sisältyy oma pakettienhallintajärjestelmä `NPM`, jonka avulla asennetaan muut sovelluksen vaatimat kirjastot.

# Harjoituksen eteneminen
Harjoitus etenee vaiheittain yksinkertaisista perus HTTP-operaatioista monimutkaisempiin kokonaisuuksiin. Alussa harjoitellaan yksinkertaisen staattisia sivuja tarjoavan web-palvelimen rakentamista. Myöhemmin rakennetaan dynaamisia web-sivuja. Lopuksi luodaan palvelin, jonka sivujen sisältö luodaan tietokantaan tallennetuista tiedoista ja jota voidaan käyttää API-kutusujen avulla ilman selainta.

## Esimerkkikoodit
Palvelinsovelluksien esimerkkikoodit löytyvät javascript-tiedostoina repositoriosta. Harjoitukset on tallennettu omiin hakemistoihinsa. Kuhunkin harjoitukseen liitty `README.md`-tiedosto, jossa on kerrottu palvelimen toiminnasta ja harjoitukseen liittyvistä tehtävistä.

## Esitiedot
Harjoitusten tekeminen edellyttää perustietoja HTML-, Javascript- ja SQL-kielestä sekä CSS-tyylitiedostoista. Ne voi halutessaan kerrata esim. [W3Schools-sivustosta](https://www.w3schools.com/default.asp).

# Vanha ja uusi tapa kirjoittaa koodia
Ensimmäisiä kertoja javascipt-kieleen tutustuva ohjelmoija saattaa hämmästellä verkosta ladattujen esimerkkien kirjoitusasujen erilaisuutta. Tämä johtuu siitä, että kielen kirjoitustapaa on muutettu [ES6-spesifikaatiossa](https://github.com/MikaVainio/Huoltotietokanta/wiki/Terminologia-ja-k%C3%A4sitteet#es6). Siinä on pyritty yksinkertaistamaan koodin kirjoittamista. Seuraavassa koodikatkelmassa on kuvattu merkittävimpiä eroja.
```javascript
// Muuttujat

// Vanha tapa
var tech = 'Jakke Jäynä'

// Uusi tapa
const serviceTech = 'Jakke Jäynä' // Muuttujaa ei muuteta jälkeenpäin (vakio)
let serviceTime = 0 // Muuttujan arvoa muutetaan myöhemmin
// Merkkijonomuuttujan arvo voidaan sijoittaa `-merkkien sisälle,
// jolloin erikoimerkkejä (esim. ', ", \ tai /) ei tulkita
const textString = `it's a cold day and Jakke 'the lunatic' Jäynä is coding`

// Callback funktiot

// Vanha tapa
fs.readFile(__dirname + '/README.md', function (err, data) {
   if (err) return console.error(err);
   console.log(data.toString());
});

// Uusi tapa nuolifunktiota käyttäen
fs.readFile(__dirname + '/README.md', (err, data) => {
   if (err) return console.error(err);
   console.log(data.toString());
});
```
Edellisessä esimerkissä määriteltiin muuttuja `const`-määreellä. Sen arvoa ei voi muuttaa jälkikäteen, koska muuttuja on todellisuudessa vakio (constant). Jos muuttuja tai vakio on objekti, sen **ominaisuuksien** arvoja voi muuttaa (mutatointi).
```javascript
// Määritellään vakio serviceTech
const serviceTech = {name: 'Jakke Jäynä', id: 15};
// Muutetaan  ominaisuutta name (mutatoidaan oliota)
serviceTech.name = 'Jakke Hyväusko';
console.log(serviceTech);
```
> :bulb:  Älä yritä kirjoittaa liian hienoa koodia. Tee kaikesta niin yksinkertaista kuin mahdollista. Siirry käyttämään hienouksia, kuten callback-funktioita, vasta sitten, kun niille on todellista tarvetta.