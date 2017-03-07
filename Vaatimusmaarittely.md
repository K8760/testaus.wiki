## Asiakastarina

Matias Kettunen on opiskelija. Hän aloitti opiskella -> Sai lopputyöaiheen -> Teki työn -> Työ oli tarkistettu vertaisella ja ohjaajilla -> työ on hyväksytty tai ei

## Sidosryhmät

- opiskelijat
- ohjajaat
- vastaajat
- asiakkaat

## Sidosryhmäkartta

![](https://github.com/K8760/testaus/raw/master/Untitled%20Diagram.png?raw=true)

## Asiakaspolku

![](https://i.imgur.com/M2C1Asx.png)

## Käyttötapaukset

#### Käyttäjäroolit Kuvataan käyttötapauksen käyttäjäroolit Roolin oikeudet

- Ohjaaja: Luku- ja kirjoitusoikeudet
- Yrittäjä: Luku- ja kirjoitusoikeudet
- Opiskelija: Lukuoikeudet
- Esitiedot/ehdot

Järjestelmä kysyä tunnuksen ja salasanan käyttäjältä ja antaa sivun: oma opiskelijoille, oma ohjaajille ja oma yrittäjille. Opiskelija voi vain katsoa arvion, ohjaaja voi arvioida ja kirjoittaa kommentin ja yrittäjä voi kirjoittaa kommentin.

Käyttäjä kirjaitua sisään JAMK:in tunnuksella ja järjestelmä näyttää sivun, jossa käyttäjä voi toimia. Ohjaaja ja yrittäjä voivat valita opiskelijan työn ja järjestelmä näyttää valistetu työn. Kun käyttäjä painaa nappia ja järjestelmä talentaa tiedot.

#### Käyttötapauksen kuvaus

- Käyttäjä kirjoittaa tunnuksen ja salasanan
- Järjestelmä tarkistaa niitä
- Järjestelmä hakee oikein sivun käyttäjälle
- Ohjaaja tarkistaa ja kirjoitaa kommentit, yrittäjä vain komentoida työn
- Käyttäjä hyväksyy muotokset
- Järjestelmä talentaa muutokset

#### Poikeus

Järjestelmä ilmoittaa käyttäjälle, että tunnuksissa on eroja. Järjestelmä pyytää käyttäjän syöttämään tunnukset uudelleen. Jos ei vieläkään toimi sitten pitää hakea uudet tunnukset JAMK:ista.

#### Lopputulos

- Muutokset lähetty tietokannaan ja viesti lähetty opiskelijalle.

- Käyttötiheys Kuvataan, kuinka usein käyttötapausta suoritetaan.

- Järjestelmää käyttää joka vuosi monta opiskelijaa, ohjaajaa ja yrittäjää.

## Sovelluksen ominaisuudet

- toiminta opiskelijoille
- työn takastaminen ohjaajille
- työn katsominen yrittäjille

## Mockup-toteukset

https://www.fluidui.com/editor/live/preview/p_hlzGI9hk48Cmi5RN5Hv4vFPgNa0ULdzc.1487316716229