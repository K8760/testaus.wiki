### Testitapaus ID  : TT4

  * Testitapauksen suunnittelija: Katia
  * Testitapauksen hyväksyjä: Joku
  * Luontipvm : 22.03.2017

### Päivityshistoria

* versio 1.1 - 21.03.2017 - Joku - testitapaus on muokatu ja valmis
* versio 1.0 - 20.03.2017 - Joku - testitapaus hyväksytty
* versio 0.1 - 19.03.2017 - Katia - testitapaus luotu

### Testin kuvaus

Tarkistaminen, että opiskelijat voivat käsittellä työn


### Testin tavoite

 Tavoite on, että opiskelija voi lisätä, muokata ja poistaa työn.


### Linkit

  * [Vaatimus: ](https://github.com/K8760/testaus/wiki/Vaatimukset) toimiva työn ladaminen, muokkaminen ja poistaminen
  * [Käyttötapaukset :](https://github.com/K8760/testaus/wiki/K%C3%A4ytt%C3%B6tapaukset) opiskelijoille
  * [Ominaisuudet](https://github.com/K8760/testaus/wiki/Sovelluksen-ominaisuudet)

### Alkutilanne (Pre-state): 

Otaan 10 opiskelijaa, he erilaisesti käsittelevät töitä: lisäävät, muokkavat, poistavat.

### Testiaskeleet (Test Steps)

| Testiaskel | Odotettu tulos |
| ---------- | -------------- |
| 1. Kirjaudu sisään | Kirjautuminen |
| 2. Lisätä/Muokata/Poistaa työn | Muokkaminen onnistuu |
| 3. Talenta muutokset | Tallennus onnistuu |
| 4. Kirjaudu ulos palvelusta | Palvelusta uloskirjautuminen onnistuu |

### Huomioitava testin aikana

 * *Huomioi:* vahvistusviesti tulee sähköpostille

### Testin lopputilanne (End-State)

 - kaikki onnistuvat käsittellä töitä sovelluksessa

### Testin "tuomio"/tulos (Pass/Fail Criteria):


PASS Käsittely onnistui

FAIL Käsittely epäonnistui