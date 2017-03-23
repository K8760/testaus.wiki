### Testitapaus ID  : TT5

  * Testitapauksen suunnittelija: Katia
  * Testitapauksen hyväksyjä: Joku
  * Luontipvm : 22.03.2017

### Päivityshistoria

* versio 1.1 - 21.03.2017 - Joku - testitapaus on muokatu ja valmis
* versio 1.0 - 20.03.2017 - Joku - testitapaus hyväksytty
* versio 0.1 - 19.03.2017 - Katia - testitapaus luotu

### Testin kuvaus

Tarkistaminen, että tilaajat voivat katsoa ja kommentoida töitä


### Testin tavoite

 Tavoite on, että tilaaja voi valita työn, lukea sen ja kommentoida.


### Linkit

  * [Vaatimus: ](https://github.com/K8760/testaus/wiki/Vaatimukset) toimiva työn katsominen ja kommentoidaminen tilaajille
  * [Käyttötapaukset :](https://github.com/K8760/testaus/wiki/K%C3%A4ytt%C3%B6tapaukset) opiskelijoille
  * [Ominaisuudet](https://github.com/K8760/testaus/wiki/Sovelluksen-ominaisuudet)

### Alkutilanne (Pre-state): 

Otaan 10 opiskelijaa, he katsovat ja kommentoivat töitä.

### Testiaskeleet (Test Steps)

| Testiaskel | Odotettu tulos |
| ---------- | -------------- |
| 1. Kirjaudu sisään | Kirjautuminen |
| 2. Valita työn | Valitus onnistuu |
| 3. Kirjoita kommenttia | Kirjoittaminen onnistuu |
| 4. Talenna kommenti | Tallennus onnistuu |
| 5. Kirjaudu ulos palvelusta | Palvelusta uloskirjautuminen onnistuu |

### Huomioitava testin aikana

 * *Huomioi:* viesti tulee opiskelijoille sähköpostilla

### Testin lopputilanne (End-State)

 - kaikki onnistuvat katsoa töitä ja kirjoittaa kommnetit

### Testin "tuomio"/tulos (Pass/Fail Criteria):


PASS Kommentin kirjoittaminen onnistui

FAIL Kommentin kirjoittaminen epäonnistui