## Testaus dokumentaatio
Tässä tiedostossa on tarkemmin selitetty eri testaus luokkien functioita jaettuna erikseen jokaiselle controller luokalle jotka ovat;
- Lippu service
- Lipputyyppi service
- Authentication
- Kayttaja
- LippuRest
- LipputoimistoApplicationTests
- LipputyyppiRest
- MyyntitapahtumaRest
- TapahtumaRestController

## Lippu service
- lunastaLippuSuccesfully

Testaa onnistuneen lunastuksen toimivuuden.
- lunastaLippuNotFound

Testaa tyhjän lippukoodin oikean palautuksen.
- lunastaLippuAlreadyRedeemedThrowsException

Testaa virheen heitto jo lunastetun lipun uudelleen lunastuksen eston.
- lunastaLippuAlreadyCancelledThrowsException

Testaa virheen heitto perutun lipun lunastuksessa.
- peruLippuSuccesfully

Testaa lipun perumisen toimivuus.
- peruLippuNotFound

Testaa halutun tuloksen palautuksen tyhjän lipun perumisessa
- peruLippuAlreadyRedeemedThrowsException

Testaa lipun perumisen eston lunastetulta lipulta.
- peruLippuAlreadyCancelledThrowsException

Testaa jo perutun lipun uudelleen perumisen eston.
- haeLipunTiedotSuccesfully

Testaa lipun tietojen hakeminen onnistuneesti.
- haeLipunTiedotNotFound

Tyhjän lipun tietojen haun käsittely.
- haeLipunTiedotBlankCodeReturnsBadRequest

Huono kutsu palauttaa oikean vika statuksen.
- varaaLiputEventNotFound

Vialliseen tapahtumaan tehty lipun varaus palauttaa vika statuksen.
- varaaLiputDeletedEventReturnsNotFound

Palauttaa vika statuksen poistettuun tapahtuman lipun varauksessa.
- varaaLiputTicketTypeNotFound

Palauttaa vika statuksen virheellisen lipun tyypin varauksessa.
- varaaLiputExceedingEventCapacityThrowsException

Palauttaa vika statuksen lipun varauksessa yli maksimin.

## LippuTyyppiService
- calculateLiputjaljellaReturnsRemainingTickets

Laskee ja palauttaa jäljellä olevien lippujen määrän.
- calculateLiputjaljellaReturnsNullWithoutLimit

Palauttaa null arvon jäljellä olevien lippujen laskuun.
- nextLipputyyppiIdReturnsOneWhenNoTypesExist

Testaa tyhjän lipputyyppi id tilan tarkastuksen  ja siirtyy seuraavaan.
- nextLipputyyppiIdReturnsNextId

Testaa kaikkien lipputyyppien palautuksen kerralla.

## Authentication
- getTicketWithoutAuthenticationReturns401

Testaa, että lipun hakeminen ilman tunnistautumista palauttaa HTTP 401 Unauthorized -vastauksen.
- getTicketAsJarjestajaReturns403

Testaa, että järjestäjäroolilla ei ole oikeutta hakea lippuja ja palvelu palauttaa HTTP 403 Forbidden -vastauksen.
- getTicketAsMyyjaReturns200

Testaa, että myyjäroolilla lipun hakeminen onnistuu ja palauttaa HTTP 200 OK -vastauksen.
- getAllUsersWithoutAuthenticationReturns401

Testaa, että käyttäjälistan hakeminen ilman tunnistautumista palauttaa HTTP 401 Unauthorized -vastauksen.
- getAllUsersAsMyyjaReturns403

Testaa, että myyjä ei voi hakea kaikkia käyttäjiä ja palvelu palauttaa HTTP 403 Forbidden -vastauksen.
- getAllUsersAsJarjestajaReturns403

Testaa, että järjestäjä ei voi hakea kaikkia käyttäjiä ja palvelu palauttaa HTTP 403 Forbidden -vastauksen.
- getAllUsersAsAdminReturns200

