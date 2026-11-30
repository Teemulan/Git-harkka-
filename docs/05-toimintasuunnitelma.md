# Toimintasuunnitelma

## Osallistujat ja kunkin osuus

- **Teemu Anttila (Teemulan):** Vastaa 2. kehityskohteen toteutuksesta ja osallistuu 1. kehityskohteen toteutukseen.
- **Arttu Keränen (Arttu-k):** Vastaa 3. kehityskohteen toteutuksesta ja osallistuu 1. kehityskohteen toteutukseen.

## Palautteen analyysi ja kehityskohteiden tärkeysjärjestys

Palautteessa nousi esille kolme keskeistä kehitysideaa: Garmin-kellosta saatavan datan tarkentaminen, asiakkaan kehityksen automaattinen yhteenveto sekä dashboardin julkaiseminen verkkoon.

Kehityskohteet asetetaan seuraavaan tärkeysjärjestykseen:

1. Tarkemman datan lisääminen ja eri mittaustulosten vertailu.
2. Automaattisen viikko- ja kuukausiyhteenvedon toteuttaminen.
3. Dashboardin julkaiseminen verkkoon.

Ensimmäiset kaksi kehityskohdetta parantavat suoraan sovelluksen hyödyllisyyttä valmentajan näkökulmasta. Verkkoon julkaiseminen puolestaan helpottaa sovelluksen käyttöä ja mahdollistaa tietojen tarkastelun eri sijainneista.

## Toimenpiteet

| Havainto ja merkitys | Toimenpide ja järjestys | Vastuu ja työmäärä | Onnistumiskriteeri ja tarkistustapa |
|---|---|---|---|
| **1.** Dashboardiin kaivattiin tarkempaa Garmin-dataa ja eri mittaustulosten välisiä korrelaatioita. Tämä auttaa valmentajaa seuraamaan asiakkaan hyvinvointia kokonaisvaltaisemmin. | 1. Selvitetään Garmin API:n tarjoamat lisätiedot. 2. Lisätään uusia mittareita, kuten unen laatua ja aktiivisuustietoja. 3. Toteutetaan mittaustulosten vertailua kuvaavia kaavioita. | **Vastuu:** Teemu Anttila ja Arttu Keränen. **Työmäärä:** 8–12 tuntia. | Uudet mittaustiedot näkyvät oikein dashboardissa. Kaavioiden tuloksia verrataan alkuperäiseen dataan. |
| **2.** Palautteessa ehdotettiin automaattista viikko- tai kuukausiyhteenvetoa asiakkaan kehityksestä. Tämä säästäisi valmentajan aikaa ja helpottaisi muutosten havaitsemista. | 1. Kerätään mittaustiedot valitulta aikaväliltä. 2. Lasketaan keskiarvoja ja tunnistetaan muutoksia. 3. Esitetään yhteenveto dashboardissa. 4. Lisätään viikko- ja kuukausinäkymät. | **Vastuu:** Teemu Anttila. **Työmäärä:** 5–10 tuntia. | Yhteenveto muodostuu oikein valitulta aikaväliltä. Laskettuja keskiarvoja ja muutoksia verrataan alkuperäisiin mittaustietoihin. |
| **3.** Dashboard toimii tällä hetkellä paikallisesti. Verkkoon julkaiseminen mahdollistaisi valmentajalle tietojen tarkastelun sijainnista riippumatta. | 1. Valitaan sopiva pilvipalvelu. 2. Siirretään Node.js-palvelin ja käyttöliittymä pilvipalveluun. 3. Määritetään ympäristömuuttujat ja API-avaimet turvallisesti. 4. Varmistetaan tietoturva ja käyttäjien tunnistautuminen. | **Vastuu:** Arttu Keränen. **Työmäärä:** 5–10 tuntia. | Sovellus toimii verkon kautta eri laitteilla. Testataan kirjautuminen sekä Garmin-datan hakeminen ja näyttäminen julkaistussa versiossa. |c
