# Projektin testaus

## Testauksen tavoite

Testauksen tavoitteena oli varmistaa, että Garmin Dashboard toimii suunnitellusti ja valmentaja pystyy tarkastelemaan asiakkaidensa hyvinvointi- ja harjoittelutietoja.

Testausta tehtiin projektin eri vaiheissa manuaalisesti. Muokkasimme ohjelmakoodia Visual Studio Codessa, käynnistimme sovelluksen ja tarkistimme muutosten toimivuuden selaimessa.

## Testausympäristö

- Käyttöjärjestelmä: Windows
- Kehitysympäristö: Visual Studio Code
- Palvelin: Node.js ja Express
- Tietokanta: SQLite
- Testausympäristö: paikallinen palvelin
- Sovelluksen osoite: http://127.0.0.1:3000
- Testidata: Garmin-älykellosta saatavat tiedot

## Suoritetut testit

| Testattava ominaisuus | Testaustapa | Odotettu tulos | Havaittu tulos |
|---|---|---|---|
| Sovelluksen käynnistäminen | Suoritetaan `node server.js`. | Palvelin käynnistyy ja sivusto avautuu. | Hyväksytty kehitysympäristössä. |
| Asiakkaan lisääminen | Syötetään asiakkaan nimi ja Garmin API -avain. | Asiakas lisätään sovellukseen. | Hyväksytty toimivalla API-avaimella. |
| Askelmäärät | Synkronoidaan Garmin-tiedot. | Askelmäärät näkyvät sivustolla. | Hyväksytty. |
| Leposyke | Haetaan Garminin syketiedot. | Leposyke näkyy sivustolla. | Hyväksytty. |
| Kalorit | Haetaan Garminin kaloritiedot. | Kalorit näkyvät sivustolla. | Hyväksytty. |
| Harjoitushistoria | Haetaan Garminiin tallennetut harjoitukset. | Harjoitukset näkyvät käyttöliittymässä. | Hyväksytty. |
| Painohistoria | Haetaan Garminiin tallennetut painotiedot. | Painon kehitys näkyy kuvaajassa. | Hyväksytty. |
| Kuvaajat ja aikavälit | Vaihdetaan tarkasteltavaa aikaväliä. | Kuvaajat päivittyvät valitun aikavälin mukaisesti. | Hyväksytty. |
| Automaattinen tietojen lataaminen | Avataan sivusto ja odotetaan synkronoinnin valmistumista. | Tiedot näkyvät ilman sivun manuaalista päivittämistä. | Hyväksytty korjauksen jälkeen. |
| Toisen käyttäjän API-avain | Kokeillaan toisen henkilön Garmin API -avainta. | Asiakkaan tiedot voidaan hakea. | Hyväksytty korjauksen jälkeen. |
| Käynnistäminen GitHubista ladatusta ZIP-tiedostosta | Puretaan tiedostot uuteen kansioon ja suoritetaan `node server.js`. | Sovellus käynnistyy uudessa kansiossa. | Aluksi epäonnistui puuttuvien riippuvuuksien vuoksi. Automaattinen asennus lisättiin, mutta korjatun version uusintatesti on vielä vahvistettava. |

## Testauksessa havaitut ongelmat ja korjaukset

### Garmin-tietojen lataaminen

Sivusto piti aluksi päivittää useita kertoja, jotta kaikki Garmin-tiedot näkyivät. Ongelma korjattiin muuttamalla tietojen latausjärjestystä ja lisäämällä synkronoinnin tilan automaattinen tarkistaminen.

Korjauksen jälkeen tiedot latautuivat ilman useita manuaalisia sivun päivityksiä.

### Puuttuvat ohjelmistokirjastot

GitHubista ladattu sovellus ei aluksi käynnistynyt uudessa kansiossa, koska tarvittavia kirjastoja ei ollut asennettu.

Palvelinkoodiin lisättiin automaattinen riippuvuuksien tarkistus ja asennus. Ratkaisun tarkoituksena on helpottaa sovelluksen käynnistämistä uudessa ympäristössä.

### Garmin API -avaimen toimivuus

Toisen henkilön API-avaimella tehdyssä kokeilussa Garmin palautti 401-virheen. Tämä osoitti, ettei kaikkien käyttäjien tietojen hakemista voitu varmistaa käytetyllä API-ratkaisulla.

## Sovelluksen rajoitukset

- Sovellus toimii paikallisesti eikä sitä ole julkaistu verkkoon.
- Käyttäjän tietokoneelle pitää olla asennettuna Node.js ja npm.
- Garmin-tietojen hakeminen edellyttää internetyhteyttä ja toimivaa API-avainta.
- Garmin API:n käyttöoikeudet voivat rajoittaa tietojen hakemista eri käyttäjiltä.
- Puuttuvia mittaustietoja ei voida näyttää, jos niitä ei ole tallennettu Garminiin.
- Sovelluksessa ei ole erillistä käyttäjien kirjautumisjärjestelmää.
- Testaus on ollut manuaalista, eikä projektiin ole toteutettu automaattista testisarjaa.

## Testauksen yhteenveto

Sovelluksen keskeisiä ominaisuuksia testattiin käytännössä projektin kehittämisen aikana. Havaittuja ongelmia korjattiin vaiheittain ja korjauksia testattiin selaimessa.

Jatkokehityksessä testaus kannattaisi dokumentoida jo projektin aikana ja lisätä automaattisia testejä sovelluksen luotettavuuden parantamiseksi.