Testaa, että ylläpitäjä voi hakea käyttäjälistan onnistuneesti ja palvelu palauttaa HTTP 200 OK -vastauksen.
- getMyEventsWithoutAuthenticationReturns401

Testaa, että omien tapahtumien hakeminen ilman tunnistautumista palauttaa HTTP 401 Unauthorized -vastauksen.
- getMyEventsWithAuthenticationReturns200

Testaa, että tunnistautunut järjestäjä voi hakea omat tapahtumansa onnistuneesti ja palvelu palauttaa HTTP 200 OK -vastauksen.

## KayttajaRestController
- findAllKayttajatReturnsOkForAdmin

Testaa, että ylläpitäjä voi hakea kaikki käyttäjät onnistuneesti. Tarkistaa myös käyttäjien roolit palautetusta JSON-vastauksesta.
- findAllKayttajatReturnsForbiddenForMyyja

Testaa, että myyjällä ei ole oikeutta hakea kaikkia käyttäjiä ja palvelu palauttaa HTTP 403 Forbidden -vastauksen.
- findAllKayttajatReturnsForbiddenForJarjestaja

Testaa, että järjestäjällä ei ole oikeutta hakea kaikkia käyttäjiä ja palvelu palauttaa HTTP 403 Forbidden -vastauksen.
- findAllKayttajatReturnsForbiddenWhenUnauthorized

Testaa, että tunnistautumaton käyttäjä ei voi hakea käyttäjälistaa ja palvelu palauttaa HTTP 401 Unauthorized -vastauksen.  
- findKayttajaByIdReturnsOkForJarjestaja

Testaa yksittäisen käyttäjän hakemisen käyttäjätunnuksella. Tarkistaa käyttäjän perustiedot palautteesta.
- findKayttajaByIdReturnsOkForAuthenticatedUser

Testaa, että tunnistautunut käyttäjä voi hakea käyttäjän tiedot onnistuneesti. Samalla varmistetaan, ettei salasanaa palauteta vastauksessa.
- findKayttajaByIdReturnsNotFoundForAdminWhenUnauthorized

Testaa, että käyttäjän hakeminen ilman tunnistautumista palauttaa HTTP 404 Not Found -vastauksen.
- findKayttajaByIdReturnsNotFoundForUnknownId

Testaa tuntemattoman käyttäjätunnuksen hakemisen palauttavan HTTP 404 Not Found -vastauksen.
- createKayttajaReturnsCreated

Testaa uuden käyttäjän luomisen onnistuneesti. Tarkistaa luodun käyttäjän tiedot sekä HTTP 201 Created -vastauksen.
- createKayttajaReturnsBadRequest

Testaa virheellisen käyttäjädatan käsittelyn. Palauttaa HTTP 400 Bad Request -vastauksen.
- createKayttajaReturnsForbiddenForMyyja

Testaa, ettei myyjällä ole oikeutta luoda käyttäjiä.
- createKayttajaReturnsForbiddenForJarjestaja

Testaa, ettei järjestäjällä ole oikeutta luoda käyttäjiä.
- createKayttajaReturnsUnauthorized

Testaa käyttäjän luomisen ilman tunnistautumista. Palauttaa HTTP 401 Unauthorized -vastauksen.
- updateKayttajaReturnsOk

Testaa käyttäjän tietojen päivittämisen onnistuneesti ja tarkistaa päivitetyt tiedot vastauksesta.
- updateKayttajaReturnsBadRequest

Testaa virheellisen päivitysdatan käsittelyn ja HTTP 400 Bad Request -vastauksen palauttamisen.
- updateKayttajaReturnsNotFound

Testaa olemattoman käyttäjän päivittämistä. Palauttaa HTTP 404 Not Found -vastauksen.
- updateKayttajaReturnsForbiddenForMyyja

Testaa, ettei myyjällä ole oikeutta päivittää käyttäjiä.
- updateKayttajaReturnsForbiddenForJarjestaja

Testaa, ettei järjestäjällä ole oikeutta päivittää käyttäjiä.
- updateKayttajaReturnsUnauthorized

Testaa käyttäjän päivittämisen ilman tunnistautumista.
- deleteKayttajaReturnsNoContent

