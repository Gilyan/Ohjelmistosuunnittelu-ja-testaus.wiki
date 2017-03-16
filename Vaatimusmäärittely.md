## Sisällysluettelo

* [Asiakastarina ja asiakaspolku](https://github.com/Gilyan/Ohjelmistosuunnittelu-ja-testaus/wiki/Vaatimusm%C3%A4%C3%A4rittely#asiakastarina-ja-asiakaspolku)
* [Sidosryhmät ja profiilikuvaukset](https://github.com/Gilyan/Ohjelmistosuunnittelu-ja-testaus/wiki/Vaatimusm%C3%A4%C3%A4rittely#sidosryhm%C3%A4t-stakeholders-ja-profiilikuvaukset-profile-descriptions)
* [Sidosryhmäkuva](https://github.com/Gilyan/Ohjelmistosuunnittelu-ja-testaus/wiki/Vaatimusm%C3%A4%C3%A4rittely#sidosryhm%C3%A4kuva-stakeholder-map)
* [Yleinen käyttötapaus](https://github.com/Gilyan/Ohjelmistosuunnittelu-ja-testaus/wiki/Vaatimusm%C3%A4%C3%A4rittely#yleiset-k%C3%A4ytt%C3%B6tapaukset-general-use-cases)
* [Swim Lane- ja sekvenssikaaviot](https://github.com/Gilyan/Ohjelmistosuunnittelu-ja-testaus/wiki/Vaatimusm%C3%A4%C3%A4rittely#swim-lane--ja-sekvenssikaaviot)
* [Yleiset toiminnalliset vaatimukset](https://github.com/Gilyan/Ohjelmistosuunnittelu-ja-testaus/wiki/Vaatimusm%C3%A4%C3%A4rittely#palveluun-liittyv%C3%A4t-toiminnalliset-vaatimukset-functional-requirements)
* [Yleiset ei-toiminnalliset vaatimukset](https://github.com/Gilyan/Ohjelmistosuunnittelu-ja-testaus/wiki/Vaatimusm%C3%A4%C3%A4rittely#palveluun-liittyv%C3%A4t-ei-toiminnalliset-vaatimukset-non-functional-requirements)
* [Palvelun prototyyppi](https://github.com/Gilyan/Ohjelmistosuunnittelu-ja-testaus/wiki/Vaatimusm%C3%A4%C3%A4rittely#palvelun-prototyyppi)
* [Tärkeimmät ominaisuudet](https://github.com/Gilyan/Ohjelmistosuunnittelu-ja-testaus/wiki/Vaatimusm%C3%A4%C3%A4rittely#t%C3%A4rkeimm%C3%A4t-tunnistetut-ominaisuudet-features)
* [Testitapaukset](https://github.com/Gilyan/Ohjelmistosuunnittelu-ja-testaus/wiki/Vaatimusm%C3%A4%C3%A4rittely#testitapaukset)
* [Lähteet](https://github.com/Gilyan/Ohjelmistosuunnittelu-ja-testaus/wiki/Vaatimusm%C3%A4%C3%A4rittely#dokumentit-ja-l%C3%A4hteet)

## Johdatus

Kyseessä on Jyväskylän ammattikorkeakoululle tehtävän opinnäytetyön raportointisovelluksen vaatimusmäärittely.

Vaatimusmäärittelyssä perehdytään tarkemmin eri sidosryhmiin sekä käyttäjäprofiileihin. Tämän lisäksi määrittelystä löytyy kaksi käyttötapausta: 
- Opinnäytetyön lisääminen arviointityökaluun (tästä tehty myös sekvenssikaavio)
- Opiskelijan itsearviointi (tästä tehty myös prototyyppi)

Vaatimusmäärittelyssä on myös määritelty useampia eri vaatimuksia, joita sovelluksen tulisi noudattaa.

Näiden lisäksi tässä vaatimusmäärittelyssä pääset tutustumaan muutamaan erilaiseen ominaisuuteen, sekä näiden perusteella tehtyihin testitapauksiin.


## Palvelukuvaus

Jyväskylän ammattikorkeakoulusta valmistumiseen opiskelijat tekevät opinnäytetyön. Tällä hetkellä opinnäytetyön arviointiprosessi tehdään täysin manuaalisesti, mitään valmista sovellusta tähän ei ole olemassa. 

Tavoitteena olisi saada selkeä sovellus, jotta saadaan sama työkalu kaikille koulutusyksiköille käyttöön. Näin toimintamallit yhtenäistyvät ja manuaalisen kirjoitustyön määrä vähenee sekä saadaan paremmin pidettyä opinnäytetöiden tilastoja silmällä.

Sovelluksen tulisi voida
* tallentaa opinnäytetyöhön osallistuvien nimet ja yhteystiedot (opiskelija, kaksi opinnäytetyön ohjaajaa, vertaisarvioija sekä toimeksiantaja)
* lähettää sähköpostilla tilannetietoja tarpeen mukaan (oikeat tiedot oikeille ihmisille)
* vastaanottaa ja välittää oikeille ihmisille kommentteja sekä opinnäytetyön korjattuja versioita
* laskea saatujen arvioiden mukaan opinnäytetyön painotettu keskiarvo

Tämän lisäksi sovellukseen olisi hyvä kehittää suojausmenetelmiä mahdollisten väärinkäyttöyrityksien estämiseksi.

## Vaatimusmäärittelytyön tilaaja

Karo Saharinen 

## Vaatimusmäärittelyn toimittaja

minä

## Asiakastarina ja asiakaspolku

Tästä pääset tutustumaan opiskelijan asiakastarinaan sekä opiskelijan palvelupolkuun.

* [opiskelijan tarina](Asiakastarina)

## Sidosryhmät (Stakeholders) ja profiilikuvaukset (Profile descriptions)

Opinnäytetyön arviointisovellusta käyttäisivät pääsääntöisesti 
* opiskelijat, jotka tekevät opinnäytetyötään
  * [Profiilikuvaus - Tiina Tunnollinen](https://github.com/Gilyan/Ohjelmistosuunnittelu-ja-testaus/wiki/Profiili-1) 
  * [Profiilikuvaus - Lassi Lusmu](https://github.com/Gilyan/Ohjelmistosuunnittelu-ja-testaus/wiki/Profiili-2)
* vertaisarvioijat, jotka arvioivat opinnäytetyön
  * [Profiilikuvaus - Wilma Wertaaja](https://github.com/Gilyan/Ohjelmistosuunnittelu-ja-testaus/wiki/Profiili-6) 
* ohjaajat, jotka ohjaavat opinnäytetyön etenemistä
  * [Profiilikuvaus - Olavi Opettaja](https://github.com/Gilyan/Ohjelmistosuunnittelu-ja-testaus/wiki/Profiili-4)
* toimeksiantajat, jotka ovat tilanneet opinnäytetyön opiskelijalta
  * [Profiilikuvaus - Tapani Työnantaja](https://github.com/Gilyan/Ohjelmistosuunnittelu-ja-testaus/wiki/Profiili-3)
* epämääräiset henkilöitymät, jotka yrittävät jotenkin tuoda palvelun alas / hyötyä siitä 
  * [Profiilikuvaus - Harri Huijari](https://github.com/Gilyan/Ohjelmistosuunnittelu-ja-testaus/wiki/Profiili-5)

## Sidosryhmäkuva (Stakeholder map)

![](https://github.com/Gilyan/Ohjelmistosuunnittelu-ja-testaus/blob/master/Sidosryhma.png)


## Yleiset käyttötapaukset (General Use Cases)

![](https://github.com/Gilyan/Ohjelmistosuunnittelu-ja-testaus/blob/master/use_case_diagram.jpg)

[Opinnäytetyön lisääminen arviointityökaluun](https://github.com/Gilyan/Ohjelmistosuunnittelu-ja-testaus/wiki/K%C3%A4ytt%C3%B6tapaus-1)

[Opiskelijan itsearviointi](https://github.com/Gilyan/Ohjelmistosuunnittelu-ja-testaus/wiki/K%C3%A4ytt%C3%B6tapaus-2) 

## Swim Lane- ja sekvenssikaaviot

Tästä pääset tutustumaan uuden opinnäytetyön lisäämisprosessista tehtyihin kuvauksiin

[Sekvenssikaavio](https://www.lucidchart.com/publicSegments/view/54f1b9ff-4e61-497f-be07-ac96a43f7231/image.jpeg)

[Swim Lane -kaavio](https://www.lucidchart.com/publicSegments/view/bfda8cd1-3a1a-4367-b72b-cef88e982db9/image.jpeg)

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
|:-:|:--| 
| ET001 | Toimii kaikilla yleisimmillä selaimilla ([käyttötapaus 2](https://github.com/Gilyan/Ohjelmistosuunnittelu-ja-testaus/wiki/K%C3%A4ytt%C3%B6tapaus-2)) | 
| ET002 | Kielivaihtoehtoina suomi, englanti, ruotsi | 
| ET003 | Toimii vähintään 200 yhtäaikaisen käyttäjän käyttäessä ohjelmaa | 
| ET004 | Mahdolliset päivitykset (ylläpito) eivät katkaise arviointityökalun käyttöä ([käyttötapaus 2](https://github.com/Gilyan/Ohjelmistosuunnittelu-ja-testaus/wiki/K%C3%A4ytt%C3%B6tapaus-2)) | 
| ET005 | Toimii jollain muulla kuin LAMP-stackilla | 

## Suorituskykyvaatimukset (Performance Requirements)

| Id | Vaatimuksen kuvaus | 
|:-:|:--|
| SU001 | Opiskelijan tietojen tulee löytyä 2s kuluessa, kun niitä haetaan opiskelijanumerolla ([käyttötapaus 1](https://github.com/Gilyan/Ohjelmistosuunnittelu-ja-testaus/wiki/K%C3%A4ytt%C3%B6tapaus-1)) | 
| SU002 | Arviointisivuston luomiseen ei mene 5s kauempaa | 

## Tietoturvavaatimukset (Data Security Requirements)

| Id | Vaatimuksen kuvaus |
|:-:|:--|
| TT001 | Vain opinnäytetyön arvioijiksi merkatut henkilöt voivat tarkastella sitä | 
| TT002 | Yhteys pitää olla salattu |
| TT003 | Jos järjestelmässä ei tehdä mitään 15 minuuttiin, käyttäjä heitetään ulos ([käyttötapaus 2](https://github.com/Gilyan/Ohjelmistosuunnittelu-ja-testaus/wiki/K%C3%A4ytt%C3%B6tapaus-2)) | 


## Palvelun prototyyppi

[Tästä palvelun prototyyppiin](https://www.fluidui.com/editor/live/preview/p_DvBxMHOwwolTp9RUhwiI8aT9ZeaxeeUr.1487256564264)


## Tärkeimmät tunnistetut ominaisuudet (Features)

| Ominaisuus | Prioriteetti |
| :-- | :-- | 
| [Opinnäytetyökohtainen arviointisivusto](https://github.com/Gilyan/Ohjelmistosuunnittelu-ja-testaus/wiki/Opinn%C3%A4ytety%C3%B6kohtainen-arviointisivusto) | korkea |
| [Lokalisaatio](https://github.com/Gilyan/Ohjelmistosuunnittelu-ja-testaus/wiki/Lokalisaatio) | matala |
| [Keskiarvon laskeminen](https://github.com/Gilyan/Ohjelmistosuunnittelu-ja-testaus/wiki/Keskiarvon-laskeminen) | korkea |


## Testitapaukset

| Testi  | Testin lähde |
|:--|:--|
| [Antaako sivusto luotettavan keskiarvon?](https://github.com/Gilyan/Ohjelmistosuunnittelu-ja-testaus/wiki/Testitapaus-1) | [Keskiarvon laskeminen](https://github.com/Gilyan/Ohjelmistosuunnittelu-ja-testaus/wiki/Keskiarvon-laskeminen) |
| [Tuleeko arvioinnin kirjaamisesta merkintä järjestelmään?](https://github.com/Gilyan/Ohjelmistosuunnittelu-ja-testaus/wiki/Testitapaus-2)  | [Keskiarvon laskeminen](https://github.com/Gilyan/Ohjelmistosuunnittelu-ja-testaus/wiki/Keskiarvon-laskeminen), vaatimus TO006 |  
| [Puutteellinen arviointi](https://github.com/Gilyan/Ohjelmistosuunnittelu-ja-testaus/wiki/Testitapaus-3)  | [Keskiarvon laskeminen](https://github.com/Gilyan/Ohjelmistosuunnittelu-ja-testaus/wiki/Keskiarvon-laskeminen) |  
| [Lokalisaation vaihtaminen](https://github.com/Gilyan/Ohjelmistosuunnittelu-ja-testaus/wiki/Testitapaus-4)  | [Lokalisaatio](https://github.com/Gilyan/Ohjelmistosuunnittelu-ja-testaus/wiki/Lokalisaatio), vaatimus ET002 |  
| [Toimivuus eri selaimilla](https://github.com/Gilyan/Ohjelmistosuunnittelu-ja-testaus/wiki/Testitapaus-5)  | [Opinnäytetyökohtainen arviointisivusto](https://github.com/Gilyan/Ohjelmistosuunnittelu-ja-testaus/wiki/Opinn%C3%A4ytety%C3%B6kohtainen-arviointisivusto), vaatimus ET001 |  

## Dokumentit ja lähteet

*Ekstra:*

* [1. ohjaajan palvelupolku](https://github.com/Gilyan/Ohjelmistosuunnittelu-ja-testaus/blob/master/opettajan_palvelupolku.JPG)


*Lähteet*

| ID | Lähde | Kuvaus | Linkki | 
|:-:|:-:|:-:|:-:| 
| Id0 | Wikipedia | Vaatimusmäärittely |   https://fi.wikipedia.org/wiki/Ohjelmiston_vaatimusm%C3%A4%C3%A4rittely
- | 
| - | -  | - | 
| - | -  | - | 
| - | -  | - | 

