# Lokalisaation vaihtaminen

### Testitapaus ID  : TC004

  * Testitapauksen suunnittelija: Minttu
  * Testitapauksen hyväksyjä: Minttu
  * Luontipvm : 16.3.2017

### Päivityshistoria

* versio 0.1 - 16.3.2017 - Minttu - testitapaus luotu

### Testitapauksen kuvaus

Vaihtuuko arviointisivuston kieli onnistuneesti, kun lokalisaatiota muutetaan.

### Lähde testille

Minkä pohjalta testi on suunniteltu?

Testi on suunniteltu seuraavan ominaisuuden ja sen vaatimuksen pohjalta:

* [Lokalisaatio](https://github.com/Gilyan/Ohjelmistosuunnittelu-ja-testaus/wiki/Lokalisaatio)
* Vaatimus ET002 - Kielivaihtoehtoina suomi, englanti, ruotsi

### Alkutilanne (Pre-state): 

Sivustosta pitää olla myös englannin- sekä ruotsinkieliset versiot.

### Testiaskeleet (Test Steps)

| Askel | Mitä tehdään  | Odotettu tulos  |
|:--|:--|:--|
| 1. | Kirjaudutaan arviointisivustolle | Kirjaudutaan sivustolle |
| 2. | Vaihdetaan kieliasetusta: SWE | Sivuston kaikki materiaali on nyt ruotsiksi |
| 3. | Vaihdetaan kieliasetusta: ENG | Sivuston kaikki materiaali on nyt englanniksi |
| 4. | Vaihdetaan kieliasetusta: FIN | Sivuston kaikki materiaali on nyt suomeksi |
 
### Huomioitava testin aikana

* Skandinaavisen merkistön tulee toimia oikein selaimesta/koneesta/käyttöjärjestelmästä riippumatta.

### Testin lopputilanne (End-State)

Kieli muuttuu valinnan mukaan.

### Testin "tuomio"/tulos (Pass/Fail Criteria):

* PASS: Kaikki materiaali ja tekstit ovat halutulla kielellä.
* FAIL: Osa materiaalista tai teksteistä on eri kielellä.
