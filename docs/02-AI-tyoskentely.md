# Tekoälyn hyödyntäminen projektissa

## Käytetty tekoäly

Hyödynsimme projektissa ChatGPT:n ilmaista ja maksullista versiota. Käytimme tekoälyä ohjelmakoodin suunnitteluun, tuottamiseen, muokkaamiseen, virheiden korjaamiseen ja dokumentointiin.

## Alkuprompt

"Meillä on projekti missä valmentaja pystyy seuraamaan asiakkaan päivittäisiä askeleita, kalorin kulutusta ja unta asiakkaan oman Garmin älykellon avulla. Miten meidän kannattaisi aloittaa kun meillä on jo Garmin personal API key tiedossa."

Tavoitteena oli toteuttaa valmentajalle verkkosovellus, joka hakee Garmin API -avaimen avulla asiakkaiden hyvinvointi- ja harjoittelutietoja ja esittää ne selkeässä käyttöliittymässä.

## Jatkuva AI-työskentely

Hyödynsimme tekoälyä koko projektin ajan. Aloitimme yksinkertaisesta sovelluksesta, joka haki Garminista käyttäjän askelmäärät. Tämän jälkeen kehitimme sovellusta vaiheittain.

Tekoälyä hyödynnettiin seuraavissa työvaiheissa:

- Garmin API -yhteyden toteuttaminen.
- Askelmäärien, leposykkeen, kalorien ja harjoitushistorian hakeminen.
- Useiden asiakkaiden lisääminen ja hallinta.
- SQLite-tietokannan käyttöönotto.
- Graafisten kuvaajien ja aikavälien toteuttaminen.
- Automaattisen synkronoinnin toteuttaminen.
- Sovelluksen käynnistämisen helpottaminen.

Teimme muutokset Visual Studio Codessa ja testasimme sovelluksen toimintaa selaimessa. Jos tekoälyn ehdottama ratkaisu ei toiminut, kerroimme tekoälylle havaitusta ongelmasta ja pyysimme korjattua versiota. Emme hyväksyneet tekoälyn tuottamaa koodia automaattisesti, vaan tarkistimme sen toimivuutta käytännössä.

## AI-tuotoksen tarkistushavainto

### Ongelma: Garmin-tietojen latautuminen

Tekoälyn tuottamaa koodia testattaessa havaitsimme, etteivät kaikki Garmin-tiedot näkyneet sivustolla ensimmäisellä latauskerralla. Sivusto piti päivittää useita kertoja, jotta kaikki tiedot tulivat näkyviin.

Kerroimme ongelmasta ChatGPT:lle ja pyysimme muuttamaan tietojen lataamista. Korjatussa versiossa sovellus hakee ensin painotiedot ja harjoitushistorian, minkä jälkeen haetaan askelmäärät, leposyke ja kalorit. Käyttöliittymään lisättiin myös synkronoinnin etenemisen automaattinen tarkistaminen.

Testasimme korjattua versiota selaimessa ja totesimme, että tiedot latautuivat ilman useita manuaalisia sivun päivityksiä.

Hyväksyimme korjatun ratkaisun, koska se paransi sovelluksen käytettävyyttä ja vähensi käyttäjän tarvitsemaa manuaalista työtä.

### Ongelma: Sovelluksen käynnistäminen uudessa kansiossa

Testasimme projektin käynnistämistä lataamalla sen GitHubista ZIP-tiedostona uuteen kansioon. Sovellus ei käynnistynyt, koska tarvittavia Node.js-kirjastoja ei ollut asennettu. Virheilmoitus oli `Cannot find module 'dotenv'`.

Tekoälyn avulla kehitimme ratkaisun, jossa sovellus tarkistaa tarvittavien kirjastojen olemassaolon ja asentaa puuttuvat riippuvuudet automaattisesti käynnistyksen yhteydessä.

Ratkaisun tavoitteena oli helpottaa sovelluksen käyttöönottoa siten, että käyttäjän tarvitsee suorittaa vain komento `node server.js`, kun Node.js ja npm ovat valmiiksi asennettuina.

## Tekoälyn käytön arviointi

Tekoäly nopeutti projektin toteuttamista ja auttoi erityisesti sellaisissa ohjelmointiin liittyvissä asioissa, joista meillä ei ollut aikaisempaa kokemusta. Tekoäly teki kuitenkin myös virheitä, minkä vuoksi koodin testaaminen ja ongelmien selvittäminen olivat tärkeä osa työskentelyämme.

Vastasimme itse sovelluksen ominaisuuksien valinnasta, testaamisesta ja lopullisten ratkaisujen hyväksymisestä.
