**Tekijät: Janne Hakala, Timo Saukonoja**

##Kuvaus

Toteutamme tietokannat kurssille tehdylle tietokannalle Wpf-pohjaisen käyttöliittymän, jonka avulla musiikkitietokannan tietoja voi mm. selata, lisätä, hakea ja poistaa. 
Työ on suunnattu kaikille musiikista kiinnostuineille. Sovellukseen voidaan kirjautua järjestelmänvalvojana. Uusia käyttäjiä voidaan lisätä ja he pystyvät myös kirjautumaan käyttöliittymään. Kappaletta klikattaessa sovellukseen integroidaan Youtube -video kyseisestä kappaleesta. 

##Toteutus
Työ kirjoitetaan C# -kielellä Wpf -sovellukseksi Visual Studio 2015 editoria käyttämällä. Tietokantana toimii koulun omalla MySQL -palvelimella toimiva CD-tietokanta. Mahdollisesti tietoa voidaan tallentaa sovelluksesta XML-formaatissa. Esimerkiksi omia soittolistoja.
##Use case diagram
[Käyttötapauskaavio](http://student.labranet.jamk.fi/~H3694/cdData/Database.ucase.violet.html)

![Use Case](http://i.imgur.com/oyVN2f4.png?1)

## Kolmikerrosarkkitehtuuri
[3-kerros arkkitehtuuri](http://i.imgur.com/8uOGEn8.png)
![3-kerros arkkitehtuuri](http://i.imgur.com/8uOGEn8.png)

##MockUp
[MockUp](https://www.fluidui.com/editor/live/preview/p_byJml8ApLSyWx45nxdl4q6C0g8egqWu6.1458117542536) MockUpissa voi liikkua painamalla Login jne.
![Mock](http://i.imgur.com/cUykfsk.png)

##Tietokanta
![Tietokanta](http://i.imgur.com/uXXOZhU.png)
Data varastoidaan MySQL -tietokantaan, josta se käynnistyksen yhteydessä ladataan sovelluksen käyttöön joko osissa tai kaikki kerrallaan. Käyttäjien salasanat salataan käyttäen BCrypt -salausmekanismia.