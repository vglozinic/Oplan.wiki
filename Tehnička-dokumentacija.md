* [Korisnički zahtjevi](#1-korisnicki-zahtjevi)
* [Use-case dijagram](#2-use-case-dijagram)
* [Dijagrami aktivnosti](#3-dijagrami-aktivnosti)
* [Dijagram klasa](#4-dijagram-klasa)
* [ERA dijagram](#5-ERA-dijagram)

## 1. Korisnički zahtjevi
Kako bismo što bolje simulirali naručioca odlučili smo prikazati virtualni upit za posao koji sadrži objašnjenje naručioca za zadani projekt.

**Klijent**: Ministarstvo Obrane Republike Hrvatske

**Predmet**:  Izrada aplikacije za vojno strateško planiranje

**Kratak opis**:

Aplikacija koju trebate izraditi treba omogućiti analitičarima i strategijskim stručnjacima unutar našeg ministarstva lakši i jednostavniji simulacijski pristup planiranju projekata. Naš posao 

vrti se oko tzv. planova napada koji su dokumenti uobičajno prikazani na strateškoj karti te prikazuju postrojbe, njihove tipove, vrste i pripadnost. Aplikacija treba biti u mogućnosti 

stvarati i prikazivati planove napada. Oni se trebaju moći snimiti i mijenjati ukoliko je to potrebno. Na svakom prikazu plana napada mogu se postavljati markeri i postrojbama pridružiti isti. 

Detaljnije o ovome ćemo vam naznačiti u točnim specifikacijama planova napada. Svaki plan treba animirano prikazati putanju kretanja te se treba moći ispisati izvještaj tog kretanja tj. tog 

plana napada. Podatci izvještaja također će biti dostavljeni u točnim specifikacijama izvještaja. Zbog toga što je naša aplikacija namjenjena za djelatnike vojnog kadra Republike Hrvatske 

treba biti zaštićena identifikacijskim podacima, koje će za djelatnike dodavati administrator. On također treba biti u mogućnosti mijenjati podatke o postrojbama ukoliko se promijeni struktura 

samih postrojbi kako bi se radilo s ažurnim podacima.

**Rok izrade**:  11. 7. 2016.

MORH

## 2. Use-case dijagram
U virutalnom opisu projekta osmislili smo osam slučajeva korištenja:

* **Prijava** – 
* **Rad s arsenalom** – 
* **Rad s opremom** – 
* **Rad s planovima** – 
* **Simulacija i animacija** – 
* **Rad s postrojbama** – 
* **Rad s korisnicima** - 
* **Prikaz izvještaja** - 

<a href="http://i.imgur.com/oKmH8dY.png">![Use Case dijagram](http://i.imgur.com/oKmH8dY.png)</a>

**Opis dijagrama use-case**

Prema funkcionalnostima napravljen je use-case dijagram i prikazan je na slici 4. Korisnik koji može biti administrator ili obični korisnik tj. djelatnik prvo se u aplikaciju mora prijaviti. 

Administratoru su omogućene opcije rad s korisnicima i stvaranje nove divizije.  Obje opcije ne mogu se obaviti prije nego što se korisnik prijavi. Običan korisnik nakon prijave može birati 

spremljeni plan napada te ga prikazati u aplikaciji. On isto tako može učitati postojeći plan ili napraviti novi koji će popuniti sa potrebnim podacima. Njemu se u oba slučaja otvara plan 

napada koji može spremiti u bilo kojem trenutku. Po završetku planiranja za prikazani plan može se ispisati izvještaj i pokrenuti animacija napada koja grafički prikazuje kretanje korisnički 

postavljenih postrojbi po karti. 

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
<a href="http://i.imgur.com/zijI2uH.png">![ERA dijagram](hhttp://i.imgur.com/zijI2uH.png)</a>