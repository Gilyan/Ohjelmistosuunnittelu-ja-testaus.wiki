## Sisällysluettelo

* [Asiakastarina](https://github.com/Gilyan/Ohjelmistosuunnittelu-ja-testaus/wiki/Vaatimusm%C3%A4%C3%A4rittely#asiakastarina)
* [Sidosryhmät ja profiilikuvaukset](https://github.com/Gilyan/Ohjelmistosuunnittelu-ja-testaus/wiki/Vaatimusm%C3%A4%C3%A4rittely#sidosryhm%C3%A4t-stakeholders-ja-profiilikuvaukset-profile-descriptions)
* [Sidosryhmäkuva](https://github.com/Gilyan/Ohjelmistosuunnittelu-ja-testaus/wiki/Vaatimusm%C3%A4%C3%A4rittely#sidosryhm%C3%A4kuva-stakeholder-map)
* [Asiakaspolku](https://github.com/Gilyan/Ohjelmistosuunnittelu-ja-testaus/wiki/Vaatimusm%C3%A4%C3%A4rittely#asiakaspolku-customer-journey)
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

## Asiakastarina

[Tiina Tunnollinen](Profiili 1) on opiskelija. Hän on sopinut työnantajan kanssa opinnäytetyön teosta ja esittää ehdotuksen koulutusvastaavalle. Koulutusvastaava hyväksyy aiheen ja määrää Tiinan työlle kaksi ohjaajaa. 1. ohjaajan tehtävänä on opastaa Tiinaa koko työn ajan.

Tiina työstää opinnäytetyötä ja kun se alkaa olemaan valmis, 1. ohjaaja käy avaamassa arviointimahdollisuuden arviointityökaluun. Ohjelma lähettää sähköpostit Tiinalle itselleen, työn tilaajalle, 1. ohjaajalle, 2. ohjaajalle sekä vertaisarvioijalle. Sähköpostissa toimitetaan viimeisin versio opinnäytetyöstä sekä profiloitu linkki arviointityökaluun.

Jokainen sähköpostin vastaanottaja käy kirjaamassa oman arvionsa työkaluun. Kun kaikki ovat käyneet antamassa palautteensa, arviointityökalu laskee painotetun keskiarvon opinnäytetyölle. 

Tämän jälkeen opinnäytetyö arvioidaan vielä palaverissa, jonka perusteella Tiina saa numeron opinnäytetyöstään.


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

## Asiakaspolku (Customer Journey)

Seuraavassa on kuvattu opiskelijan palvelupolku:

![](https://github.com/Gilyan/Ohjelmistosuunnittelu-ja-testaus/blob/master/opiskelijan_palvelupolku.JPG)

Seuraavassa on kuvattu 1. ohjaajan palvelupolku:

![](https://github.com/Gilyan/Ohjelmistosuunnittelu-ja-testaus/blob/master/opettajan_palvelupolku.JPG)


## Tuotteen yleisiä vaatimuksia ja rajoituksia (General Requirements and restrictions)

TÄNNE TEKSTIÄ


| Id | Vaatimuksen kuvaus | Kategoria |
|:-:|:-:|:-:|:-:|
| VA001 | Kun tietoja lisätään, niistä tulee näytölle kuittaus | Toiminnallinen osa-alue | 
| VA002 | Kun tietoja muokataan, niistä tulee näytölle kuittaus | Toiminnallinen osa-alue | 
| VA003 | Järjestelmän pitää pystyä hakemaan opiskelijanumeron perusteella opiskelijan tiedot | Toiminnallinen osa-alue | 
| VA004 | Henkilön lisäämisestä lähtee sähköposti ko henkilölle, jossa personoitu kirjautumislinkki | Toiminnallinen osa-alue | 
| VA005 | Kun kaikkien arvioijien tiedot on täytetty, järjestelmä luo arviointisivuston | Toiminnallinen osa-alue | 
| VA006 | Kun arviointi on tehty, siitä tulee kirjaus järjestelmään | Toiminnallinen osa-alue | 
| VA007 | JAMK:in ulkopuolinen henkilö ei pääse järjestelmään| Toiminnallinen osa-alue | 
| VA008 | Jos salasana kirjoitetaan 3 kertaa väärin 5 minuutin sisään, ylläpitäjälle sposti | Toiminnallinen osa-alue |
| VA009 | Jos salasana kirjoitetaan 3 kertaa väärin 5 minuutin sisään, parin tunnin IP-banni | Toiminnallinen osa-alue |  
| VA010 | Toisen tunnuksilla ei voi kirjautua järjestelmään | Toiminnallinen osa-alue | 



## Yleiset käyttötapaukset (General Use Cases)

TÄNNE TEKSTIÄ

![](https://raw.githubusercontent.com/JAMK-IT/TTOS0100-Ohjelmistosuunnittelu-ja-testaus/master/images/UseCase%20-%20Imgur.png)

| Käyttötapaus | Linkki |
|:-:|:-:|:-:|
| Opinnäytetyön lisääminen arviointityökaluun | [Use Case 1](Käyttötapaus 1) | 
| Opiskelijan itsearviointi | [Use Case 2](Käyttötapaus 2) | 

## Palveluun liittyvät toiminnalliset vaatimukset (Functional Requirements)

TÄNNE TEKSTIÄ

| Id | Vaatimuksen kuvaus | kategoria | Vastuullinen |
|:-:|:-:|:-:|:-:|
| REQ001 | Vaatimus? | Mikä osa-alue | Kuka vastaa | 
| REQ002 | Vaatimus? | Mikä osa-alue | Kuka vastaa | 
| REQ003 | Vaatimus? | Mikä osa-alue | Kuka vastaa | 
| REQ004 | Vaatimus? | Mikä osa-alue | Kuka vastaa | 
| REQ005 | Vaatimus? | Mikä osa-alue | Kuka vastaa | 


## Palveluun liittyvät ei-toiminnalliset vaatimukset (Non Functional Requirements)

TÄNNE TEKSTIÄ

### Suorituskyky? (Performance)

TÄNNE TEKSTIÄ

| Id | Vaatimuksen kuvaus | kategoria | Vastuullinen |
|:-:|:-:|:-:|:-:|
| REQ00x | Vaatimus? | Suorituskyky | Kuka vastaa | 
| REQ00x | Vaatimus? | Suorituskyky | Kuka vastaa | 
| REQ00x | Vaatimus? | Suorituskyky | Kuka vastaa | 

### Luotettavuus?

TÄNNE TEKSTIÄ

| Id | Vaatimuksen kuvaus | kategoria | Vastuullinen |
|:-:|:-:|:-:|:-:|
| REQ00x | Vaatimus? | Luotettavuus | Kuka vastaa | 
| REQ00x | Vaatimus? | Luotettavuus | Kuka vastaa | 
| REQ00x | Vaatimus? | Luotettavuus | Kuka vastaa | 


### Tietoturva?

TÄNNE TEKSTIÄ

| Id | Vaatimuksen kuvaus | kategoria | Vastuullinen |
|:-:|:-:|:-:|:-:|
| REQ00x | Vaatimus? | Tietoturva | Kuka vastaa | 
| REQ00x | Vaatimus? | Tietoturva | Kuka vastaa | 
| REQ00x | Vaatimus? | Tietoturva | Kuka vastaa | 
| REQ00x | Vaatimus? | Tietoturva | Kuka vastaa | 
| REQ00x | Vaatimus? | Tietoturva | Kuka vastaa | 
| REQ00x | Vaatimus? | Tietoturva | Kuka vastaa | 

### Käytettävyys

TÄNNE TEKSTIÄ

| Id | Vaatimuksen kuvaus | kategoria | Vastuullinen |
|:-:|:-:|:-:|:-:|
| REQ00x | Vaatimus? | Käytettävyys | Kuka vastaa | 
| REQ00x | Vaatimus? | Käytettävyys | Kuka vastaa | 
| REQ00x | Vaatimus? | Käytettävyys | Kuka vastaa | 
| REQ00x | Vaatimus? | Käytettävyys | Kuka vastaa | 
| REQ00x | Vaatimus? | Käytettävyys | Kuka vastaa | 


## Palvelu MockUp-prototyyppi


TÄNNE TEKSTIÄ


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

TÄNNE TEKSTIÄ


*Lähteet*

| ID | Lähde | Kuvaus | Linkki | 
|:-:|:-:|:-:|:-:| 
| Id0 | Wikipedia | Vaatimusmäärittely |   https://fi.wikipedia.org/wiki/Ohjelmiston_vaatimusm%C3%A4%C3%A4rittely
- | 
| - | -  | - | 
| - | -  | - | 
| - | -  | - | 

