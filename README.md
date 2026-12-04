# Dokumentaatio

**Ryhmän nimi:** Sopivasti Satunnaiset

**Jäsenet:**
- Jaakko Eloranta
- Thu Dinh
- Antti Lehtonen
- Jere Ahonen
- Zwe Lin

## Johdanto
### Projektin tausta
TicketGuru on lipunmyyntijärjestelmä, joka suunnitellaan lipputoimiston käyttöön. Järjestelmän tarkoituksena on mahdollistaa tapahtumien hallinta sekä lippujen myynti ja tulostaminen lipunmyyntipisteessä. Järjestelmän avulla lipunmyyjä voi myydä asiakkaille lippuja eri tapahtumiin ja tulostaa ne asiakkaalle. 

Järjestelmän toinen keskeinen käyttötarkoitus on lippujen hallinta tapahtumien yhteydessä. Ennakkomyynnin päätyttyä jäljelle jääneet liput voidaan tulostss ovella myytäviksi. Lippuihin sisällytetään helposti tarkistettava koodi, jonka avulla voidaan tapahtuman ovella merkitä käytetyksi.

### Projektin tavoite
Projektin tavoitteena on toteuttaa toimiva lipunmyyntijärjestelmä, joka vastaa lipputoimiston tarpeisiin ja helpottaa lipunmyyntipisteen päivittäistä toimintaa. Järjestelmän tulee mahdollistaa tapahtumien ja lippujen hallinta sekä lippujen myynti ja tulostaminen.

Järjestelmän suunnittelussa huomioidaan myös mahdollinen jatkokehitys. Tulevaisuudessa TicketGuruun on tarkoitus lisätä verkkokauppa, jonka kautta asiakkaat voivat ostaa lippuja itsenäisesti. Tämä otetaan huomioon järjestelmän rakenteessa ja suunnittelussa jo projektin alkuvaiheessa.

Projektin käyttöliittymän suunnittelussa hyödynnetään tilaajan toimittamia alustavia wireframe-malleja. Wireframet toimivat suunnittelun tukena ja antavat suuntaa järjestelmän tärkeimpien käyttöliittymien rakenteesta ja toiminnallisuudesta. Niitä ei kuitenkaan käsitellä lopullisina käyttöliittymäsuunnitelmina vaan niitä voidaan muokata projektin edetessä määriteltyjen tarpeiden perusteella.

### Toteutunut järjestelmä
Projektin tuloksena toteutettiin TicketGuru-lipunmyyntijärjestelmä, joka on tarkoitettu lipputoimiston henkilökunnan käyttöön. Järjestelmän avulla voidaan hallita tapahtumia ja niiden lipputyyppejä, myydä lippuja sekä tarkastella myyntitietoja.

Järjestelmässä on kolme käyttäjäroolia: admin, myyjä ja tapahtuman järjestäjä. Käyttäjäroolit määrittävät, mitä toimintoja käyttäjä voi järjestelmässä suorittaa.

Järjestelmän keskeisiä toimintoja ovat tapahtumien ja lipputyyppien hallinta, lippujen myynti sekä myyntiraporttien tarkastelu. Lipunmyynnin yhteydessä järjestelmä muodostaa myyntitapahtuman ja yksilölliset liput, joihin sisältyy QR-koodi lippujen tarkistamista varten.

Toteutettu järjestelmä keskittyy lipputoimiston sisäiseen käyttöön. Alkuperäisessä suunnitelmassa mainittu asiakkaiden itsenäinen verkkokauppa on jätetty mahdolliseksi jatkokehityskohteeksi.

## Järjestelmän määrittely
- Käyttäjäroolit: Tapahtuman järjestäjä, admin ja myyjä
1. Admin
 - Kirjautuu sisään admina.
 - Voi hallita järjestelmän tapahtumia ja lipputyyppejä.
 - Voi tarkastella ja hallita myyntitietoja.
 - Voi käyttää järjestelmän kaikkia hallintatoimintoja.
