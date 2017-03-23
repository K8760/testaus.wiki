### Testitapaus ID  : TT2

  * Testitapauksen suunnittelija: Katia
  * Testitapauksen hyväksyjä: Joku
  * Luontipvm : 23.03.2017

### Päivityshistoria

* versio 1.1 - 22.03.2017 - Joku - testitapaus on muokatu ja valmis
* versio 1.0 - 20.03.2017 - Joku - testitapaus hyväksytty
* versio 0.1 - 19.03.2017 - Katia - testitapaus luotu

### Testin kuvaus

Tarkistaminen, että opiskelioille tulee viesti arviointista tai kommenteista.


### Testin tavoite

 Tavoite on, että KAIKISTA kommesteista ja arviontista opiskelijat saavat viesteja samana päivänä.


### Linkit

  * [Vaatimus: ](https://github.com/K8760/testaus/wiki/Vaatimukset) Kirjaituminen sisään pitää olla ei pidempi, kuin 2 sekuntia   
  * [Käyttötapaukset](https://github.com/K8760/testaus/wiki/K%C3%A4ytt%C3%B6tapaukset)
  * [Ominaisuudet](https://github.com/K8760/testaus/wiki/Sovelluksen-ominaisuudet)

### Alkutilanne (Pre-state): 

Otaan 10 ihmista, ketkä ovat eri verkoissa ja eri laiteilla.

### Testiaskeleet (Test Steps)

esim 1:
Toista seuraavat testiaskeleet palvelun kuormitusasteilla 30%, 50% ja 80%

| Testiaskel | Odotettu tulos |
| ---------- | -------------- |
| 1. Kirjaudu sisään | Kirjautuminen |
| 2. Mittaa kirjaantumiseen kuluva aika | |
| 3. Kirjaudu ulos palvelusta | Palvelusta uloskirjautuminen onnistuu |

### Huomioitava testin aikana

 * *Huomioi:* ei mitää

### Testin lopputilanne (End-State)

 - 9 ihmistä 10stä kirjautuivat sisään ale 2 sekuntia

### Testin "tuomio"/tulos (Pass/Fail Criteria):


PASS Kirjaantumiseen kului aikaa =< 2 sekuntia

FAIL Kirjaantumiseen kului aikaa  > 2 sekuntia