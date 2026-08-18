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