2. Lipunmyyjä
 - Kirjautuu sisään järjestelmään myyjänä tapahtumat näkymlle.
 - Voi myydä lippuja järjestelmän tapahtumiin.
 - Voi tarkastella omia myyntitapahtumiaan ja myyntiraporttejaan.
 - Voi tarkastella tilausten tietoja.
3. Tapahtuman järjestäjä
 - Kirjautuu sisään tapahtuma järjestäjänä.
 - Voi tarkastella tapahtumia.
 - Muokkaa ajankohdan muutoksen tulevaan tapahtumaan.
 - Voi hallita omia tapahtumiaan ja niiden lipputyyppejä.
 - Ei voi suorittaa lipunmyyntiä.
## Käyttöliittymä
- Admin voi kirjautua sisään näkeäkseen lipunmyynnin, tapahtumaluettelon ja myyntitapahtumansa.
- Tapahtuman järjestäjä hallitsee tapahtumien hallinnan sekä voi luoda uuden tapahtuman.
- Lipunmyyjä myy lippuja tapahtumiin ja näkee oman myyntiraportin 
![Käyttöliittymän kuvaus](/docs/kayttoLiittyma.png)

## Tietokanta
Lippu on määritelty kuulumaan aina pakollisesti yhteen myyntitapahtumaan. Näin jokaisella myydyllä lipulla on tieto siitä, mihin myyntitapahtumaan se kuuluu. Tämä tukee tietokannan eheyttä ja mahdollistaa esimerkiksi yksittäisen myynnin sisältämien lippujen tarkastelun. Myös tulevassa verkkokaupassa asiakkaan ostamat liput voidaan liittää samaan myyntitapahtumaan. Mikäli ovelle halutaan tulostaa lippuja ennakkoon ilman suoraa asiakaskontaktia, ne voidaan kirjata järjestelmään omana myyntitapahtumanaan ennen tulostusta. 

Asiakastaulua ei tässä vaiheessa ole toteutettu, koska nykyisessä järjestelmässä liput myydään lipunmyyntipisteessä eikä ostajan tietoja tarvitsee tallentaa. Asiakkaiden hallintaa tulee ajankohtaiseksi järjestelmän jatkokehityksessä, kun verkkokauppa toteutetaan.

![relaatiokaavio käyttöliittymästä](/docs/relaatiokaavio.png) 

**Relaatiot**  
- __Tapahtuma 1:0..* Lipputyyppi__: Yhdellä tapahtumalla voi olla useita eri lipputyyppejä (esim. aikuinen, lapsi, eläkäinen ja opiskelija). Jokainen lipputyyppi kuuluu yhteen tapahtumaan.
- __Lipputyyppi 1:0..* Lippu__: Yhdestä lipputyypistä voidaan muodostaa useita yksittäisiä lippuja. Yksittäinen lippu perustuu aina yhteen lipputyyppiin ja sen hintaan. Jokaisella lipulla on lisäksi yksilöllinen koodi, jonka avulla lippu voidaan tarkistaa ja merkitä käytetyksi ovella.
- __Myyntitapahtuma 1:1..* Lippu__: Yksi myyntitapahtuma voi sisältää yhden tai useamman lipun. Myyntitapahtuma kokoaa samaan ostoon kuuluvat liput yhteen ja sisältää esimerkiksi maksuaijan ja myynnin kokonaissumman. Jokainen lippu kuuluu pakollisesti yhteen myyntitapahtumaan.

## Testaus
Jokainen controlleri juoksee läpi oman luokkansa testi käyden läpi jokaisen toiminnon;
- Luokat ja Entityt toimivat.
- Entityiden luonti, editointi, poisto ja rajoitukset testataan.
- Auktorisointi toimii oikein.
- Toiminnallisuudet tuottavat odotetut tulokset virhetapauksissa.
- Omistajuudet toimivat oletetusti ja niiden muokkaus/poisto toimii.
Tarkemmat testien selitykset löytyvät erillisestä dokumentista ja testauksen kommentoinnista
