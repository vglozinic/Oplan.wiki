* [Ukratko o zadatku](#1-ukratko-o-zadatku)
* [Metodika razvoja](#2-metodika-razvoja)
* [Projektni tim](#3-projektni-tim)
* [Korišteni alati](#4-korišteni-alati)
* [Vremenski tijek](#5-vremenski-tijek)
  * [Popis aktivnosti](##popis-aktivnosti)
  * [Gantogram](##gantogram)
* [Troškovi projekta](#6-troskovi-projekta)

## 1. Ukratko o zadatku
U ovom projektnom zadatku cilj je prepoznati i ostvariti faze razvoja programskog rješenja na stvarnom primjeru. Ova projektna dokumentacija sadržat će sve informacije vezane uz metode, tehnike i postupke vezane uz razvoj sustava na kolegiju „Programsko Inžinjerstvo“. Naš zadatak bio je razviti aplikaciju koja će simulirati isporučeno rješenje pravog kupca. To znači da svaki korak naše izrade moramo detaljno i pravilno dokumentirati kako bi razvojni inžinjeri te korisnici naše aplikacije mogli detaljno saznati postupak izrade.  

Cilj našeg projekta je izraditi aplikaciju koja bi uz simulirano kretanje jedinica na bojnom polju omogućavala stvaranje jedinstvenog plana napada te analizirala uspjeh, neuspjeh te rute napadnog područja. Više o samim ciljevima projekta biti će riječi kasnije.

Za svrhu projekta podijelili smo uloge u timu. Naš tim se sastoji od tri člana, te svaki ima zadatak i rok za završetak istog. Osim toga, napravili smo projektni plan koji se sastoji od trošaka projekta, vremenskog plana projekta, plana podjele rada te približnog izračuna potreba resursa. Projekt smo izradili pomoću modernih alata koji uključuju Microsoft Office paket, Visual Studio tj. .NET framework te ostalim alatima potrebnim za izradu ovog projekta.

## 2. Metodika razvoja
Za svrhe ovog seminara izabrali smo temu na kojoj će se temeljiti naša aplikacija. Pošto je ovo akademsko okruženje, primorani smo simulirati kupce i njihove zahtjeve. Međutim, to nas ne sprječava da pomoću određnih metoda pristupimo izradi aplikacije. Osim same aplikacije, važna je i popratna dokumentacija. Ona opisuje unutrašnju logiku sustava koja nije vidljiva na površinskoj razini. Kako se informatička industrija mijenja, izrada aplikacija postaje sve važnije za civilno, a i za vojno tržište. Mi smo u ovom slučaju, pošto smo imali slobodan odabir, odabrali manje vojno tržište te odlučili za njega razviti aplikaciju.

Naš zadatak bio je napraviti aplikaciju koja bi vojni analitičarima i strateškim stručnjacima pomogla u planiranju i pregledu vojnih akcija na stvarnim ili izmišljenim bojištima. Funkcionalnosti aplikacije omogućavale bi korisnicima da proučavaju kako se određene jedinice i postrojbe ponašaju u simuliranom okruženju pomoću predefiniranih parametara. U to se uključuju faktori poput brzine, izdržljivosti, namjene i terena na kojem se akcija odvija. Treba napomenuti da ova aplikacija ne prikazuje stvarno stanje, nego simulira bojište koje analitičari mogu prenjeti i iskoristiti u pravoj situaciji.

Kod izrade ovog projekta podijelili smo uloge. Zbog vrste tj. veličine tima nije moguće odabrati pravog vođu tima, pa smo bili prisiljeni postaviti sve članove u razvojni tim (Development Team). To znači da će svi članovi raditi određene zadatke, no niti jedan sam član neće biti voditelj tj. samo nadgledati druge članove. Za ovaj projekt odabrali smo vodopadnu metodu razvoja (Waterfall Development Process). 

![Vodopad](http://i.imgur.com/POZfkt4.png)

## 3. Projektni tim
| **Član**        | **Uloga**           | **Opis rada**  |
| ------------- |-------------| -----|
| Marta Fiorencis | Voditeljica i član razvojnog tima | Prikaz izvještaja, pokretanje animacije napada |
| Vedran Gložinić | Član razvojnog tima               | Rad s korisnicima, kreiranje nove divizije     |
| Gabriel Ilić    | Član razvojnog tima               | Kreiranje novog plana, učitavanje postojećeg plana, spremanje u bazu |

Projektni tim sastoji se od tri člana. Marta Fiorencis voditeljica je tima te će imati glavnu ulogu u implementaciji grafičkog prikaza karte te simulacije tj. kretanja objekata na karti. Član razvojnog tima Vedran Gložinić implementirati će izvješća za analize simulacije te testirati i debugirati aplikaciju kada je završena. Član razvojnog tima Gabrijel Ilić će izraditi forme po naloženju dizajna kolege Gložinića, te će spojiti bazu podataka sa aplikacijom. Ove uloge su okvirne u općenitom smislu riječio, te će si kao i u pravim timovima članovi pomagati jedni drugima. 

## 4. Korišteni alati
| **Ime alata**        | **Opis**           | 
| ----------------|-------------| 
| Visual Paradigm | Program koji služi za modeliranje dijagrama korištenih u samom osmišljavanju i izradi projekta. | 
| Microsoft Visual Studio | .NET Razvojni okvir (Framwork) za izradu same aplikacije pomoću programskog jezika C# i Windows Forms | 
| Microsoft SQL Server    | Program za izradu i održavanje baze podataka | 
| Microsoft Word 2016 | Alat za oblikovanje teksta | 
| GitHub klijent i web servis | Sustav za verzioniranje koda koji služi kako bi se naš rad jednostavno i brzo uskladio bez poteškoća neispravnih verzija | 
| Microsoft Project 2016    | Alat koji služi za dizajniranje vremenskog i planskog dijela projekta te pomaže uskladiti zadatke i troškove | 

## 5. Vremenski tijek
Svaki projekt treba se vremenski dizajnirati kako se ne bi odužio i kako bi sxe isporučio na vrijeme. Na prikazanom gantogramu vide se aktivnosti koje će se izvoditi tijekom rada ovog tima. Pošto je ovaj projekt rađen vodopadnom metodom razvoja, jedna aktivnost će se odviti neposretno prije druge, no moguće je da će doći do preklapanja u nekim dijelovima. To se događa zato jer jedan dio posla koji je preduvjet za slijedeći može odmah početi, te ne treba čekati nešto što se još odvija. Na taj način se smanjuje vrijeme rada i raspodjeljuju se resursi.

![Aktivnosti](http://i.imgur.com/xThj6yK.png)

Ovaj projekt se odvija u tri faze. One su vremenski raspoređene kroz 64 dana (Petak 25.3.2016. do Srijeda 22.6.2016.) te to uz vikende otprilike iznosi 90 dana. To znači da se približno radi tri mjeseca, svaki dan od 8:00 do 17:00 sa jednim satom pauze. Za svaku aktivnost na slici je prikazano vrijeme u danima, početak aktivnosti, kraj aktivnosti, aktivnosti koje se moraju završiti prije promatrane aktivnosti te prosječna cijena za tu aktivnost. Treba napomenuti da u ovo vrijeme ne rade svi na projektu, te će broj radnih sati biti manji. To će biti detaljnije objašnjeno i prikazano u nastavku.

Prva faza koja se mora obaviti je planiranje samog projekta. Bez toga radilo bi se neodgovorno i produktivnost ne bi bila na zadovoljavajućoj razini. Svaki projektni zadatak treba početi sastankom tima na kojem se predlažu moguće strategije, metodologije i daju se ideje kako pristupiti projektu. Svaki član tima treba prije sastanka pripremiti svoj pogled na sam projekt. Nakon toga slijedi pregled korisničkih zahtjeva. Da bi se projekt oradio kvalitetno, treba jako pažljivo proučiti što naručitelj od nas traži. Svaka neshvaćena točka mogla bi donjeti troškove i zastoje u izradi projekta. U ovoj fazi se moraju odrediti ključni zadaci te se oni raspodjeljuju po članovima. Za projekt se odabiru metode i alati, a zatim se izrađuju projektni i troškovni plan kako bi se mogli predstaviti naručitelju.

Druga faza obuhvaća samo modeliranje projekta. Promišljanje o zadatku nije dovoljno, pa se zbog toga moraju prije implementacije izraditi dijagrami. Ova faza zapravo uključuje izradu tehničke dokumentacije koja se sastoji od dijagrama slučajeva korištenja, slijeda, aktivnosti i klasa. Prije izrade trebaju se detaljno ponovo pregledati korisnički zahtjevi i prema njima napraviti ERA dijagram. Moguća je potreba kontaktiranja naručioca u slučaju da tim nije siguran oko određenih točaka u zahtjevima. Dokumentacija koja se izradila u prvoj fazi mora se ažurirati, a simuliranje sastanka s naručiteljom odrađuje se pomoću provjere prve faze na kolegiju. SQL skripta i popratna instalacija mora biti izrađena u ovoj fazi, a poslije toga se radi prototip i crta se skica grafičkog sučelja aplikacije.

Zadnja tj. treća faza sama je implementacija samog rješenja. Ona govori za sebe, u njoj se kodira i sastavlja aplikacija. Prije početka izrade modula potrebno je napisati važne algoritme i pseudokodove. Na implementaciji funkcionalnosti radi cijeli tim, te je ovo najduži i najzahtjevniji posao. Aplikacija po završetku izrade modula mora biti spojena, detaljno testirana i očišćena od bugova. Za to se daju dodatna dva tjedna kako bi se grubi moduli ispolirali do potpune funkcionalnosti. Kraj ove faze i projekta samoga označava završetak dokumentacije, zadnji sastanak tima i konačna isporuka. 


### Popis aktivnosti
U ovom projektnom zadatku cilj je prepoznat

### Gantogram
U ovom projektnom zadatku cilj je prepoznat

## 6. Troškovi projekta
U ovom projektnom zadatku cilj je prepoznat