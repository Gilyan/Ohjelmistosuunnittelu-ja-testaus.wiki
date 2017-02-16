## Sisällysluettelo

* [Asiakastarina ja asiakaspolku](https://github.com/Gilyan/Ohjelmistosuunnittelu-ja-testaus/wiki/Vaatimusm%C3%A4%C3%A4rittely#asiakastarina-ja-asiakaspolku)
* [Sidosryhmät ja profiilikuvaukset](https://github.com/Gilyan/Ohjelmistosuunnittelu-ja-testaus/wiki/Vaatimusm%C3%A4%C3%A4rittely#sidosryhm%C3%A4t-stakeholders-ja-profiilikuvaukset-profile-descriptions)
* [Sidosryhmäkuva](https://github.com/Gilyan/Ohjelmistosuunnittelu-ja-testaus/wiki/Vaatimusm%C3%A4%C3%A4rittely#sidosryhm%C3%A4kuva-stakeholder-map)
* [Yleinen käyttötapaus](https://github.com/Gilyan/Ohjelmistosuunnittelu-ja-testaus/wiki/Vaatimusm%C3%A4%C3%A4rittely#yleiset-k%C3%A4ytt%C3%B6tapaukset-general-use-cases)
* [Yleiset toiminnalliset vaatimukset](https://github.com/Gilyan/Ohjelmistosuunnittelu-ja-testaus/wiki/Vaatimusm%C3%A4%C3%A4rittely#palveluun-liittyv%C3%A4t-toiminnalliset-vaatimukset-functional-requirements)
* [Yleiset ei-toiminnalliset vaatimukset](https://github.com/Gilyan/Ohjelmistosuunnittelu-ja-testaus/wiki/Vaatimusm%C3%A4%C3%A4rittely#palveluun-liittyv%C3%A4t-ei-toiminnalliset-vaatimukset-non-functional-requirements)
* [Palvelu MockUp](https://github.com/Gilyan/Ohjelmistosuunnittelu-ja-testaus/wiki/Vaatimusm%C3%A4%C3%A4rittely#palvelu-mockup-prototyyppi)
* [Tärkeimmät ominaisuudet](https://github.com/Gilyan/Ohjelmistosuunnittelu-ja-testaus/wiki/Vaatimusm%C3%A4%C3%A4rittely#t%C3%A4rkeimm%C3%A4t-tunnistetut-ominaisuudet-features)
* [Julkaisun suunnitelma](https://github.com/Gilyan/Ohjelmistosuunnittelu-ja-testaus/wiki/Vaatimusm%C3%A4%C3%A4rittely#julkaisun-suunnitelma)
* [Palvelun/ohjelmiston arkkitehtuuri](https://github.com/Gilyan/Ohjelmistosuunnittelu-ja-testaus/wiki/Vaatimusm%C3%A4%C3%A4rittely#palvelunohjelmiston-arkkitehtuuri)
* [Testaus ja laadunvarmistus](https://github.com/Gilyan/Ohjelmistosuunnittelu-ja-testaus/wiki/Vaatimusm%C3%A4%C3%A4rittely#testauksen-vaatimukset-testing-requirements)
* [Lähteet](https://github.com/Gilyan/Ohjelmistosuunnittelu-ja-testaus/wiki/Vaatimusm%C3%A4%C3%A4rittely#dokumentit-standardit-ja-l%C3%A4hteet)

## Johdatus

TÄNNE TEKSTIÄ

### Palvelukuvaus

Jyväskylän ammattikorkeakoulusta valmistumiseen opiskelijat tekevät opinnäytetyön. Tällä hetkellä opinnäytetyön arviointiprosessi tehdään täysin manuaalisesti, mitään valmista sovellusta tähän ei ole olemassa. 

Tavoitteena olisi saada selkeä sovellus, jotta saadaan sama työkalu kaikille koulutusyksiköille käyttöön. Näin toimintamallit yhtenäistyvät ja manuaalisen kirjoitustyön määrä vähenee sekä saadaan paremmin pidettyä opinnäytetöiden tilastoja silmällä.

Sovelluksen tulisi voida
* tallentaa opinnäytetyöhön osallistuvien nimet ja yhteystiedot (opiskelija, kaksi opinnäytetyön ohjaajaa, vertaisarvioija sekä toimeksiantaja)
* lähettää sähköpostilla tilannetietoja tarpeen mukaan (oikeat tiedot oikeille ihmisille)
* vastaanottaa ja välittää oikeille ihmisille kommentteja sekä opinnäytetyön korjattuja versioita
* laskea saatujen arvioiden mukaan opinnäytetyön painotettu keskiarvo

Tämän lisäksi sovellukseen olisi hyvä kehittää suojausmenetelmiä mahdollisten väärinkäyttöyrityksien estämiseksi.

### Vaatimusmäärittelytyön tilaaja

Karo Saharinen 

### Vaatimusmäärittelyn toimittaja

minä

## Asiakastarina ja asiakaspolku

Tästä pääset tutustumaan opiskelijan asiakastarinaan sekä opiskelijan palvelupolkuun.

* [opiskelijan tarina](Asiakastarina)

## Sidosryhmät (Stakeholders) ja profiilikuvaukset (Profile descriptions)

Opinnäytetyön arviointisovellusta käyttäisivät pääsääntöisesti 
* opiskelijat, jotka tekevät opinnäytetyötään
  * [Profiilikuvaus - Tiina Tunnollinen](Profiili 1) 
  * [Profiilikuvaus - Lassi Lusmu](Profiili 2)
* vertaisarvioijat, jotka arvioivat opinnäytetyön
  * [Profiilikuvaus - Wilma Wertaaja](Profiili 6) 
* ohjaajat, jotka ohjaavat opinnäytetyön etenemistä
  * [Profiilikuvaus - Olavi Opettaja](Profiili 4)
* toimeksiantajat, jotka ovat tilanneet opinnäytetyön opiskelijalta
  * [Profiilikuvaus - Tapani Työnantaja](Profiili 3)
* epämääräiset henkilöitymät, jotka yrittävät jotenkin tuoda palvelun alas / hyötyä siitä 
  * [Profiilikuvaus - Harri Huijari](Profiili 5)

## Sidosryhmäkuva (Stakeholder map)

![](https://github.com/Gilyan/Ohjelmistosuunnittelu-ja-testaus/blob/master/Sidosryhma.png)


## Yleiset käyttötapaukset (General Use Cases)

TÄNNE TEKSTIÄ

![](https://raw.githubusercontent.com/JAMK-IT/TTOS0100-Ohjelmistosuunnittelu-ja-testaus/master/images/UseCase%20-%20Imgur.png)

[Opinnäytetyön lisääminen arviointityökaluun](Käyttötapaus 1)

[Opiskelijan itsearviointi](Käyttötapaus 2) 

## Palveluun liittyvät toiminnalliset vaatimukset (Functional Requirements)

| Id | Vaatimuksen kuvaus |
|:-:|:--|
| TO001 | Kun tietoja lisätään, niistä tulee näytölle kuittaus | 
| TO002 | Kun tietoja muokataan, niistä tulee näytölle kuittaus | 
| TO003 | Järjestelmän pitää pystyä hakemaan opiskelijanumeron perusteella opiskelijan tiedot | 
| TO004 | Henkilön lisäämisestä lähtee sähköposti ko henkilölle, jossa personoitu kirjautumislinkki ([käyttötapaus 1](https://github.com/Gilyan/Ohjelmistosuunnittelu-ja-testaus/wiki/K%C3%A4ytt%C3%B6tapaus-1)) | 
| TO005 | Kun kaikkien arvioijien tiedot on täytetty, järjestelmä luo arviointisivuston ([käyttötapaus 1](https://github.com/Gilyan/Ohjelmistosuunnittelu-ja-testaus/wiki/K%C3%A4ytt%C3%B6tapaus-1)) |
| TO006 | Kun arviointi on tehty, siitä tulee kirjaus järjestelmään | 
| TO007 | JAMK:in ulkopuolinen henkilö ei pääse järjestelmään | 
| TO008 | Jos salasana kirjoitetaan 3 kertaa väärin 5 minuutin sisään, ylläpitäjälle sposti | 
| TO009 | Jos salasana kirjoitetaan 3 kertaa väärin 5 minuutin sisään, parin tunnin IP-banni |  
| TO010 | Toisen tunnuksilla ei voi kirjautua järjestelmään | 

## Palveluun liittyvät ei-toiminnalliset vaatimukset (Non Functional Requirements)

| Id | Vaatimuksen kuvaus | 
|:-:|:--|:--|
| ET001 | Toimii kaikilla yleisimmillä selaimilla ([käyttötapaus 2](https://github.com/Gilyan/Ohjelmistosuunnittelu-ja-testaus/wiki/K%C3%A4ytt%C3%B6tapaus-2)) | 
| ET002 | Kielivaihtoehtoina suomi, englanti, ruotsi | 
| ET003 | Toimii vähintään 200 yhtäaikaisen käyttäjän käyttäessä ohjelmaa | 
| ET004 | Mahdolliset päivitykset (ylläpito) eivät katkaise arviointityökalun käyttöä ([käyttötapaus 2](https://github.com/Gilyan/Ohjelmistosuunnittelu-ja-testaus/wiki/K%C3%A4ytt%C3%B6tapaus-2)) | 
| ET005 | Toimii jollain muulla kuin LAMP-stackilla | 

### Suorituskykyvaatimukset (Performance Requirements)

| Id | Vaatimuksen kuvaus | 
|:-:|:--|:--|
| SU001 | Opiskelijan tietojen tulee löytyä 2s kuluessa, kun niitä haetaan opiskelijanumerolla ([käyttötapaus 1](https://github.com/Gilyan/Ohjelmistosuunnittelu-ja-testaus/wiki/K%C3%A4ytt%C3%B6tapaus-1)) | 
| SU002 | Arviointisivuston luomiseen ei mene 5s kauempaa | 

### Tietoturvavaatimukset (Data Security Requirements)

| Id | Vaatimuksen kuvaus |
|:-:|:--|:--|
| TT001 | Vain opinnäytetyön arvioijiksi merkatut henkilöt voivat tarkastella sitä | 
| TT002 | Yhteys pitää olla salattu |
| TT003 | Jos järjestelmässä ei tehdä mitään 15 minuuttiin, käyttäjä heitetään ulos ([käyttötapaus 2](https://github.com/Gilyan/Ohjelmistosuunnittelu-ja-testaus/wiki/K%C3%A4ytt%C3%B6tapaus-2)) | 


## Palvelu MockUp-prototyyppi


[Tästä palvelun prototyyppiin](https://www.fluidui.com/editor/live/preview/p_DvBxMHOwwolTp9RUhwiI8aT9ZeaxeeUr.1487256564264)


## Tärkeimmät tunnistetut ominaisuudet (Features)

TÄNNE TEKSTIÄ

| Ominaisuus | Prioriteetti | Muuta |
| :-: | :-: | :-: |
| [Ominaisuus 1](https://github.com/JAMK-IT/TTOS0100-Ohjelmistosuunnittelu-ja-testaus/blob/master/pohja-ominaisuuskuvaus.md) | | |
| [Ominaisuus 2](https://github.com/JAMK-IT/TTOS0100-Ohjelmistosuunnittelu-ja-testaus/blob/master/pohja-ominaisuuskuvaus.md) | | |
| [Ominaisuus 3](https://github.com/JAMK-IT/TTOS0100-Ohjelmistosuunnittelu-ja-testaus/blob/master/pohja-ominaisuuskuvaus.md) | | |
| [Ominaisuus 4](https://github.com/JAMK-IT/TTOS0100-Ohjelmistosuunnittelu-ja-testaus/blob/master/pohja-ominaisuuskuvaus.md) | | |
| [Ominaisuus 5](https://github.com/JAMK-IT/TTOS0100-Ohjelmistosuunnittelu-ja-testaus/blob/master/pohja-ominaisuuskuvaus.md) | | |
| [Ominaisuus 6](https://github.com/JAMK-IT/TTOS0100-Ohjelmistosuunnittelu-ja-testaus/blob/master/pohja-ominaisuuskuvaus.md) | | |
| [Ominaisuus 7](https://github.com/JAMK-IT/TTOS0100-Ohjelmistosuunnittelu-ja-testaus/blob/master/pohja-ominaisuuskuvaus.md) | | |



## Julkaisun suunnitelma

| Aika + Ominaisuuus | Kuvaus | Vastuu | Prioriteetti |
|:-:|:-:|:-:|:-:|
| 1.1.201x [Ominaisuus 1](https://github.com/JAMK-IT/TTOS0100-Ohjelmistosuunnittelu-ja-testaus/blob/master/pohja-ominaisuuskuvaus.md) | | |
| 1.4.201x [Ominaisuus 2](https://github.com/JAMK-IT/TTOS0100-Ohjelmistosuunnittelu-ja-testaus/blob/master/pohja-ominaisuuskuvaus.md) | | |
| 15.4.201x [Ominaisuus 3](https://github.com/JAMK-IT/TTOS0100-Ohjelmistosuunnittelu-ja-testaus/blob/master/pohja-ominaisuuskuvaus.md) | | |
| 5.5.201x [Ominaisuus 4](https://github.com/JAMK-IT/TTOS0100-Ohjelmistosuunnittelu-ja-testaus/blob/master/pohja-ominaisuuskuvaus.md) | | |


# Palvelun/ohjelmiston arkkitehtuuri 

### Yleinen sijoittelunäkymä (Deployment diagram )

TÄNNE JUTTUHOMMIA


# Arkkitehtuuriin/teknologiaan liityvät vaatimukset

### Ylläpito (Maintenance)

| Id | Vaatimuksen kuvaus | kategoria | Vastuullinen |
|:-:|:-:|:-:|:-:|
| REQ00x | Vaatimus? | Yllläpito | Kuka vastaa | 
| REQ00x | Vaatimus? | Tekninen | Kuka vastaa | 
| REQ00x | Vaatimus? | Käytettävyys | Kuka vastaa | 
| REQ00x | Vaatimus? | Käytettävyys | Kuka vastaa | 
| REQ00x | Vaatimus? | Käytettävyys | Kuka vastaa | 

### Yleinen tietokantakuvaus (Database ER-diagram)

ER-kaavio

TÄNNE JUTTUHOMMIA


# Testauksen vaatimukset (Testing requirements)

### Testattavuus

| Id | Vaatimuksen kuvaus | kategoria | Vastuullinen |
|:-:|:-:|:-:|:-:|
| REQ00x | Vaatimus? | Testattavuus | Kuka vastaa | 
| REQ00x | Vaatimus? | Testattavuus | Kuka vastaa | 
| REQ00x | Vaatimus? | Testattavuus | Kuka vastaa | 
| REQ00x | Vaatimus? | Testattavuus | Kuka vastaa | 
| REQ00x | Vaatimus? | Testattavuus | Kuka vastaa | 



# Tunnistetut riskit ja testikohteet

  * Riski -> Testaustarve
  * Vaatimus -> Testaustarve



### Dokumentit, standardit ja lähteet

Ekstra:

* [1. ohjaajan palvelupolku](https://github.com/Gilyan/Ohjelmistosuunnittelu-ja-testaus/blob/master/opettajan_palvelupolku.JPG)


*Lähteet*

| ID | Lähde | Kuvaus | Linkki | 
|:-:|:-:|:-:|:-:| 
| Id0 | Wikipedia | Vaatimusmäärittely |   https://fi.wikipedia.org/wiki/Ohjelmiston_vaatimusm%C3%A4%C3%A4rittely
- | 
| - | -  | - | 
| - | -  | - | 
| - | -  | - | 

