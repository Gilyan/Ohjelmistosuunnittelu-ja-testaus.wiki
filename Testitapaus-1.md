# Antaako sivusto luotettavan keskiarvon?

### Testitapaus ID  : TC001

  * Testitapauksen suunnittelija: Minttu
  * Testitapauksen hyväksyjä: Minttu
  * Luontipvm : 16.3.2017

### Päivityshistoria

* versio 0.1 - 16.3.2017 - Minttu - testitapaus luotu

### Testitapauksen kuvaus

Testataan, antaako opinnäytetyön arviointisivusto luotettavan arvosanan annettujen arvioiden perusteella.

### Lähde testille

Keskiarvon laskeminen on koko sivuston päätarkoitus. Tämän perusteella on tehty seuraava ominaisuuskuvaus:

* [Keskiarvon laskeminen](https://github.com/Gilyan/Ohjelmistosuunnittelu-ja-testaus/wiki/Keskiarvon-laskeminen)

### Alkutilanne (Pre-state): 

Opinnäytetyökohtainen arvioinsivusto pitää olla luotu.

### Testiaskeleet (Test Steps)

| Askel | Mitä tehdään  | Odotettu tulos  |
|:--|:--|:--|
| 1. | Klikataan opiskelijan itsearviointisivustolla kohtaa "jätä arvio työstä" | Sivusto siirtyy arvioinnin antoon ([Prototyyppi](https://www.fluidui.com/editor/live/preview/p_DvBxMHOwwolTp9RUhwiI8aT9ZeaxeeUr.1487256564264)) |
| 2. | Jokaiseen kohtaan annetaan arvosana 5 | Opinnäytetyön keskiarvo on 5 |
| 3. | Klikataan vertaisarvioijan sivustolla kohtaa "jätä arvio työstä" | Sivusto siirtyy arvioinnin antoon |
| 4. | Jokaiseen kohtaan annetaan arvosana 4 | Opinnäytetyön keskiarvo on 4,5 |
| 5. | Klikataan 1. ohjaajan sivustolla kohtaa "jätä arvio työstä" | Sivusto siirtyy arvioinnin antoon |
| 6. | Jokaiseen kohtaan annetaan arvosana 3 | Opinnäytetyön keskiarvo on 4 |
| 7. | Klikataan 2. ohjaajan sivustolla kohtaa "jätä arvio työstä" | Sivusto siirtyy arvioinnin antoon |
| 8. | Jokaiseen kohtaan annetaan arvosana 2 | Opinnäytetyön keskiarvo on 3,5 |
| 9. | Klikataan työn tilaajan sivustolla kohtaa "jätä arvio työstä" | Sivusto siirtyy arvioinnin antoon |
| 10. | Jokaiseen kohtaan annetaan arvosana 1 | Opinnäytetyön keskiarvo on 3 |
| 11. | Tarkistetaan lopullinen arvosana | Opinnäytetyön arvosana on 3 |
 
### Huomioitava testin aikana

* Jokaisen eri arvioijan arviointisivustolle tulee kirjautua erikseen, kunkin henkilökohtaisilla tunnuksilla.
* Lopullinen arvosana tarkistetaan 1. ohjaajan sivustolta.

### Testin lopputilanne (End-State)

Arvosana on muodostettu.

### Testin "tuomio"/tulos (Pass/Fail Criteria):

* PASS: Opinnäytetyön arvosana on 3.
* FAIL: Opinnäytetyön arvosana ei ole 3.
