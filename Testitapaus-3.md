# Puutteellinen arviointi

### Testitapaus ID  : TC003

  * Testitapauksen suunnittelija: Minttu
  * Testitapauksen hyväksyjä: Minttu
  * Luontipvm : 16.3.2017

### Päivityshistoria

* versio 0.1 - 16.3.2017 - Minttu - testitapaus luotu

### Testitapauksen kuvaus

Opinnäytetyön arvioija voi jättää oman arvioinnin kategorioittain eri kysymyksiin. Jokaiseen kysymykseen tulee jättää arvosana, mitään kohtaa ei saa jättää arvioimatta.

Jos joku kohta jää arvioimatta, siitä tulee huomautus ja arvioinnissa ei voi edetä seuraavalle sivulle.

![](https://github.com/Gilyan/Ohjelmistosuunnittelu-ja-testaus/blob/master/K%C3%A4ytt%C3%B6liitym%C3%A4n%C3%A4kym%C3%A41.JPG)

### Lähde testille

Keskiarvon laskeminen on koko sivuston päätarkoitus. Tämän perusteella on tehty seuraava ominaisuuskuvaus:

* [Keskiarvon laskeminen](https://github.com/Gilyan/Ohjelmistosuunnittelu-ja-testaus/wiki/Keskiarvon-laskeminen)

### Alkutilanne (Pre-state): 

Opinnäytetyökohtainen arvioinsivusto pitää olla luotu.

### Testiaskeleet (Test Steps)

| Askel | Mitä tehdään  | Odotettu tulos  |
|:--|:--|:--|
| 1. | Klikataan arviointisivustolla kohtaa "jätä arvio työstä" | Sivusto siirtyy arvioinnin antoon ([Prototyyppi](https://www.fluidui.com/editor/live/preview/p_DvBxMHOwwolTp9RUhwiI8aT9ZeaxeeUr.1487256564264)) |
| 2. | Jokaiseen kohtaan jätetään arvio |  |
| 3. | Klikataan tallenna | Arviointisivusto ilmoittaa, että arviointi on nyt jätetty |

Vaihtoehtoinen työnkulku

| Askel | Mitä tehdään  | Odotettu tulos  |
|:--|:--|:--|
| 2. | Joku kohta jää arvioimatta |  |
| 3. | Klikataan "seuraava" tai "tallenna" | Sivusto antaa virheilmoituksen eikä päästä eteenpäin |
| 4. | Arvioidaan myös puuttunut kohta | Sivusto antaa jatkaa normaaliin tapaan |
 
### Huomioitava testin aikana

* Sama testi tulee voida tehdä jokaisen arvioijan arviointisivustolla.

### Testin lopputilanne (End-State)

Arvio on saatu onnistuneesti tallennettua järjestelmään.

### Testin "tuomio"/tulos (Pass/Fail Criteria):

* PASS: Jokainen kohta on arvioitu ja arvio onnistuneesti tallennettu
* FAIL: Jokaista kohtaa ei ole arvioitu
