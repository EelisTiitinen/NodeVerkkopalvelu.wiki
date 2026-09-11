# Alkutoimet

Ennen projektin aloitusta ohjelmointiympäristöön asennetaan **node.js**-kehitystyökalut ja ajoympäristö. Ne saa Windows-koneeseen osoitteesta: https://nodejs.org/en/download.

Työkalujen asennus tapahtuu **PowerShell**-skriptin avulla. Jos koneessa ei ole sallittu skriptien suorittamista, anna seuraava komento: 

```powershell
Set-ExecutionPolicy -ExecutionPolicy RemoteSigned
```

## Projektin luominen
Tehdään Githubiin repositorio ja kloonataan se paikalliselle koneelle. Alustetaan projekti antamalla komento `npm init` ja vastataan sen esittämiin kysymyksiin. Tallennetaan tiedosto, jonka nimeksi tulee automaattisesti `package.json`. Lisätään web-palvelimen vaatimat kirjastot `npm install express` ja `npm install express-handlebars`. Tämän jälkeen voidaan luoda projektin hakemistorakenne:

* `app.js` varsinainen palvelinohjelma
* `public`-kansio CSS, selainpään JavaScript sekä kuvat ja kuvakkeet tänne omiin alikansioihinsa
* `views`-kansio sivuja ja sivupohjia varten, alikansiot `layouts` ja `partials`

![Kansiorakenne](https://github.com/EelisTiitinen/NodeVerkkopalvelu/blob/main/docs/pictures/kansiorakenne.png)

## Sovelluksen ajaminen
Sovelluksen voi käynnistää Visual Studio Coden komentokehotteesta (terminaalista) komennolla `node app.js`.
Sovelluskehityksen aikana muutoksia tehdään paljon, jolloin kannattaa automatisoida palvelimen uudelleenkäynnistys. Sen voi tehdä asentamalla **nodemon**-sovellus komennolla:

```shell
npm install -g nodemon
```

Asennuksen jälkeen sovellus käynnistetään komennolla `nodemon app`.