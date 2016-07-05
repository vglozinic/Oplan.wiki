* [Ukratko o zadatku](#1-ukratko-o-zadatku)
* [Metodika razvoja](#2-metodika-razvoja)
* [Projektni tim](#3-projektni-tim)
* [Korišteni alati](#4-korišteni-alati)
* [Vremenski tijek](#5-vremenski-tijek)
  * [Popis aktivnosti](##popis-aktivnosti)
  * [Gantogram](##gantogram)
* [SCRUM metodika](#6-SCRUM-metodika)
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

## 3. Projektni tim (Gabriel Ilić)
| **Član**        | **Uloga**           | **Opis rada**  |
| ------------- |-------------| -----|
| Marta Fiorencis | Voditeljica i član razvojnog tima | Rad s planovima, Simulacija i animacija |
| Vedran Gložinić | Član razvojnog tima               | Rad s korisnicima, Rad s arsenalom |
| Gabriel Ilić    | Član razvojnog tima               | Rad s postrojbama, Rad s opremom |

Projektni tim sastoji se od tri člana. Svaki član ima svoj dio posla, zadatke i odgovornosti za određene funkcionalnosti. Marta Fiorencis napravit će implementaciju grafičkog prikaza karte koji zapravo određuje operativni plan. Osim toga, zadužena je za spremanje, mijenjanje i brisanje plana, kao i za kretanje postrojba po karti. Vedran Gložinić implementirat će rad s korisnicima i rad s arsenalom. To uključuje prikaz, izmjenu, brisanje i dodavanje novih stavki u ove elemente, a osim toga bit će napravljen izvještaj dnevnika rada za korisnike. Gabriel Ilić će implementirati rad s opremom i rad s postrojbama. Kao i prije, funkcionalnosti trebaju obuhvaćati prikaz, promjenu, brisanje i dodavanje stavki. Izvještaj koji će se generirati u ovim funkcionalnosti je izvještaj opreme po postrojbama. Svaki član tima radi svoje forme te je odgovoran za svoj dio koda.

## 4. Korišteni alati (Marta Fiorencis)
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

<a href="http://i.imgur.com/xThj6yK.png">![Aktivnosti](http://i.imgur.com/xThj6yK.png)</a>

Ovaj projekt se odvija u tri faze. One su vremenski raspoređene kroz 64 dana (Petak 25.3.2016. do Srijeda 22.6.2016.) te to uz vikende otprilike iznosi 90 dana. To znači da se približno radi 

tri mjeseca, svaki dan od 8:00 do 17:00 sa jednim satom pauze. Za svaku aktivnost na slici je prikazano vrijeme u danima, početak aktivnosti, kraj aktivnosti, aktivnosti koje se moraju 

završiti prije promatrane aktivnosti te prosječna cijena za tu aktivnost. Treba napomenuti da u ovo vrijeme ne rade svi na projektu, te će broj radnih sati biti manji. To će biti detaljnije 

objašnjeno i prikazano u nastavku.

Prva faza koja se mora obaviti je planiranje samog projekta. Bez toga radilo bi se neodgovorno i produktivnost ne bi bila na zadovoljavajućoj razini. Svaki projektni zadatak treba početi 

sastankom tima na kojem se predlažu moguće strategije, metodologije i daju se ideje kako pristupiti projektu. Svaki član tima treba prije sastanka pripremiti svoj pogled na sam projekt. Nakon 

toga slijedi pregled korisničkih zahtjeva. Da bi se projekt oradio kvalitetno, treba jako pažljivo proučiti što naručitelj od nas traži. Svaka neshvaćena točka mogla bi donjeti troškove i 

zastoje u izradi projekta. U ovoj fazi se moraju odrediti ključni zadaci te se oni raspodjeljuju po članovima. Za projekt se odabiru metode i alati, a zatim se izrađuju projektni i troškovni 

plan kako bi se mogli predstaviti naručitelju.

Druga faza obuhvaća samo modeliranje projekta. Promišljanje o zadatku nije dovoljno, pa se zbog toga moraju prije implementacije izraditi dijagrami. Ova faza zapravo uključuje izradu tehničke 

dokumentacije koja se sastoji od dijagrama slučajeva korištenja, slijeda, aktivnosti i klasa. Prije izrade trebaju se detaljno ponovo pregledati korisnički zahtjevi i prema njima napraviti ERA 

dijagram. Moguća je potreba kontaktiranja naručioca u slučaju da tim nije siguran oko određenih točaka u zahtjevima. Dokumentacija koja se izradila u prvoj fazi mora se ažurirati, a 

simuliranje sastanka s naručiteljom odrađuje se pomoću provjere prve faze na kolegiju. SQL skripta i popratna instalacija mora biti izrađena u ovoj fazi, a poslije toga se radi prototip i crta 

se skica grafičkog sučelja aplikacije.

Zadnja tj. treća faza sama je implementacija samog rješenja. Ona govori za sebe, u njoj se kodira i sastavlja aplikacija. Prije početka izrade modula potrebno je napisati važne algoritme i 

pseudokodove. Na implementaciji funkcionalnosti radi cijeli tim, te je ovo najduži i najzahtjevniji posao. Svaki od članova tima radi svoju funkcionalnost i pomaže te komunicira s ostalim 

članovima. Važno je da svaki član dobro zna što se događa s napretkom ostalih članova. U aplikaciju je prvo potrebno ugraditi forme koje će predstavljati korisničko sučelje. Nakon toga dolazi 

povezivanje s bazom i poslovna logika koja se onda ugrađuje u kod. Aplikacija po završetku izrade modula mora biti spojena, detaljno testirana i očišćena od bugova. Za to se daju dodatna dva 

tjedna kako bi se grubi moduli ispolirali do potpune funkcionalnosti. Kraj ove faze i projekta samoga označava završetak dokumentacije, zadnji sastanak tima i konačna isporuka. 

### Gantogram
<a href="http://i.imgur.com/cq4wwB2.png">![Gantogram](http://i.imgur.com/cq4wwB2.png)</a>

Ovaj dijagram predstavlja svaku aktivnost stavljenu u vremenski okvir te prikazanu na grafički način. U njoj se vide faze projekta, aktivnosti u fazama i resursi dodijeljeni fazama. Kao i u 

svakom poslu, postoje aktivnosti koje se ne mogu napraviti bez da se prije ne završe neke druge. Tako se npr. generiranje skripte ne može napraviti učinkovito ako nemamo funkcionalni i 

zadovoljavajući ERA model. Ovaj proces označen je strelicama koje pokazuju na aktivnosti, a tamnije osjenčana polja su vikendi koje ne ubrajamo u poslovno vrijeme.

## 6. SCRUM metodika

### Marta Fiorencis

### Vedran Gložinić

### Gabriel Ilić

## 7. Ponuda

## 8. Troškovi projekta 
<a href="http://i.imgur.com/vD0Ml5l.png">![Sati rada](http://i.imgur.com/vD0Ml5l.png)</a>

Ovdje su prikazani resursci, njihovo početno i završno vrijeme, te sati rada koji su im zadani. Resursi koje promatramo su ljudski resursi. Računala su ovdje samo kako bi prikazala količinu 

rada, te za njih nije uključena amortizacija i troškovi koje stvaraju. Sati koji su uloženi nisu jednaki za svakog člana tima zato jer su svakom članu date određene aktivnosti koje treba 

obaviti. Ove vrijednosti su približni pokazatelj koliko će sati svaki član tima uložiti na rad. Postoji mogućnost da će neki članovi tima u određenom razdoblju zbog nepredviđenih okolnosti 

biti spriječeni, pa će ostali morati preuzeti taj dio posla. Svi članovi tima isto tako ne rade uvijek skupa jer se neki poslovi preklapaju, pa i to utječe na odstupanje procijenjenog rada. 

Kao što znamo, stvarne vrijednosti se nikada ne mogu potpuno točno predvidjeti, no ovo je dovoljno blizu kako bi se mogao izraditi račun troškova. Najveći dio troškova se odnosi na izradu 

samog rješenja, tj. implementaciju aplikacije. Troškovi vezani za modeliranje i planiranje projekta su uglavnom ujednačeni.

Službeno vrijeme projekta su 64 radna dana. Ako u to vrijeme uključimo vikende to će iznositi približno 90 dana, tj. tri mjeseca. Satnica svakog radnika je 50,40 HRK, a zbrojeni sati u tih 90 

dana iznose za sve članove tima 1056 sati. Podijelimo li taj broj s brojem djelatnika, dobit ćemo da član tima u mjesecu radi otprilike 118 sati. To je niže od norme koja iznosi 176 sati po 

mjesecu, no pretpostavka je da se ne radi puno radno vrijeme na samo ovom projektu.

Pomnožimo li broj sati sa satnicom dobit ćemo iznos od 53,222.40 HRK, te je to iznos koji naručioc mora platiti za ovaj projekt pri isporuci. Za tri mjeseca rada, svaki član tima ostvaruje 

neto zaradu od 5913,60 HRK po mjesecu. Uzeći u obzir stopu prireza za Varaždinsku županiju te poreze koji su na snazi datuma 28.4.2016. ispada da će neto zarada za svakog člana tima mjesečno 

iznositi 4449,60 HRK, te ovo ne uračunava doprinose (izvor: www.rrif.hr). S obzirom da se prosječne plaće kreću između 8500.00 HRK i 9000.00 HRK (izvor: www.dzs.hr)  ovo je prihvatljiva cijena 

za manju količinu rada i stupanj iskustva koji članovi tima posjeduju.
