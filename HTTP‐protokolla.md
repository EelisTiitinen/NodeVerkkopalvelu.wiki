# Hyper Text Transfer Protocol
Web-mmaailmassa selain (asiakas) lähettää web-palvelimelle pyyntöjä, joihin palvelin vastaa virhekoodilla ja palauttaa mahdollisesti dataa. HTTP-protokolla on suojaamaton tapa lähettää tietoja web-palvelimen ja selaimen välillä. Jos halutaan pitää tiedota salassa, käytetään suojattua HTTP-protokollaa eli HTTPS-protokollaa, jossa kaikki liikenne on salakirjoitettua. Molemmat protokollat tarjoavat samat perussanomat ja vastaukset. Ne mahdollistavat **CRUD**-arkkitehtuurin (Create, Read, Update ja Delete) mukaisten sovellusten kirjoittamisen. Seuraavassa taulukossa on HTTP-protokollan käyttämät nimitykset tietojen luomiseen, lukemiseen, päivittämiseen ja poistamiseen.

| Komento | Tarkoitus | Node.js-esimerkki |
|---|---|---|
GET | Sivunlatauspyyntö | `app.get("/About", (req, res)...` About-sivun latauspyyntö
POST | Lähetetään dataa lomakkeella | `app.post("/join", (req, res)...` Jäsenlomakkeen tietojen lähettäminen / päivittäminen
DELETE | Poistetaan jokin resurssi kokonaisuudessaan | `app.delete("/myBlog", (req, res)...` Poistaa blogikirjoituksen
PUT | Päivitetään / lisätään pääasiassa yksittäistä tietoa | -
PATCH | Päivitetään osaa tiedoista | -
HEAD | Lähetetään dataa, esim. evästeitä, ilman että siihen saadaan vastauksena sivua | -

Lisäksi on olemassa muitakin metodeja, joihin voi tutustua tarkemmin [WebMethods](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Methods)