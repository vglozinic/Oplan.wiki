* [Korisnički zahtjevi](#1-korisnicki-zahtjevi)
* [Use-case dijagram](#2-use-case-dijagram)
* [Dijagrami](#3-dijagrami)
* [Dijagram klasa](#4-dijagram-klasa)
* [ERA dijagram](#5-ERA-dijagram)

## 1. Korisnički zahtjevi
Kako bismo što bolje simulirali naručioca odlučili smo prikazati virtualni upit za posao koji sadrži objašnjenje naručioca za zadani projekt.

**Klijent**: Ministarstvo Obrane Republike Hrvatske

**Predmet**:  Izrada aplikacije za vojno strateško planiranje

**Kratak opis**:

placeholder text

**Rok izrade**:  11. 7. 2016.

MORH

## 2. Use-case dijagram
U virutalnom opisu projekta osmislili smo osam slučajeva korištenja:

* **Prijava** – korisnik se mora prijaviti koristeći identificirajuće podatke kako bi mogao krenuti u rad s aplikacijom
* **Rad s arsenalom** – omogućuje prikaz arsenala po postrojbi ili opremi, omogućuje dodjelu opreme postrojbi te izmjenu i uklanjanje opreme iz arsenala
* **Rad s opremom** – omogućuje prikaz, dodavanje, izmjenu i brisanje opreme koja može biti dodjeljena nekoj od postrojba
* **Rad s planovima** – uključuje prikaz operacijskog plana na karti, spremanje plana, učitavanje postojećeg plana i postavljanje postrojba na kartu
* **Simulacija i animacija** – uključuje animaciju koja prikazuje kretanje postrojbi po njihovim putanjama te zapisuje njihovo konačno stanje na odredištu
* **Rad s postrojbama** – prikazuje sve postrojbe u obliku naziva vrste i tipa, moguće dodavanje, mijenjanje i brisanje postrojbe
* **Rad s korisnicima** - prikazuje sve trenutne korisnike i njihovu korisničku ulogu, moguće dodavanje, izmjena i brisanje korisnika
* **Prikaz izvještaja** - može biti generiran za dnevnik rada pojednog korisnika, popis opreme odabrane postrojbe i konačno stanje postrojbi pri završetku animacije

<a href="http://i.imgur.com/oKmH8dY.png">![Use Case dijagram](http://i.imgur.com/oKmH8dY.png)</a>

**Opis dijagrama use-case**

Korisnik se treba prijaviti kako bi koristio aplikaciju te ostale opcije neće biti dostupne ako prijava nije valjana. Svaki korisnik može raditi osnovne operacije pregleda, dodavanja, izmjene i brisanja nad opremom i arsenalom. Osim toga, korisnik može stvoriti novi operacijski plan i na njemu planirati akciju sa postrojbama postavljenim na kartu. Svaki plan korisnik može spremiti, učitati te mijenjati isplanirani plan akcije. Na planu je moguće pokrenuti simulaciju i animaciju ukoliko to korisnik želi, a za rezultate simulacije može se generirati izvještaj. Administrator uz navedene opcije može dodavati, mijenjati i brisati postrojbe koje se koriste u planovima te kojima se dodjeljuje oprema. Administracija korisnika također spada u ovu ulogu i nedostupna je običnim korisnicima. Za popis opreme i dnevnik rada korisnika moguće je generirati izvještaj ukoliko situacija to zahtjeva. 

## 3. Dijagrami
### Prijava (Vedran Gložinić)
<a href="http://i.imgur.com/DrZpDZv.png">![DA1](http://i.imgur.com/DrZpDZv.png)</a>

### Rad s arsenalom (Vedran Gložinić)
<a href="http://i.imgur.com/3brFGOC.png">![DA2](http://i.imgur.com/3brFGOC.png)</a>

### Rad s korisnicima (Vedran Gložinić)
<a href="http://i.imgur.com/LtGSBSe.png">![DA3](http://i.imgur.com/LtGSBSe.png)</a>

### Rad s postrojbama (Gabriel Ilić)

### Rad s opremom (Gabriel Ilić)

### Rad s planovima (Marta Fiorencis)

### Simulacija i animacija (Marta Fiorencis)

## 4. Dijagram klasa
<a href="http://i.imgur.com/8CNiPiD.jpg">![Dijagram klasa](http://i.imgur.com/8CNiPiD.jpg)</a>

## 5. ERA dijagram
<a href="http://i.imgur.com/zijI2uH.png">![ERA dijagram](http://i.imgur.com/zijI2uH.png)</a>