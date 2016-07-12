* [Ukratko o zadatku](#1-ukratko-o-zadatku)
* [Metodika razvoja](#2-metodika-razvoja)
* [Projektni tim](#3-projektni-tim)
* [Korišteni alati](#4-korišteni-alati)
* [Vremenski tijek](#5-vremenski-tijek)
  * [Popis aktivnosti](##popis-aktivnosti)
  * [Gantogram](##gantogram)
* [SCRUM](#6-SCRUM)
* [Ponuda](#7-troskovi-projekta)
* [Troškovi projekta](#8-troskovi-projekta)

## 1. Ukratko o zadatku 
U ovom projektnom zadatku cilj je prepoznati i primjeniti metode i metodike razvoja programskog inžinjerstva na stvarnom primjeru. Programsko rješenje i projektna dokumentacija sadržavat će sve informacije vezane uz tehnike i postupke vezane uz razvoj projekta na kolegiju „Programsko Inžinjerstvo“. Naš zadatak bio je proučiti inžinjersku metodologiju te prema njoj osmisliti i razviti aplikaciju koja će simulirati isporučeno programsko rješenje za virtualnog kupca. Svaki korak našeg razvoja bit će detaljno i pravilno dokumentiram te potkrijepljen korisničkim pričama, dijagramima, izračunima i dokumentacijom. 

Tema našeg programskog rješenja bila je izrada aplikacije koja bi pojednostavljenim postrojbama simulirala kretanje postrojbi po bojnom polju i analizirala parametre tih postrojbi. Sporedna funkcija koja je osmišljena u sebi sadrži dodjelu opreme pojedinoj postrojbi i izvještaje za podatke koji su od interesa u našoj aplikaciji. Više o samim detaljima proizvoda biti će riječi kasnije.

Za svrhu projekta striktno smo podijelili uloge i odgovornosti u timu. Tim se sastoji od tri člana, a svaki ima zadatak koji mora biti gotov do zadanog roka. U sklopu projekta napravljen je projektni plan koji se sastoji od trošaka, vremenskog plana, ponude, opisa metodike i podjele rada među timovima. To je napravljeno kako bi se smanjilo vrijeme i utorašk resursa te se ostavilo više vremena za rješavanje potencijalnih problema koji bi mogli nastati tokom razvoja. Aplikacija je izrađena pomoću suvremenih alata poput Microsoft Office paketa i Visual Studia. Framework korišten u izradi je .NET Framework, a aplikacija je napravljena za operacijski sustav Windows, verzije 7, 8, 8.1 i 10.

## 2. Metodika razvoja 
Za svrhe ovog projekta odabrali smo aplikaciju koja je prilagođena akademskom okruženju, pa smo bili primorani simulirati kupca i njegove zahtjeve. Osim same aplikacije, važna je i popratna dokumentacije koja opisuje unutarnju logiku sustava koja nije vidljiva korisniku. To je važno kako bi se mogli otkriti kvarovi ukoliko se dogode, te kako bi projektanti mogli pregledati funkcionalnosti koje ih zanimaju. Informatička industrija se brzo mijenja te izrada aplikacija postaje važna za civino, ali i vojno tržište. U ovom sučaju slobodan izbor nam je dozvolio raditi aplikaciju za vojno tržište koja će prikazati naše sposobnosti i pomoći postizanju ishoda učenja. Zbog vremenskih i resursnih ograničenja ovu aplikaciju morali smo pojednostavniti pa će onda biti jednostavnija nego što bi bila da je rađena u pravom razvojnom okruženju.

Zadatak je bio napraviti aplikaciju koja bi vojnim analitičarima i strateškim stručnjacima pomogla u planiranju i pregledu vojnih akcija na stvarnim ili izmišljenim bojištima. Glavne funkcionalnosti aplikacije omogućavale bi korisnicima da proučavaju kako se postrojbe ponašaju u pojednostavljenom simuliranom okruženju. Prikaz ovih funkcionalnosti bio bi na interaktivnoj karti, a važno je napomenuti da ova aplikacija ne prikazuje stvarno stanje te prikazuje simulirano bojište koje korisnici mogu napraviti i promatrati.

Zbog veličine tima nije moguće odabrati projektnog menadžera te smo bili prisiljeni staviti sve članove u razvojni tim (Development Team). To znači da će članovi raditi svoje zadatke i pokušati komunicirati s ostalim članovima kako bi se funckcionalnosti odradile kako treba. Za ovaj projekt u dugoročnom obliku odabrali smo vodopadnu metodiku razvoja (Waterfall Development Process), a sam proces kodiranja bit će rađen agilnim pristupom poznatom kao SCRUM metodika. O samim detaljima SCRUM procesa za svaku funkcionalnosti biti će riječi u kasnijem poglavlju.

<a href="http://i.imgur.com/POZfkt4.png">![Vodopad](http://i.imgur.com/POZfkt4.png)</a>

## 3. Projektni tim
| **Član**        | **Uloga**           | **Opis rada**  |
| ------------- |-------------| -----|
| Marta Fiorencis | Voditeljica i član razvojnog tima | Rad s planovima, Simulacija i animacija |
| Vedran Gložinić | Član razvojnog tima               | Rad s korisnicima, Rad s arsenalom |
| Gabriel Ilić    | Član razvojnog tima               | Rad s postrojbama, Rad s opremom |

Projektni tim sastoji se od tri člana. Svaki član ima svoj dio posla, zadatke i odgovornosti za određene funkcionalnosti. Marta Fiorencis napravit će implementaciju grafičkog prikaza karte koji zapravo određuje operativni plan. Osim toga, zadužena je za spremanje, mijenjanje i brisanje plana, kao i za kretanje postrojba po karti. Vedran Gložinić implementirat će rad s korisnicima i rad s arsenalom. To uključuje prikaz, izmjenu, brisanje i dodavanje novih stavki u ove elemente, a osim toga bit će napravljen izvještaj dnevnika rada za korisnike. Gabriel Ilić će implementirati rad s opremom i rad s postrojbama. Kao i prije, funkcionalnosti trebaju obuhvaćati prikaz, promjenu, brisanje i dodavanje stavki. Izvještaj koji će se generirati u ovim funkcionalnosti je izvještaj opreme po postrojbama. Svaki član tima radi svoje forme te je odgovoran za svoj dio koda.

## 4. Korišteni alati
| **Ime alata**        | **Opis**           | 
| ---------------- |-------------| 
| Visual Paradigm | Program koji služi za modeliranje dijagrama korištenih u samom osmišljavanju i izradi projekta. | 
| Microsoft Visual Studio | .NET Razvojni okvir (Framework) za izradu same aplikacije pomoću programskog jezika C# i Windows Forms | 
| Microsoft SQL Server Management Studio | Program za izradu i održavanje baza podataka | 
| Microsoft Word 2016 | Alat za oblikovanje teksta | 
| GitHub klijent i web servis | Sustav za verzioniranje koda koji služi kako bi se naš rad jednostavno i brzo stavio na online repozitorij | 
| Microsoft Project 2016 | Alat koji služi za dizajniranje vremenskog i planskog dijela projekta te pomaže uskladiti zadatke i troškove | 

## 5. Vremenski tijek
Projekt bi se u pravilu trebao vremenski projektirati kako bi se zadovoljili svi rokovi i dostavio na datum isporuke. Na prikazanom gantogramu vide se aktivnosti koje su se izvodile tijekom rada na ovom projektu. Budući da je projekt rađen vodopadnom metodikom razvoja, jedna aktivnost će se odviti neposredno prije druge, no to ne isključuje istovremeni rad članova tima. To je pogotovo istinito u SCRUM dijelu implementiranja funkcionalnosti gdje svaki član tima kodira svoj dio posla. Sve aktivnosti imaju označene aktivnosti koje se moraju dogoditi kako bi ona dogodila. Na ovaj način se pokušava smanjiti vrijeme rada, bolje organizirati izradu projekta i raspodjelu resursa.

### Popis aktivnosti

<a href="http://i.imgur.com/hPw5jeG.png">![Aktivnosti](http://i.imgur.com/hPw5jeG.png)</a>

Projekt se odvija u tri faze koje su raspoređene kroz 64 dana (25.3.2016. do 22.6.2016.) te uz vikende to vrijeme iznosi oko 90 dana. Radi se tri mjeseca svaki dan od 8:00 do 17:00 sa jednim satom pauze. Za svaku aktivnost prikazano je vrijeme u danima, početak i kraj aktivnosti, prosječna cijena i tko ihb radi. Treba napomenuti da u radno vrijeme ne rade svi te će broj radnih sati biti manji (objašnjeno u troškovima projekta).

Prva faza uključuje planiranje projekta. Bez pravilnog planiranja posao bi bio neproduktivan i neorganiziran. Svaki projektni zadatak počinje sastankom tima na kojem se predlažu rješenja i ideje kako pristupiti projektu. Prije toga potrebno je pregledati korisničke zahtjeve koje treba pažljivo proučiti kako kasnije u projektu ne bi bilo problema te kako bi posao bio kvalitetno napravljen. Svaka krivo shvaćena točka mogla bi donjeti troškove i zastoje u izradi projekta. U ovoj fazi se moraju odrediti ključni zadaci i raspodjeliti po članovima. Za projekt se odabiru metode i alati, a zatim se izrađuju projektni i troškovni plan kako bi se ponuda mogla predstaviti naručitelju.

Druga faza obuhvaća modeliranje projekta. Prije implementacije, treba se promisliti o zadatku i izraditi dijagrami koji će predstavljati funkcionalnost sustava. U ovoj fazi se radi tehnička dokumentacija koja se sastoji od dijagrama slučajeva korištenja, klasa, slijeda, aktivnosti i ERA dijagrama. Nakon toga se treba ažurirati dokumentacija i odlučiti koji će podaci biti ispunjeni u bazi podataka. Na kraju se radi implementira baza podataka na udaljenom poslužitelju, radi se protorip i crta se skica grafičkog sučelja aplikacije. Ovo završava modeliranje projekta te se tim ponovno sastaje kako bi počela implementacija.

Treća faza je implementacija programskog rješenja. U njoj se kodira i sastavlja aplikacija. Na početku ove faze pišu se algoritmi i pseudokodovi koji će biti korišteni u implementiranju funkcionalnosti. Svaki član tima zatim ide implementirati svoje funkcionalnosti čija izrada traje otprilike tjedan dana i radi se pomoću SCRUM razvoja. Najčešći način je izrada formi pa zatim kodiranje poslovne logike, no to će biti detaljnije objašnjeno u poglavlju SCRUM. Po završetku izrade funkcionalnosti se moraju spojiti te aplikacija mora biti detaljno testirana i bez bugova. Kraj izrade projekta završava sastankom tima i konačnom isporukom.

### Gantogram
<a href="http://i.imgur.com/afAv6HK.png">![Gantogram](http://i.imgur.com/afAv6HK.png)</a>

Ovaj dijagram prikazuje svaku aktivnost i njezin naziv stavljenu u vremenski okvir u grafičkom obliku. U njemu se vide faze projekta, aktivnosti po fazama i resursi dodijeljeni svakoj aktivnosti. Postoje aktivnosti koje se ne mogu napraviti bez da završe neke druge prije toga. Npr. izrada baze podataka ne može započeti ukoliko nemamo odgovarajući ERA model. Svaki pravokutnik označuje jednu aktivnost sa vremenskim razmakom od počeka do završetka, a tamnije osjenčana polja su vikendi koje ne ubrajamo u uobičajno poslovno vrijeme.

## 6. SCRUM

SCRUM je naziv za agilni pristup razvoju softwarea. Kako bi lakše uskladili rad i zahtjeve korisnika, SCRUM koristi nekoliko važnih stavaka koje poboljšavaju produktivnost te u svakoj iteraciji daju proizvod koji se može isporučiti. 

Svaki korisnički zahtjev u SCRUM-u se tretira kao „Korisnička priča“. Funkcionalnosti su tako scenariji koji naručioc daje nama kako bi mu što točnije napravili proizvod. Kolekcija korisničkih priča zove se Product Backlog, što je skupina svih funkcionalnosti tj. korisničkih priča koje naručioc želi vidjeti u svojoj aplikaciji. U ovom projektu zbog male veličine svaki od članova tima ima sve uloge SCRUM procesa te zapravo virtualizira SCRUM tim.

Release Backlog je početni element SCRUM iteracije. On sadrži prioritet i vrijeme potrebno za svaki dio funkcionalnosti koji treba biti implementiran u trenutnoj verziji. Svaka iteracija se naziva Sprint, što označava vrijeme potrebno da se implementira određen broj korisničkih priča. Dio korisničkih priča koje su u označenom Sprintu se naziva Sprint Backlog.

Kod nas će Daily Scrum biti kratak opis rada koji se dogodilo u tom danu. Na kraju se treba napraviti Sprint Review koji opisuje aplikaciju napravljenu u prethodnom Sprintu. Završetak Sprinta označuje se sa izdanjem koje sadrži sve korisničke priče zadane za taj dio vremena. 

<a href="http://i.imgur.com/OLdNue2.png">![SCRUM](http://i.imgur.com/OLdNue2.png)</a>
(Izvor: https://en.wikipedia.org/wiki/Scrum_(software_development))



### Marta Fiorencis

### Vedran Gložinić

**PRODUCT BACKLOG**<br>
Ovdje su prikazane korisničke priče za funkcionalnosti rad s korisnicima i rad s arsenalom.

KP1: Želimo moći pregledati sve korisnike u našoj aplikaciji. (8h)<br>
KP2: Želimo biti u mogućnosti dodati običnog korisnika ili administratora. (4h)<br>
KP3: Korisnik se treba moći izmjeniti, no ne smije zaključati aplikaciju. (4h)<br>
KP4: Treba moći obrisati korisnika i njegov izvještaj ako on postoji. (4h)<br>
KP5: Za svakog korisnika treba biti moguće prikazati njegov dnevnik rada. (8h)<br>
KP6: Arsenal se treba moći prikazati i filtrirati po opremi ili po postrojbama. (8h)<br>
KP7: Treba biti moguće dodijeliti opremu odabranoj postrojbi. (8h)<br>
KP8: Svakoj postrojbi mora se moći promijeniti zamijeniti odabrana oprema. (4h)<br>
KP9: Postrojbi se mora moći izbrisati dodjele opreme ako se ona ukine. (4h)<br>
KP10: Detalji opreme trebaju se moći prikazati u zasebnom čitaču teksta. (8h)<br>

**SPRINT 1 (5 dana)**<br>
U ovaj Release Backlog uključene su korisničke priče 1-5 te implementiraju rad s korisnicima.

**Daily SCRUM:**<br>
Dan 1 – Završen je prikaz korisnika i napravljene su sve forme za prikaz i unos / izmjenu<br>
Dan 2 – Implementirano dodavanje i mijenjanje korisnika, nije još testirano u potpunosti<br>
Dan 3 – Napravljena forma za izvještaj, implementirana provjera i brisanje izvještaja<br>
Dan 4 – Dodano brisanje korisnika, uspješno testirano mijenjanje, brisanje i dodavanje<br>
Dan 5 – Izvještaj izrađen i spojen sa glavnom formom, završetak rada s korisnicima<br>

**Sprint Review:**<br>
Napravljene su forme za pregled te dodavanje / izmjenu korisnika, a izvještaj se može generirati za onog korisnika koji ima promjene u dnevniku rada. Korisnici se mogu pregledavati, mijenjati, dodavati i brisati te se mijenjanje ne može napraviti za trenutno prijavljenog korisnika. 
 
**SPRINT 2 (5 dana)**<br>
U ovaj Release Backlog uključene su korisničke priče 6-10 te implementiraju rad s arsenalom.

**Daily SCRUM:**<br>
Dan 1 – Napravljeno filtriranje i prikaz arsenala po zadanom filteru te uspješno testirano<br>
Dan 2 – Implementirana dodjela, izmjena dodjele te brisanje dodjele određene stavke arsenala<br>
Dan 3 – Uspješno testiranje dodjele, izmjene i brisanja, napravljen predložak za čitač teksta<br>
Dan 4 – Završen i uređen čitač teksta za pojedinu opremu, uspješno testiran te uklopljen u prikaz<br>
Dan 5 – Funkcionalnosti spojene, uspješno testirane i završen rad s arsenalom<br>

**Sprint Review:**<br>
Napravljene su forme za pregled, unos / izmjenu te opis opreme. Oprema se može dodjeliti postrojbi, izmjeniti ili obrisati. Prikaz se može filtrirati po opremi ili postrojbi, a detaljniji opis se može pregledati u čitaču teksta. Font i veličina fonta za odabrani opis mogu biti promijenjeni po želji. 

**BURNDOWN CHART**
<a href="http://i.imgur.com/bXwHqEf.png">![Burndown Chart](http://i.imgur.com/bXwHqEf.png)</a>

### Gabriel Ilić

**PRODUCT BACKLOG**<br>
U product backlog-u ću prikazati korisničke priče vezane uz rad s postrojbama i rad s opremom.

KP1: Administrator treba moći vidjeti popis svih postrojbi iz baze podataka. (3h)<br>
KP2: Administratoru treba biti omogućeno dodavanje novih postrojbi. (4h)<br>
KP3: Administrator treba moći izmijeniti odabranu postrojbu, pri čemu se provjerava da nakon izmjene ne postoji preklapanje s nekom postojećom postrojbom. (6h)<br>
KP4: Administratoru treba biti omogućeno brisanje posrtojbi, ali samo ako se odabrana postrojba ne nalazi ni na jednom planu i nije joj dodijeljena nijedna oprema. (5h)<br>
KP5: Administrator može vidjeti izvještaj koji prikazuje koju opremu posjeduje odabrana postrojba. (4h)<br>
KP6: Korisnik treba moći vidjeti popis vojne opreme. (3h)<br>
KP7: Korisniku treba biti omogućeno dodavanje nove vojne opreme. (4h)<br>
KP8: Korisnik treba moći izmijeniti odabranu vojnu opremu, s tim da nakon izmjene ne smije doći do preklapanja s postojećom opremom. (5h)<br>
KP9: Korisniku treba biti omogućeno brisanje vojne opreme, ali samo ako odabrana oprema nije dodijeljena nijednoj postrojbi. (4h)<br>
KP10: Korisnik može vidjeti statistički prikaz vojne opreme po zemljama u obliku grafa. (6h)<br>

**SPRINT 1 (5 dana)**<br>
Ovaj Release Backlog uključuje prvih 5 korisničkih priča, pri čemu obuhvaća funkcionalnost vezanu uz rad s postrojbama.

**Daily SCRUM:**<br>
1. dan – Napravljen je dizajn formi i implementirana je mogućnost prikaza svih postrojbi<br>
2. dan – Implementirana je i testirana funkcionalnost dodavanja novih postrojbi<br>
3. dan – Implementirane su mogućnosti izmjene i brisanja postrojbi<br>
4. dan – Napravljen je dizajn forme te dataset za izvještaj, u potpunosti je testiran CRUD za rad s postrojbama<br>
5. dan – Implementirana je i testirana funkcionalnost vezana uz prikaz izvještaja<br>

**Sprint Review:**<br>
Napravljene su forme i implementirane funkcionalnosti koje omogućuju CRUD za rad s postrojbama, pri čemu su te opcije u aplikaciji vidljive samo administratorima. Također je implementiran i izvještaj koji služi za prikaz opreme po postrojbama.

**SPRINT 2 (5 dana)**<br>
Ovaj Release Backlog uključuje korisničke priče 6 - 10, pri čemu obuhvaća funkcionalnost vezanu uz rad s opremom.

**Daily SCRUM:**<br>
1. dan – Napravljen je dizajn formi i implementirane su mogućnosti prikaza i dodavanja vojne opreme<br>
2. dan – Implementirane su mogućnosti izmjene i brisanja vojne opreme<br>
3. dan – U potpunosti je testiran CRUD za rad s opremom te je napravljen dizajn forme za prikaz statistike<br>
4. dan – Implementirana je funkcionalnost za statistički prikaz podataka u obliku grafa<br>
5. dan – Izmijenjen je dizajn i testirana funkcionalnost za prikaz statistike<br>

**Sprint Review:**<br>
Napravljene su forme i implementirane funkcionalnosti koje omogućuju CRUD za rad s opremom, pri čemu su navedene opcije dostupne administratorima i običnim korisnicima. Osim toga, implementiran je i statistički prikaz vojne opreme po zemljama u obliku grafa.

## 7. Ponuda

<a href="http://i.imgur.com/VmfWzJY.png">![Ponuda](http://i.imgur.com/VmfWzJY.png)</a>

## 8. Troškovi projekta 

**Ljudski resursi**: Marta Fiorencis, Vedran Gložinić, Gabriel Ilić

**Materijalni resursi**: Računalo 1 (PC), Računalo 2 (Laptop), Računalo 3 (PC), Računalo 4 (Laptop)

Kako bismo odredili troškove projekta, moramo promatrati resurse koji sudjeluju u izradi. Resurse koje smo mi prikazali su ljudski resursi i računala. Treba napomenuti da za računala nije prikazana amortizacija i troškovi licenci. Sati svakog člana tima variraju zbog mogućnosti da će određeni članovi tima u neko vrijeme biti spriječeni pa će ostali članovi trebati preuzeti taj dio posla. Članovi ne rade svi u isto vrijeme, pa i to utječe na odstupanje procijenjenog vremena rada.

Točne vrijednosti ne mogu se uvijek apsulutno izračunati, no znamo da se najveći dio troškova odnosi na izradu samog programskog rješenja. Troškovi vezani za modeliranje i planiranje projekta su većinom ujednačeni. Službeno vrijeme izrade projekta je 64 dana. Ukljućujući vikende to ispada približno 90 dana ili tri mjeseca. Satnica svakog radnika je 50,40 HRK, a zbrojeni sati u to vrijeme za sve članove tima iznose 1328 sati. Taj broj podijeljen sa brojem djelatnika iznosi približno 148 sati mjesečno. To je niže od standardne norme koja iznosi 176 sati po mjesecu, no pretpostavka je da se ne radi puno radno vrijeme.

Pomnožimo li broj sati sa satnicom dobit ćemo iznos od 66.931,20 HRK bez poreza za naručioca. Za tri mjeseca rada, svaki član tima ostvaruje neto zaradu od 7436,80 HRK po mjesecu. Uzeći u obzir stopu prireza za Varaždinsku županiju te poreze koji su na snazi datuma 28. 4. 2016. ispada da će neto zarada za svakog člana tima mjesečno iznositi 5595,00 HRK bez doprinosa (izvor: www.rrif.hr). S obzirom da se prosječne plaće kreću između 8500.00 HRK i 9000.00 HRK (izvor: www.dzs.hr) ovo je prihvatljiva cijena za manju količinu rada i stupanj iskustva koji članovi tima posjeduju.

