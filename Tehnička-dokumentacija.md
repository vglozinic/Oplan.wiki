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

Aplikacija koju trebamo je namjenjena analitičarima i strategijskim stručnjacima unutar našeg gospodarstva za lakše vizualiziranje i pojednostavljeni prikaz simuliranju operacijskih planova. Ti planovi su dokumenti koji na strateškoj karti prikazuju postrojbe, njihov tip i vrstu te pripadnost. Aplikacije treba biti u mogućnosti stvarati takve planove te se na njima mora moći planirati operacija. Isti se moraju moći spremiti kako bi se kasnije pregledavali ili mijenjali. Na svakom planu mora biti moguće postaviti postrojbe i njihove putanje po bojištu. Animacija potpomognuta indeksima brzine i izdržljivosti treba biti implementirana kao vizualni prikaz kretanja. Podaci na temelju kojih će se generirati izvještaj o planu bit će dostavljeni. 

Svaka postrojba može imati jedan model opreme. Postrojbe su u ovakom pojednostavljenom modelu prikazane kao spoj vrste i tipa te nemaju ime. Zbog toga im se može dodjeliti oprema koji najčešće sve postrojbe takvog tipa i vrste imaju na bojnom polju. Trebamo moći dodjeliti opremu postrojbi kako bi znali što prosječna takva postrojba posjeduje. Pošto je naša aplikacija namjenjena za djelatnike vojnog kadra Republike Hrvatske, mora biti zaštićena identifikacijskim podacima koje će za djelatnike dodjeljivati administrator. On također mora biti u mogućnosti mijenjati podatke po postrojbama ukoliko se promjeni struktura organizacije Hrvatske Vojske.


**Rok izrade**:  11. 7. 2016.

MORH

## 2. Use-case dijagram
U virtualnom opisu projekta osmislili smo devet slučajeva korištenja:

* **Prijava** – korisnik se mora prijaviti koristeći identificirajuće podatke kako bi mogao krenuti u rad s aplikacijom
* **Rad s arsenalom** – omogućuje prikaz arsenala po postrojbi ili opremi, omogućuje dodjelu opreme postrojbi te izmjenu i uklanjanje opreme iz arsenala
* **Rad s opremom** – omogućuje prikaz, dodavanje, izmjenu i brisanje opreme koja može biti dodjeljena nekoj od postrojba
* **Rad s planovima** – uključuje prikaz operacijskog plana na karti, spremanje plana, učitavanje postojećeg plana i postavljanje postrojba na kartu
* **Simulacija i animacija** – uključuje animaciju koja prikazuje kretanje postrojbi po njihovim putanjama te zapisuje njihovo konačno stanje na odredištu
* **Rad s postrojbama** – prikazuje sve postrojbe u obliku naziva vrste i tipa, moguće dodavanje, mijenjanje i brisanje postrojbe
* **Rad s korisnicima** - prikazuje sve trenutne korisnike i njihovu korisničku ulogu, moguće dodavanje, izmjena i brisanje korisnika
* **Prikaz izvještaja** - može biti generiran za dnevnik rada pojednog korisnika, popis opreme odabrane postrojbe i konačno stanje postrojbi pri završetku animacije
* **Statistika** - prikazana za količinu vojne opreme za pojedine zemlje

<a href="http://i.imgur.com/ug90WFD.png">![Use Case dijagram](http://i.imgur.com/ug90WFD.png)</a>

**Opis dijagrama use-case**

Korisnik se treba prijaviti kako bi koristio aplikaciju te ostale opcije neće biti dostupne ako prijava nije valjana. Svaki korisnik može raditi osnovne operacije pregleda, dodavanja, izmjene i brisanja nad opremom i arsenalom. Osim toga, korisnik može stvoriti novi operacijski plan i na njemu planirati akciju sa postrojbama postavljenim na kartu. Svaki plan korisnik može spremiti, učitati te mijenjati isplanirani plan akcije. Na planu je moguće pokrenuti simulaciju i animaciju ukoliko to korisnik želi, a za rezultate simulacije može se generirati izvještaj. Administrator uz navedene opcije može dodavati, mijenjati i brisati postrojbe koje se koriste u planovima te kojima se dodjeljuje oprema. Administracija korisnika također spada u ovu ulogu i nedostupna je običnim korisnicima. Za popis opreme i dnevnik rada korisnika moguće je generirati izvještaj ukoliko situacija to zahtjeva. Dodatna opcija je i statistički prikaz količine vojne opreme po zemljama u obliku grafa.

## 3. Dijagrami
### Prijava (Vedran Gložinić)
<a href="http://i.imgur.com/DrZpDZv.png">![DA1](http://i.imgur.com/DrZpDZv.png)</a>

### Rad s arsenalom (Vedran Gložinić)
<a href="http://i.imgur.com/3brFGOC.png">![DA2](http://i.imgur.com/3brFGOC.png)</a>

### Rad s korisnicima (Vedran Gložinić)
<a href="http://i.imgur.com/LtGSBSe.png">![DA3](http://i.imgur.com/LtGSBSe.png)</a>

### Rad s postrojbama (Gabriel Ilić)
<a href="http://i.imgur.com/WsMl9px.png">![DA4](http://i.imgur.com/WsMl9px.png)</a>

### Rad s opremom (Gabriel Ilić)
<a href="http://i.imgur.com/eMaSoRW.png">![DA5](http://i.imgur.com/eMaSoRW.png)</a>

### Izvještaj (Marta Fiorencis)
<a href="http://tinypic.com?ref=11jbuqu" target="_blank"><img src="http://i68.tinypic.com/11jbuqu.jpg" border="0" alt="Image and video hosting by TinyPic"></a>
### Simulacija i animacija (Marta Fiorencis)
<a href="http://tinypic.com?ref=xefw1z" target="_blank"><img src="http://i63.tinypic.com/xefw1z.png" border="0" alt="Image and video hosting by TinyPic"></a>
## 4. Dijagram klasa
<a href="http://i.imgur.com/69AXpze.png">![Dijagram klasa](http://i.imgur.com/69AXpze.png)</a>

## 5. ERA dijagram
<a href="http://i.imgur.com/zijI2uH.png">![ERA dijagram](http://i.imgur.com/zijI2uH.png)</a>