Tarvittavat kirjastot
Sovellus käyttää PySide6:n kirjastoja käyttöliittymän tuottamiseen. Tietokantaoperaatioissa käytetään Psycopg2-kirjastoa ja salauksessa cryptography-kirjastoa. Tarkemmat tiedot ilmenevät requirements.txt tiedostosta.

Toimenpiteet repositorion kloonaamisen jälkeen
Kun repositorio on kloonattu tai siitä on luotu fork, tehdään ohjelmointiympäristön vaatimat asetukset. Sovellus on kirjoitettu Python 3.12.3-versiolla. Sitä varten luodaan virtuaaliympäristö komennolla python -m venv venv. Jos koneessa on asennettuna oikea python versio, riittää, että virtuaaliympäristö aktivoidaan komennolla ./Activate.ps1 hakemistosssa venv\scipts. Jos koneessa on useampia Python-versioita virtuaaliympäristö luodaan komennolla py -3.12 -m venv venv. Virtuaali ympäristön aktivoinnin jälkeen on syytä varmistaa tilariviltä, että Visual Studio Code on ottanut tämän tulkin käyttöön. Jos aktivointi ei onnistu puuttuvien oikeuksien takia, suorita pääkäyttäjänä Powershell-komento Set-ExecutionPolicy -ExecutionPolicy RemoteSigned, joka mahdollistaa paikallisesti tallennettujen PowerShell-skriptien suorittamisen.

Kun virtuaaliympäristö on luotu ja otettu käyttöönn, asennetaan tarvittavat kirjastot komennolla pip install -r requirements.txt. Sovelluksen toiminta testataan suorittamalla user.py.

Asennusohjelman rakentaminen
Sovelluksen asentaminen tapahtuu NSIS-ohjelman avulla. Repositoriossa on template.nsi-skripti, joka sisältää tarvittavat tiedot varsinaisen asennusskriptin rakentamiseen. Varsinainen asennusskripti on administative.nsi. Asiakasohjelman repositoriossa on vastaava asennuskriptit.

Asennusskriptit käännetään asennusohjelmaksi joko NSIS-ohjelmassa valitsemalla Compile NSI scripts. Sovellukselle voi myös tehdä yksinkertaisen asennuspaketin kopioimalla repositorion dist\administrative-hakemiston sisällön ja tekemällä siitä zip-pakatun tiedoston ja käyttämällä NSIS-ohjelman toimintoa Installer based on.ZIP file.

# Asiakkaan erityistoivomukset
Asiakas halusi painikeiden ympärille viivan. Sitä ei voi suoraan määritellä Qt Designer-ohjelman asetuksista, vaan se on käsin lisättävä `Style Sheet`-määritykseen.  Jos painikkeelle halutaan esim. valkoinen reunaviiva, se määritellään seuraavasti: `border: 5px solid rgb(225, 225, 225,);`. Valmis `border-color` määritys ei muuuta reunan väriä.