Testaa käyttäjän poistamisen onnistuneesti. Palauttaa HTTP 204 No Content -vastauksen.
- deleteKayttajaReturnsNotFound

Testaa olemattoman käyttäjän poistamista. Palauttaa HTTP 404 Not Found -vastauksen.
- deleteKayttajaReturnsForbiddenForMyyja

Testaa, ettei myyjällä ole oikeutta poistaa käyttäjiä.
- deleteKayttajaReturnsForbiddenForJarjestaja

Testaa, ettei järjestäjällä ole oikeutta poistaa käyttäjiä.
- deleteKayttajaReturnsUnauthorized

Testaa käyttäjän poistamista ilman tunnistautumista ja palauttaa HTTP 401 Unauthorized -vastauksen.

## LippuRestController
- reserveTicketReturnsCreated

Testaa lippujen varaamisen onnistuneesti. Tarkistaa myyntitapahtuman tiedot, varattujen lippujen määrän sekä että kaikki luodut liput löytyvät tietokannasta.
- reserveTicketReturnsNotFound

Testaa tilanteet, joissa tapahtumaa tai lipputyyppiä ei löydy tai ne on poistettu käytöstä. Palauttaa HTTP 404 Not Found -vastauksen.
- reserveTicketReturnsBadRequest

Testaa virheellisten varauspyyntöjen käsittelyn, kuten tyhjän lippulistan, negatiivisen määrän tai puuttuvat pakolliset kentät.
- reserveTicketExceedsMaxLippumaaraCapacityReturnsConflict

Testaa tapahtuman tai lipputyypin kapasiteetin ylityksen. Palauttaa HTTP 409 Conflict -vastauksen.
- redeemTicketReturnsOk

Testaa lipun onnistuneen lunastamisen ja tarkistaa, että lipun tila muuttuu tilaan LUNASTETTU.
- redeemTicketReturnsNotFound

Testaa olemattoman lipun lunastamisen. Palauttaa HTTP 404 Not Found -vastauksen.
- redeemTicketReturnsBadRequest

Testaa virheellisen lunastuspyynnön käsittelyn, kun lipun koodi puuttuu.
- redeemTicketReturnsConflict

Testaa jo lunastetun tai perutun lipun lunastamisen. Palauttaa HTTP 409 Conflict -vastauksen.
- cancelTicketReturnsOk

Testaa lipun onnistuneen perumisen ja tarkistaa, että lipun tila muuttuu tilaan PERUTTU.
- cancelTicketReturnsNotFound

Testaa olemattoman lipun perumisen.
- cancelTicketReturnsBadRequest

Testaa virheellisen perumispyynnön käsittelyn.
- cancelTicketReturnsConflict

Testaa lunastetun tai jo perutun lipun uudelleen perumisen eston.
- generateQrCodeReturnsOk

Testaa QR-koodin muodostamisen annetulle lipulle. Tarkistaa, että vastauksen sisältötyyppi on PNG-kuva.

## MyyntitapahtumaRestController
- getMyyntitapahtumatReturnsOk

Testaa kaikkien myyntitapahtumien hakemisen ylläpitäjän oikeuksilla.
- getMyyntitapahtumatReturnsForbidden

Testaa, ettei myyjällä ole oikeutta hakea kaikkia myyntitapahtumia.
- getMyyntitapahtumatReturnsUnauthorized

Testaa myyntitapahtumien hakemisen ilman tunnistautumista.
- getMyyntitapahtumaByIdReturnsOk

Testaa yksittäisen myyntitapahtuman hakemisen myyjän oikeuksilla.
- getMyyntitapahtumaByIdReturnsNotFound

Testaa olemattoman myyntitapahtuman hakemisen.
- getMyyntitapahtumaByIdReturnsOkAsAdmin

Testaa yksittäisen myyntitapahtuman hakemisen ylläpitäjän oikeuksilla.
- getMyyntitapahtumaByIdReturnsForbidden

Testaa, ettei järjestäjä voi hakea myyntitapahtumaa tällä rajapinnalla.
- getOmatMyyntitapahtumatReturnsOk

