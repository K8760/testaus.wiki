## Sisällysluettelo

* Johdanto
* Palvelu kuvaus
* Asiakataria
* Sidosryhmät
* [Sidosryhmäkuva](https://github.com/K8760/testaus/wiki/Sidosryhm%C3%A4kartta)
* [Asiakastpolku]()
* [Yleiset käyttötapauket](https://github.com/K8760/testaus/wiki/K%C3%A4ytt%C3%B6tapaukset)
* [Yleiset vaatimukset](https://github.com/K8760/testaus/wiki/Vaatimukset)
* [Palvelu MockUp](https://www.fluidui.com/editor/live/preview/p_hlzGI9hk48Cmi5RN5Hv4vFPgNa0ULdzc.1487316716229)
* [Tärkeimmät ominaisuudet](https://github.com/K8760/testaus/wiki/Sovelluksen-ominaisuudet)
* Testitapaukset

## Johdatus

Tehtävä on suunnittella sovelluksen, jossa on mahdollista käsitellä opinäytetöitä ja tehdä vaatimusmäärittely tähäm sovelluksen toimintaan.

## Palvelukuvaus

Palvelussa on toiminta kolmelle sidosryhmälle: opiskelijalle, ohjaajalle ja tilaajalle. Opiskelija voi ladata, muokata ja poistaa työn, sekä nähdä arvion ja kommentit ohjaajasta ja tilaajasta. Ohjaaja voi tarkistaa ja arvioida työn. Tilaaja voi katsoa töitä ja komentoida niitä.

## Asiakastarina

Matias Kettunen on opiskelija. Hän aloitti opiskella -> Sai lopputyöaiheen -> Teki työn -> Työ oli tarkistettu vertaisella ja ohjaajilla -> työ on hyväksytty tai ei

- [Profili 1](https://github.com/K8760/testaus/wiki/Profili-hyv%C3%A4-tilaaja)
- [Profili 2](https://github.com/K8760/testaus/wiki/Profili-hyv%C3%A4-vastaja)
- [Profili 3](https://github.com/K8760/testaus/wiki/Profili-hyv%C3%A4-vertainen)
- [Profili 4](https://github.com/K8760/testaus/wiki/Profili-vaikea-ohjaja)
- [Profili 5](https://github.com/K8760/testaus/wiki/Profili-vaikea-tilaaja)
- [Profili 6](https://github.com/K8760/testaus/wiki/Profili-v%C3%A4synyt-vastaja)

## Sidosryhmät

- opiskelijat: tekevät opinäytetöitä
- ohjajaat: tarkistavat töitä
- vastaajat: neuvoat ja auttavat tekemään töitä
- asiakkaat: tilaavat töitä

## Sidosryhmäkartta

![](https://github.com/K8760/testaus/raw/master/Untitled%20Diagram.png?raw=true)

## Asiakaspolku

![](https://github.com/K8760/testaus/blob/master/Asiakaspolku.png?raw=true)

## Touchpoint (ohjaaja)

![](https://github.com/K8760/testaus/blob/master/touchpoint.png?raw=true)

## Käyttötapaukset

### Käyttötapaus 1 Työn tarkistaminen

#### Käyttäjäroolit Kuvataan käyttötapauksen käyttäjäroolit Roolin oikeudet

- Ohjaaja: Luku- ja kirjoitusoikeudet
- Yrittäjä: Luku- ja kirjoitusoikeudet
- Opiskelija: Lukuoikeudet
- Esitiedot/ehdot

- Järjestelmä kysyä tunnuksen ja salasanan käyttäjältä ja antaa sivun: oma opiskelijoille, oma ohjaajille ja oma yrittäjille. Opiskelija voi vain katsoa arvion, ohjaaja voi arvioida ja kirjoittaa kommentin ja yrittäjä voi kirjoittaa kommentin.

- Käyttäjä kirjaitua sisään JAMK:in tunnuksella ja järjestelmä näyttää sivun, jossa käyttäjä voi toimia. Ohjaaja ja yrittäjä voivat valita opiskelijan työn ja järjestelmä näyttää valistetu työn. Kun käyttäjä painaa nappia ja järjestelmä talentaa tiedot.

#### Käyttötapauksen kuvaus

- Käyttäjä kirjoittaa tunnuksen ja salasanan
- Järjestelmä tarkistaa niitä
- Järjestelmä hakee oikein sivun käyttäjälle
- Ohjaaja tarkistaa ja kirjoitaa kommentit, yrittäjä vain komentoida työn
- Käyttäjä hyväksyy muotokset
- Järjestelmä talentaa muutokset ja lähettää viestin opiskelijalle, että on arvio tai kommentti on työssä

#### Poikeus

Järjestelmä ilmoittaa käyttäjälle, että tunnuksissa on eroja. Järjestelmä pyytää käyttäjän syöttämään tunnukset uudelleen. Jos ei vieläkään toimi sitten pitää hakea uudet tunnukset JAMK:ista.

#### Lopputulos

Muutokset lähetty tietokannaan ja viesti lähetty opiskelijalle.

### Käyttötapaus 2 Työn muokkaminen

#### Käyttäjäroolit Kuvataan käyttötapauksen käyttäjäroolit Roolin oikeudet

- Ohjaaja: Lukuoikeudet
- Yrittäjä: Lukuoikeudet
- Opiskelija: Luku- ja kirjoitusoikeudet
- Esitiedot/ehdot

- Järjestelmä kysyä tunnuksen ja salasanan käyttäjältä ja antaa sivun: oma opiskelijoille, oma ohjaajille ja oma yrittäjille. Opiskelija voi ladata, muokata ja poistaa työn, ohjaaja ja yrittäjä voivat kirjoittaa kommentteja.

- Käyttäjä kirjaitua sisään JAMK:in tunnuksella ja järjestelmä näyttää sivun, jossa käyttäjä voi toimia. Opiskelija voi valita mitä tehdä: ladata, muokata tai poistaa työn, ja järjestelmä antaa sopivan sivun. Kun käyttäjä painaa nappia, järjestelmä talentaa tiedot.

#### Käyttötapauksen kuvaus

- Käyttäjä kirjoittaa tunnuksen ja salasanan
- Järjestelmä tarkistaa niitä
- Järjestelmä hakee oikein sivun käyttäjälle
- Käyttäjä valita mitä tehdä:ladata, muokata tai poistaa työn
- Järjestelmä antaa sopivan sivun
- Käyttäjä hyväksyy muotokset
- Järjestelmä talentaa muutokset ja lähettää vahvistusviesti

#### Poikeus

Järjestelmä ilmoittaa käyttäjälle, että tunnuksissa on eroja. Järjestelmä pyytää käyttäjän syöttämään tunnukset uudelleen. Jos ei vieläkään toimi sitten pitää hakea uudet tunnukset JAMK:ista.

#### Lopputulos

Muutokset lähetty tietokannaan ja vahvistusviesti lähetty sähköpostille. Ohjaaja ja yrittäjä voivat nähdä työn.

## Vaatimukset

### Toiminalliset vaatimukset

- Jokaiselle käyttäjälle pitää olla oma lomakke
- Toimiva työn ladaminen
- Toimiva työn muokkaminen
- Toimiva työn poistaminen
- Opiskelijan pitää osata nähdä arviot ja kommentit
- Toimiva työn katsominen ohaajalle ja tilaajalle
- Toimiva työn arvioidaminen ohjaajalle
- Toimiva työn kommentoidaminen ohaajalle ja tilaajalle
- Toimiva työn valitaminen ohaajalle ja tilaajalle
- Toimiva kirjaiduminen ulos kaikille


### Ei toiminalliset vaatimukset

- Vahvistus viesti työn muokkamisesta opiskelijalle
- Vahvistus viesti työn arviointista ohjaajalle
- Viesti opiskelijalle, kun hän sai uusi arvio tai kommentti
- Mahdollisuus katsoa monia töitä ohjaajalle ja tilaajalle
- On mahdollista nähdä milloin on tehty muutokset

### Ei toiminalliset turvavaatimukset 

- jos ihminen kirjoittaa väärä salasana kolme kertaa - hän ei pääse sisään ilman uutta salasanaa, jota voi saada vain JAMK:issa
- sähkpistille tulee vahvistusviesti, jos ohjaaja arvioida työn

### Ei toiminalliset suorituskykyvaatimukset

- Kirjaituminen sisään pitää olla ei pidempi, kuin 2 sekuntia
- Järjestelmän pitää osata käsittellä määritetty käyttäjin määrän

## Sovelluksen ominaisuudet

## Ominaisuus "Toiminta opiskelijoille"

### Kuvaus

Sivu, jossa opiskelija voi toimia opinäytetyön kanssa: ladata sen, mukata ja poistaa.

### Mahdolliset käyttäjätarinat (User Stories)

Käyttäjänä haluan, että sovellus toimii ilman virheita, koska opinäytetyö on tärkeä ja en halua hävitä tiedot.

![](https://github.com/K8760/testaus/blob/master/image.png?raw=true)

### Ominaisuuteen liittyvät toiminnalliset vaatimukset

- Oikea lomakke kirjaitumisen jälkeen
- Mahdollisuus ladata, muokata ja poistaa työn

### Ominaisuuteen liittävät ei-toiminnalliset vaatimukset

- Kirjäidu sisään ei pitää kestää enemmän kuin 2 sec
- Opinäytetyön muokkamisen vahvistusviesti pitää tulla sähköpostille, sekä viesti ohjaajan tai yrittäjän kommenteista

## Ominaisuus "Työn tarkastaminen ohjaajille"

### Kuvaus

Sivu, jossa ohjaaja voi katsoa, tarkistaa, arvioida ja kommentoida opiskelioiden töitä.

### Mahdolliset käyttäjätarinat (User Stories)

Käyttäjänä haluan, että töihin pääsyminen oli helppo ja nopea.

![](https://github.com/K8760/testaus/blob/master/ohjaaja.PNG?raw=true)

### Ominaisuuteen liittyvät toiminnalliset vaatimukset

- Oikea lomakke kirjaitumisen jälkeen
- Mahdollisuus katsoa, tarkistaa, arvioida ja kommentoida opiskelioiden töitä

### Ominaisuuteen liittävät ei-toiminnalliset vaatimukset

- Kirjäidu sisään ei pitää kestää enemmän kuin 2 sec
- Sähköpostille pitää tulla vahvistusviesti arviointista sekä kommenteista

## Ominaisuus "Työn katsominen yrittäjille"

### Kuvaus

Sivu, jossa opiskelija voi toimia opinäytetyön kanssa: ladata sen, mukata ja poistaa.

### Mahdolliset käyttäjätarinat (User Stories)

Käyttäjänä haluan, että on helppo päästä katsomaan opiskelioiden töitä.

![](https://github.com/K8760/testaus/blob/master/yritt%C3%A4j%C3%A4.PNG?raw=true)

### Ominaisuuteen liittyvät toiminnalliset vaatimukset

- Oikea lomakke kirjaitumisen jälkeen
- Mahdollisuus lukea ja komentoida opiskelioiden töitä

### Ominaisuuteen liittävät ei-toiminnalliset vaatimukset

- Kirjäidu sisään ei pitää kestää enemmän kuin 2 sec


## Palvelu MockUp-prototyyppi

[Mockup](https://www.fluidui.com/editor/live/preview/p_hlzGI9hk48Cmi5RN5Hv4vFPgNa0ULdzc.1487316716229)

## Testitapaukset

- [TT1](https://github.com/K8760/testaus/wiki/Testitapaus-1)
- [TT2](https://github.com/K8760/testaus/wiki/Testitapaus-2)
- [TT3](https://github.com/K8760/testaus/wiki/Testitapaus-3)
- [TT4](https://github.com/K8760/testaus/wiki/Testitapaus-4)
- [TT5](https://github.com/K8760/testaus/wiki/Testitapaus-5)