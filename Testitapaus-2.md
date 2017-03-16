# Tuleeko arvioinnin kirjaamisesta merkintä järjestelmään?

### Testitapaus ID  : TC002

  * Testitapauksen suunnittelija: Minttu
  * Testitapauksen hyväksyjä: Minttu
  * Luontipvm : 16.3.2017

### Päivityshistoria

* versio 0.1 - 16.3.2017 - Minttu - testitapaus luotu

### Testitapauksen kuvaus

Kun kukin arvioija käy jättämättä oman arvionsa opinnäytetyöstä, kyseisen arvioijan kohdalle on tultava merkintä molempien ohjaajien arviointisivustolle. Merkinnästä käy ilmi, että arvio on jätetty.

### Lähde testille

Testi on suunniteltu seuraavan ominaisuuden ja sen vaatimuksen pohjalta:

* [Keskiarvon laskeminen](https://github.com/Gilyan/Ohjelmistosuunnittelu-ja-testaus/wiki/Keskiarvon-laskeminen)
* Vaatimus TO006 - Kun arviointi on tehty, siitä tulee kirjaus järjestelmään.

### Alkutilanne (Pre-state): 

Opinnäytetyökohtainen arvioinsivusto pitää olla luotu.

### Testiaskeleet (Test Steps)

| Askel | Mitä tehdään  | Odotettu tulos  |
|:--|:--|:--|
| 1. | Kirjaudutaan opiskelijan omalle sivustolle | Kirjaudutaan ko sivustolle |
| 2. | Klikataan opiskelijan itsearviointisivustolla kohtaa "jätä arvio työstä" | Sivusto siirtyy arvioinnin antoon ([Prototyyppi](https://www.fluidui.com/editor/live/preview/p_DvBxMHOwwolTp9RUhwiI8aT9ZeaxeeUr.1487256564264)) |
| 3. | Jätetään arvio työstä | Arviointisivusto ilmoittaa, että arviointi on nyt jätetty |
| 4. | Kirjaudutaan ulos opiskelijan sivustolta | Kirjaudutaan ulos |
| 5. | Kirjaudutaan 1. ohjaajan sivustolle | Kirjaudutaan ko sivustolle |
| 6. | Klikataan opinnäytetyön nimeä | Siirrytään ko opinnäytetyön sivustolle |
| 7. | Tarkistetaan, onko opiskelijan kohdalla merkintä | Merkintä löytyy tai ei löydy |
| 8. | Kirjaudutaan ulos 1. ohjaajan sivustolta | Kirjaudutaan ulos |
| 9. | Kirjaudutaan 2. ohjaajan sivustolle | Kirjaudutaan ko sivustolle |
| 10. | Klikataan opinnäytetyön nimeä | Siirrytään ko opinnäytetyön sivustolle |
| 11. | Tarkistetaan, onko opiskelijan kohdalla merkintä | Merkintä löytyy tai ei löydy |
 
### Huomioitava testin aikana

* Sama testi voidaan tehdä kenen tahansa opinnäytetyön arvioijan kohdalla.

### Testin lopputilanne (End-State)

Jätetystä arvioinnista löytyy tieto kummankin ohjaajan sivustolta.

### Testin "tuomio"/tulos (Pass/Fail Criteria):

* PASS: Merkintä löytyy kummankin ohjaajan sivulta.
* FAIL: Merkintää ei löydy, tai löytyy vain toisen ohjaajan sivulta.
