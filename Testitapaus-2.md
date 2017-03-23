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

  * [Vaatimus: ](https://github.com/K8760/testaus/wiki/Vaatimukset)  Viesti opiskelijalle, kun hän sai uusi arvio tai kommentti 
  * [Käyttötapaukset: ](https://github.com/K8760/testaus/wiki/K%C3%A4ytt%C3%B6tapaukset) opiskelioille
  * [Ominaisuudet](https://github.com/K8760/testaus/wiki/Sovelluksen-ominaisuudet)

### Alkutilanne (Pre-state): 

Otaan 10 ohaajaa ja yrittäjää, että he kirjoittavat kommenteja tai laitavat arviointia.

### Testiaskeleet (Test Steps)

| Testiaskel | Odotettu tulos |
| ---------- | -------------- |
| 1. Kirjaudu sisään | Kirjautuminen |
| 2. Kirjoita kommenti tai laitaa arvio | Tallennu|
| 3. Kirjaudu ulos palvelusta | Palvelusta uloskirjautuminen onnistuu |
| 4. Opiskelijat tarkistavat sähköposteja | Viestit paikalla |

### Huomioitava testin aikana

 * *Huomioi:* Viestit tulivat ale 5 minuttia

### Testin lopputilanne (End-State)

 - Kaikki opiskelijat saivat viesejä samana päivänä KAIKISTA kommenteista ja arvionteista.

### Testin "tuomio"/tulos (Pass/Fail Criteria):


PASS Viesti tuli sähköpostille =< 1 päivä

FAIL Viesti tuli sähköpostille  > 1 päivä