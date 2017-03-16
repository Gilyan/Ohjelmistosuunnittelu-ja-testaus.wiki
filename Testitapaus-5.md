# Toimivuus eri selaimilla

### Testitapaus ID  : TC005

  * Testitapauksen suunnittelija: Minttu
  * Testitapauksen hyväksyjä: Minttu
  * Luontipvm : 16.3.2017

### Päivityshistoria

* versio 0.1 - 16.3.2017 - Minttu - testitapaus luotu

### Testitapauksen kuvaus

Opinnäytetyön arviointisivuston tulisi toimia yleisimmillä selaimilla:

* Chrome
* Firefox
* Microsoft Edge
* Internet Explorer
* Safari
* Opera

### Lähde testille

Testi on suunniteltu seuraavan ominaisuuden ja sen vaatimuksen pohjalta:

* [Opinnäytetyökohtainen arviointisivusto](https://github.com/Gilyan/Ohjelmistosuunnittelu-ja-testaus/wiki/Opinn%C3%A4ytety%C3%B6kohtainen-arviointisivusto)
* Vaatimus ET001 - Toimii kaikilla yleisimmillä selaimilla.

### Alkutilanne (Pre-state): 

Sivuston tulee olla valmis.

### Testiaskeleet (Test Steps)

| Askel | Mitä tehdään  | Odotettu tulos  |
|:--|:--|:--|
| 1. | Avataan haluttu selain | Selain aukeaa |
| 2. | Siirrytään arviointisivustolle | Sivusto aukeaa |
| 3. | Kirjaudutaan arviointisivustolle | Kirjadutaan sivustolle |
| 4. | Tarkistetaan sivuston elementtien toimivuus | Linkit/napit toimivat |
| 5. | Tarkistetaan sivuston ulkonäkö | Ulkonäkö suunnitellun näköinen |
| 6. | Tarkistetaan sivuston skandinaavisen merkistön toimivuus | ÄÖÅäöå toimii |
| 7. | Skaalataan ikkunan kokoa | Ikkunan koon muuttaminen toimii, ulkonäkö on edelleen siisti |
| 8. | Tarkistetaan navigaation toiminta | Navigaatio toimii odotetusti |
| 9. | Kirjaudutaan ulos arviointisivustolta | Kirjaudutaan ulos |
 
### Huomioitava testin aikana

* Sama testi voidaan tehdä samoin tuloksin jokaisen selaimen kanssa.
* Myös jokaisen selaimen mobiiliversion tulee toimia.

### Testin lopputilanne (End-State)

Sivusto toimii samalla tavalla jokaisella selaimella.

### Testin "tuomio"/tulos (Pass/Fail Criteria):

* PASS: Sivusto toimii samalla tavalla jokaisella selaimella.
* FAIL: Sivusto ei toimi samalla tavalla jokaisella selaimella.
