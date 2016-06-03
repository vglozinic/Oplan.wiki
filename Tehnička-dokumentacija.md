* [Korisnički zahtjevi](#1-korisnicki-zahtjevi)
* [Use-case dijagram](#2-use-case-dijagram)
* [Dijagrami aktivnosti](#3-dijagrami-aktivnosti)
* [Dijagrami slijeda](#4-dijagrami-slijeda)
* [Dijagram klasa](#5-dijagram-klasa)
* [ERA dijagram](#6-ERA-dijagram)
* [Skica](#7-skica)
* [Prototip](#8-prototip)

## 1. Korisnički zahtjevi (Vedran Gložinić)
Kako bismo što bolje simulirali naručioca odlučili smo na virtualoj ponudi za posao izdvojiti funkcionalnosti te sastaviti samo objašnjenje naručioca za zadani projekt.

**Klijent**: Ministarstvo Obrane Republike Hrvatske

**Predmet**:  Izrada aplikacije za vojno strateško planiranje

**Kratak opis**:

Aplikacija koju trebate izraditi treba omogućiti analitičarima i strategijskim stručnjacima unutar našeg ministarstva lakši i jednostavniji simulacijski pristup planiranju projekata. Naš posao vrti se oko tzv. planova napada koji su dokumenti uobičajno prikazani na strateškoj karti te prikazuju postrojbe, njihove tipove, vrste i pripadnost. Aplikacija treba biti u mogućnosti stvarati i prikazivati planove napada. Oni se trebaju moći snimiti i mijenjati ukoliko je to potrebno. Na svakom prikazu plana napada mogu se postavljati markeri i postrojbama pridružiti isti. Detaljnije o ovome ćemo vam naznačiti u točnim specifikacijama planova napada. Svaki plan treba animirano prikazati putanju kretanja te se treba moći ispisati izvještaj tog kretanja tj. tog plana napada. Podatci izvještaja također će biti dostavljeni u točnim specifikacijama izvještaja. Zbog toga što je naša aplikacija namjenjena za djelatnike vojnog kadra Republike Hrvatske treba biti zaštićena identifikacijskim podacima, koje će za djelatnike dodavati administrator. On također treba biti u mogućnosti mijenjati podatke o postrojbama ukoliko se promijeni struktura samih postrojbi kako bi se radilo s ažurnim podacima.

**Rok izrade**:  25. 6. 2016.

MORH

## 2. Use-case dijagram (Gabriel Ilić)
U virutalnom opisu projekta otkrili smo sedam funkcionalnosti:

* **Prikaz izvještaja** – potrebno je prikazati izvještaje o planu napada koji će se odnositi na sam plan ili na podatke koji budu dodatno dostavljeni od klijenta
* **Pokretanje animacije napad**a – isplanirani plan potrebno je moći pokrenuti tako da se postrojbe miču po zadanim rutama te se grafički prikazuje njihovo napredovanje
* **Rad s korisnicima** – otkrivene su dvije vrste korisnika, od kojih je jedna obični korisnici tj. djelatnici, analitičari, a druga je administrator koji daje pristup zaposlenicima
* **Kreiranje nove divizije** – administrator bi u aplikaciju trebao moći napraviti novu postrojbu koja će se moći odabrati u planiranju
* **Kreiranje novog plana** – glavna mogućnost aplikacije koja uključuje stvaranje novog plana napada i planiranje puteva postrojbi na strateškoj karti
* **Učitavanje postojećeg plana** – svaki spremljeni plan mora biti dostupan za učitavanje
* **Spremanje u bazu podataka** -  svaki planirani plan mora se moći spremiti 

<a href="http://i.imgur.com/KVj96pA.png">![Use Case dijagram](http://i.imgur.com/KVj96pA.png)</a>

**Opis dijagrama use-case**

Prema funkcionalnostima napravljen je use-case dijagram i prikazan je na slici 4. Korisnik koji može biti administrator ili obični korisnik tj. djelatnik prvo se u aplikaciju mora prijaviti. Administratoru su omogućene opcije rad s korisnicima i stvaranje nove divizije.  Obje opcije ne mogu se obaviti prije nego što se korisnik prijavi. Običan korisnik nakon prijave može birati spremljeni plan napada te ga prikazati u aplikaciji. On isto tako može učitati postojeći plan ili napraviti novi koji će popuniti sa potrebnim podacima. Njemu se u oba slučaja otvara plan napada koji može spremiti u bilo kojem trenutku. Po završetku planiranja za prikazani plan može se ispisati izvještaj i pokrenuti animacija napada koja grafički prikazuje kretanje korisnički postavljenih postrojbi po karti. 
## 3. Dijagrami aktivnosti (Marta Fiorencis)
### Kreiranje novog plana
<a href="http://imgur.com/MlBtgs9.png">![DA1](http://imgur.com/MlBtgs9.png)</a>
### Pokretanje animacije
<a href="http://i.imgur.com/aiZB6jm.png">![DA2](http://i.imgur.com/aiZB6jm.png)</a>
### Prikaži izvještaj
<a href="http://i.imgur.com/51TsyO3.png">![DA3](http://i.imgur.com/51TsyO3.png)</a>
### Kreiranje divizije
<a href="http://i.imgur.com/nJs5YnI.png">![DA4](http://i.imgur.com/nJs5YnI.png)</a>
### Dodavanje korisnika
<a href="http://i.imgur.com/MGfIDeA.png">![DA5](http://i.imgur.com/MGfIDeA.png)</a>
### Spremanje u bazu
<a href="http://i.imgur.com/GwVw6fN.png">![DA6](http://i.imgur.com/GwVw6fN.png)</a>
### Učitavanje plana
<a href="http://i.imgur.com/Y5SJZ4j.png">![DA7](http://i.imgur.com/Y5SJZ4j.png)</a>

## 4. Dijagrami slijeda (Vedran Gložinić)
### Dodavanje korisnika
<a href=http://i.imgur.com/xkfbP0W.png"">![DS1](http://i.imgur.com/xkfbP0W.png)</a>
### Kreiranje divizije
<a href="http://i.imgur.com/6IEQJV8.png">![DS2](http://i.imgur.com/6IEQJV8.png)</a>

## 5. Dijagram klasa (Marta Fiorencis, Gabriel Ilić)
<a href="http://i.imgur.com/8CNiPiD.jpg">![Dijagram klasa](http://i.imgur.com/8CNiPiD.jpg)</a>
## 6. ERA dijagram (Vedran Gložinić, Gabriel Ilić)
<a href="http://i.imgur.com/R53Qh6o.jpg">![ERA dijagram](http://i.imgur.com/R53Qh6o.jpg)</a>
## 7. Skica (Gabriel Ilić)
<a href="https://scontent-vie1-1.xx.fbcdn.net/hphotos-xla1/v/t35.0-12/13113354_1072033042817977_111209610_o.jpg?oh=7cc3d4907619daf7e5486b56320986b1&oe=57266EF5">![Skica](https://scontent-vie1-1.xx.fbcdn.net/hphotos-xla1/v/t35.0-12/13113354_1072033042817977_111209610_o.jpg?oh=7cc3d4907619daf7e5486b56320986b1&oe=57266EF5)</a>
## 8. Prototip (Marta Fiorencis)
<a href="https://www.youtube.com/watch?v=V6CqawfEe3o&feature=youtu.be" target="_blank">Poveznica na video prototipa</a>