Testaa kirjautuneen myyjän omien myyntitapahtumien hakemisen.
- getOmatMyyntitapahtumatReturnsForbidden

Testaa, ettei järjestäjä voi hakea omia myyntitapahtumiaan myyjille tarkoitetusta rajapinnasta.
- getMyyjanMyyntitapahtumatReturnsOk

Testaa tietyn myyjän myyntitapahtumien hakemisen ylläpitäjän oikeuksilla.
- getMyyjanMyyntitapahtumatReturnsForbidden

Testaa, ettei myyjällä ole oikeutta hakea muiden myyjien myyntitapahtumia.
- getMyyjanMyyntitapahtumatReturnsUnauthorized

Testaa rajapinnan käytön ilman tunnistautumista.
- getMyyjanMyyntitapahtumatReturnsEmptyList

Testaa tilanteen, jossa annetulla myyjätunnuksella ei löydy myyntitapahtumia. Palauttaa tyhjän listan.

## TapahtumaRestController
 -getTapahtumatReturnsOk
 
Testaa kaikkien aktiivisten tapahtumien hakemisen sekä palautettujen tietojen oikeellisuuden.

- getDeletedTapahtumatReturnsOk

Testaa poistettujen tapahtumien hakemisen ylläpitäjän oikeuksilla.

- getDeletedTapahtumatReturnsForbidden

Testaa, ettei tavallisella käyttäjällä ole pääsyä poistettuihin tapahtumiin.

- getMinunTapahtumatReturnsOk

Testaa kirjautuneen järjestäjän omien tapahtumien hakemisen.

- getTapahtumatByIdReturnsOk

Testaa yksittäisen tapahtuman hakemisen tunnisteella.

- getTapahtumatByIdReturnsNotFound

Testaa olemattoman tapahtuman hakemisen.

- getTapahtumatByJarjestajaReturnsOk

Testaa tietyn järjestäjän tapahtumien hakemisen.

- getTapahtumatByJarjestajaReturnsEmptyList

Testaa tilanteen, jossa järjestäjällä ei ole tapahtumia.

- getTapahtumaLiputByTapahtumaReturnsOk

Testaa tapahtumaan liittyvien lippujen hakemisen tapahtuman omistavan järjestäjän oikeuksilla.

- getTapahtumaLiputByTapahtumaReturnsOkAsAdmin

Testaa tapahtuman lippujen hakemisen ylläpitäjän oikeuksilla.

- getTapahtumaLiputByTapahtumaReturnsForbidden

Testaa, ettei toinen järjestäjä voi tarkastella tapahtuman lippuja.

- createTapahtumaReturnsCreated

Testaa uuden tapahtuman luomisen onnistuneesti ja tarkistaa palautetut tiedot.

- createTapahtumaReturnsBadRequest

Testaa virheellisen tapahtumadatan käsittelyn, kuten tyhjät kentät tai virheellinen maksimikapasiteetti.

- modifyTapahtumaReturnsOk

Testaa tapahtuman päivittämisen onnistuneesti.

- modifyTapahtumaReturnsBadRequest

Testaa virheellisen päivitysdatan käsittelyn.

- modifyTapahtumaReturnsNotFound

Testaa olemattoman tapahtuman päivittämisen.

- modifyTapahtumaReturnsConflict

Testaa tilanteen, jossa tapahtuman kapasiteetti asetetaan pienemmäksi kuin jo myytyjen tai varattujen lippujen määrä.

- deleteTapahtumaReturnsNoContent

Testaa tapahtuman poistamisen onnistuneesti.

- deleteTapahtumaReturnsNotFound

Testaa olemattoman tapahtuman poistamisen.

- modifyTapahtumaReturnsForbiddenForOtherOrganizer

Testaa, ettei toinen järjestäjä voi muokata tapahtumaa, jota hän ei omista.

- deleteTapahtumaReturnsForbiddenForOtherOrganizer

Testaa, ettei toinen järjestäjä voi poistaa tapahtumaa, jota hän ei omista.