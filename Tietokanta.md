# PostgreSQL
Harjoituksen tietokantana käytetään PostgreSQL v. 10 palvelimelle luotua tietokantaa. Tietokannan käsitemalli on luotu valmiiksi. Sen perusteella luodaan sovelluksen tietokanta. PostgreSQL-jakelun voi valita vapaasti. Eräs vaihtoehto on [EDB](https://www.enterprisedb.com/downloads/postgres-postgresql-downloads). Toisena vaihtoehtona voi käyttää 2ndQuadrant-jakelua. Sille ei ole suoraa lataussivua, mutta sen saa ladattua yhdessä Orange datamining -sovelluksen kanssa [täältä](https://www.2ndquadrant.com/en/resources/2uda/).

![](https://github.com/MikaVainio/Huoltotietokanta/blob/master/Docs/K%C3%A4sitemalli.PNG)
> :bulb: SQL Power Architect on ilmainen työkalu, jonka avulla voi luoda käsitemalleja ja SQL-skriptiejä taulujen luontiin. Sen voi ladata [täältä](http://software.sqlpower.ca/page/architect_download_os).

## Tietokannan taulut
Harjoituksen tietokannan taulujen avulla ylläpidetään huoltoteknikoiden (tech), asiakkaiden (client) ja huoltokohteiden (service target) tietoja. Huoltotyöt raportoidaan lisäämällä tietueita raporttitauluun (report). Huoltotöissä tarvittavat piirustukset ja ohjeet on tallennettu piirustukset-tauluun (blue print). Huoltoteknikot hakeva piirustuksia ja huolto-ohjeita pääasiassa lukemalla NFC-tunnisteita tai QR-koodeja tablet-tietokoneella tai älypuhelimella. Piirustukset ja ohjeet on tallennettu PDF-tiedostoina suoraan tietokantaan.
### Huoltoteknikko (tech)
Taulun perusavain tech_id on laskuri. Taulua päivitetään web-sivun avulla. Teknikon tietoina ovat etunimi, sukunimi ja henkilön valokuva.
### Asiakas (client) 
Asiakas-taulun perusavain client_id  on laskuri. Muina tietoina tallennetaan asiakkaan nimi ja osoitetiedot. Tietoja ylläpidetään web-sivun avulla.
### Huoltokohde (service target)
Huoltokohteen perusavain target_id on laskuri. Taulussa on viiteavain Asiakas-tauluun (client_id). Muina tietoina tauluun tallennetaan web-liittymästä huoltokohteen nimi (name), kuvaus (description), paikkatieto (latitude ja longitude).
### Piirustus (blue print)
Piirustustaulun perusavaimena (blue_print_id) on merkkijono. Se tallennetaan myös NFC-tunnisteeseen tai QR-koodiin, jonka lukemalla saadaan huoltokohteen eri osien ja komponenttien piirustukset. Nämä tunnisteet on kiinnitetty huoltokohteeseen, jolloin huototeknikko saa nopeasti ja näppäilemättä tarvitsemansa piirustukset tai huolto-ohjeet tablet-tietokoneeseen tai älypuhelimeensa. Muina tietoina on piirustuksen nimiö tai ohjeen nimi (name) sekä lyhyt sanallinen kuvaus (description). Varsinainen piirustus tai ohje on tallennettu tauluun PDF-tiedostona (drawing). Taulussa on lisäksi viiteavain Huoltokohde-tauluun (target_id).
### Huoltoraportti (report)
Taulun perusavaimena (report_id) on laskuri. Viiteavaimia on kaksi: Huoltokohde-tauluun (target_id) ja Huoltoteknikko-tauluun (tech_id). Huollosta raportoidaan selainsovelluksen kautta päivämäärä (date) ja sanallinen selostus huollosta (work_done). 
