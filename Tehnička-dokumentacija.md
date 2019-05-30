# 1. Uvod

Ovaj dokument sastoji se od tehničke dokumentacije potrebne za razvoj programskog proizvoda pod imenom „GymAdmin“. Dokument se sastoji od dokumentacije koja opsuje fazu specifikacije korisničkih zahtjeva, te ona slijedi strukturu koju propisuje standard - IEEE Std 830-1998, te od dokumentacije koja opisuje analizu zahtjeva i dizajn softverskog proizvoda koja slijedi smjernice propisane od strane IEEE/ACIS na „ICIS 2011“ konferenciji.

# 2. Specifikacija korisničkih zahtjeva

## 2.1. Svrha

Ovu specifikaciju zahtjeva radimo da bi odmah u početku precizno definirali sve aspekte razvoja programskog proizvoda. Na temelju ove specifikacije će biti odrađen dizajn softvera te će također poslužiti kod procesa validacije i verifikacije. Ova specifikacija će poslužiti isporučitelju za daljnji razvoj softvera i u komunikaciji s naručiteljem zbog obrade daljnjih zahtjeva.

## 2.2. Opseg

Aplikacija pod nazivom „GymAdmin“ će omogućavati registraciju zaposlenika teretane, prijavu zaposlenika, prikaz profila i uređivanje korisničkih podataka istih. Nakon prijave, zaposlenik bi bio u mogućnosti kreirati novog klijenta teretane, vidjeti podatke o klijentima i pratiti njihov napredak kroz vrijeme, uređivati podatke, ažurirati status i obrisati klijenta. Zaposlenik će također moći dodati nove vrste članarina, pregledati postojeće vrste članarina te ih po potrebi i mijenjati, naravno, iste će moći i obrisati.  Cilj aplikacije je olakšati vođenje teretane u svakodnevnim aktivnostima kao što je praćenje članova i evidencija njihovih članarina. Aplikacija će vlasniku teretane omogućiti lakši uvid u poslovanje i informacije koje će mu služiti kao temelj za poslovne odluke.

## 2.3. Definicije

Osoba(Korisnik)-može biti vlasnik ili zaposlenik u teretani, ovisno o tome koje podatke koristi prilikom prijave u aplikaciju.

## 2.4. Reference

Struktura ove specifikacije temelji se na predlošku koji je opisan od strane IEEE Software Engineering Standard Committee, „IEEE Std 830-1998,IEEE Recommended Practice for Software Requirements Specifications“, October 20, 1998.

## 2.5. Pregled

U nastavku specifikacije napravljen je opis aplikacije, te je aplikacija stavljena u perspektivu kao sustav. Zatim slijede funkcionalnosti aplikacije sa kratkim opisima kao jedan od glavnih dijelova specifikacije. Na kraju se specifikacija zaokružuje sa karakateristikama koje korisnik treba posjedovati, ograničenja koja učesnici trebaju uzeti u obzir, te pretpostavke na kojima će se temeljiti rad aplikacije.

# 3. Opis aplikacije

Ovo poglavlje će nam dati pregled cijelog sustava. Sustav će biti definiran kroz svoju arhitekturu te opisan kroz osnovne funkcionalnosti sustava. Također će biti opisane vrste sudionika koji će koristiti sustav i koje će im sve funkcionalnosti biti dostupne. Na kraju će biti predstavljena ograničenja, pretpostavke i zavisnosti sustava.

## 3.1. Perspektiva proizvoda

Naša aplikacija funkcionira samostalno i nije dio većeg sustava. Aplikacija je implementirana i biti će korištena isključivo preko desktop sučelja. Cijeli sustav je podatkovno orijentiran pa se zato temelji na komunikaciji s bazom podataka. Na sljedećoj slici potvrđuje se prethodno navedeno.

![](https://github.com/foivz/r19037/blob/master/Tehnicka%20dokumentacija/Blok%20dijagram.jpg?raw=true)

## 3.2. Funkcionalnosti proizvoda

**Registracija profila zaposlenika** – Da bi djelatnik mogao koristiti aplikaciju prvo mora biti registriran u sustav od strane vlasnika. Vlasnik unosi osobne podatke zaposlenika, a zatim aplikacija generira korisničko ime i lozinku i iste sprema u bazu podataka.

**Prijava zaposlenika** – Kao što je ranije navedeno kod registracije, zaposlenik dobiva korisničko ime i lozinku koje koristi kod prijave. Kod prijave uneseni podaci se uspoređuju s onima u bazi podataka, ukoliko odgovaraju onda je prijava uspješna i korisnik je spreman koristiti aplikaciju.

**Prikaz profila zaposlenika** – Vlasnik dohvaća podatke o željenom zaposleniku iz baze podataka te se ti podaci prikazuju na sučelju.

**Uređivanje korisničkih podataka zaposlenika** – Vlasnik ažurira podatke o željenom zaposleniku te se isti mijenjaju i u bazi podataka.

**Kreiranje novog klijenta** – Zaposlenik unosi podatke o klijentu koji se učlanjuje u teretanu. 

**Prikaz podataka o klijentima** – Prikaz svih članova teretane i prikaz podataka o pojedinom članu. Vide se njegovi osobni podaci, status članarine i osobni napredak.

**Uređivanje podataka o klijentima** – Zaposlenik nakon pregleda podataka o klijentu po potrebi može izmjenjivati iste. 

**Ažuriranje statusa klijenta** – Zaposlenik na zahtjev klijenta produljuje ili mijenja vrstu članarine klijenta.

**Brisanje klijenta** – Zaposlenik na zahtjev klijenta, istog uklanja iz sustava.

**Dodavanje vrste članarina** – Zaposlenik dodaje novu vrstu članarine u sustav. Svaka vrsta članarine ima svoj naziv, opis, trajanje i cijenu.

**Pregled vrsta članarina** – Prikazuju se sve vrste članarina i detalji o istima.

**Uređivanje podataka o članarini** – Zaposlenik izmjenjuje podatke o pojedinoj članarini.

**Brisanje vrsta članarina** – Zaposlenik briše određenu članarinu iz sustava.

**Dodavanje novog mjerenja za člana**- Zaposlenik dodaje nova mjerenja za člana ukoliko član želi pratiti svoj napredak kroz vrijeme provedeno u teretani.

**Pregledavanje prethodnih mjerenja** - Zaposlenik pregledava prethodna mjerenja za pojedinog člana.

## 3.3. Karakteristike korisnika
Aplikaciju može koristiti:
 
•	Vlasnik - može koristiti sve funkcionalnosti aplikacije.

•	Zaposlenik - može koristiti sve funkcionalnosti kao i vlasnik, osim dodavanja novih zaposlenika.

## 3.4. Ograničenja

Aplikacija se mora moći koristiti na korisničkim desktop ili laptop računalima sa Windows 7, 8, 8.1, ili 10 operacijskim sustavima, također, utječe i (ne)dostupnost baze podataka.

## 3.5. Pretpostavke i zavisnosti

Pretpostavka je da će naručitelj od strane isporučitelja dobiti korisničko ime i lozinku za početak rada u sustavu.

# 4. Dizajn programskog proizvoda

U ovom poglavlju dokumentacije prikazana je faza dizajna programskog proizvoda. Na temelju specifikacije korisničkih zahtjeva definirana je arhitektura sustava i jasno su definirani slučajevi korištenja. U dokumentaciji je prikazano modeliranje klasa i podataka, a kroz slučajeve korištenja razrađena je struktura i ponašanje aplikacije kroz UML modele kao što su dijagrami aktivnosti, slijeda i sl.

## 4.1. Arhitektura sustava

Arhitekturu GymAdmin sustava možemo nazvati integriranom jer su svi elementi sustava ujedinjeni u jednu komponentu. Ovakav tip arhitekture je pogodan za specifičnu svrhu i jedan tip posla, a to odgovara našim zahtjevima. Kao glavna mana ovakve arhitekture ističe se otežan rast i nadogradnja ovakvog sustava, ali u našem slučaju se nadogradnje mogu očekivati jedino u logičkom sloju kojemu je lako pristupiti zbog jednostavnosti cijelog sustava. Iz sheme se da naslutiti i da je sustav podatkovno-orijentiran, pa tako korisniku pruža sučelje za laku i organiziranu pohanu podataka, a u suprotnom smjeru obrađuje te iste podatke i prezentira ih korisniku na koristan način.

![](https://github.com/foivz/r19037/blob/master/Tehnicka%20dokumentacija/Arhitektura%20sustava.jpg?raw=true)

## 4.4. Model podataka

Era model:

![](https://github.com/foivz/r19037/blob/master/Tehnicka%20dokumentacija/Era%20Model.png?raw=true)

Era model se sastoji od pet tablica. Tablica zaposlenik sadrži sve podatke o zaposleniku teretane i ima vanjski ključ na tablicu vrsta zaposlenika koja ima svoj id i naziv. Tablica klijent sadrži sve podatke o klijentu i ima vanjski ključ na tablicu članarinu. Klijent može i ne mora imat jednu članarinu. Svaki klijent ima više mjerenja stoga u tablici mjerenje imamo vanjski ključ na tablicu klijent.

## 4.5. Dijagram klasa

![](https://github.com/foivz/r19037/blob/master/Tehnicka%20dokumentacija/Dijagram%20klasa.png?raw=true)

Na dijagramu klasa su prikazane sve klase koje koristi aplikacija gymAdmin. Klase klijent i zaposlenik nasljeđuju neke zajedničke atribute od apstraktne klase osoba. Svaki klijent ima jednu članarinu, koja postoji i ako obrišemo klijenta. Klijent ima više mjerenja koja ne postoje bez njega. Klijenti, zaposlenici i članarine su spremljene u svoje repozitorije u kojima se također nalaze metode za neke jednostavne operacije nad njima. Svi ti repozitoriji se inicijaliziraju u klasi teretana, a sama klasa teretana u glavnoj formi gymAdmin.

## 4.2. Use Case dijagram

![](https://github.com/foivz/r19037/blob/master/Tehnicka%20dokumentacija/Slu%C4%8Dajevi%20kori%C5%A1tenja.png?raw=true)

Za našu aplikaciju je napravljen jedan use case dijagram. Na use case dijagramu postoje dva učesnika, oba nasljeđuju sve karakteristike osobe, tj. korisnika. Vlasnik i zaposlenik se mogu prijaviti u sustav, ta aktivnost uključuje provjeru postojanja tih podataka u bazi, a može se i proširiti porukom pogreške ukoliko ti podatci ne postoje ili je došlo do pogrešnog unosa. Nakon uspješne prijave korisniku se prikazuje glavna forma. Na toj formi korisnik može pregledati zaposlenike, to uključuje provjeru tipa korisnika, ukoliko je tip korisnika vlasnik, automatski se u formi dohvaćaju svi dostupni zaposlenici. Ako tip korisnike nije vlasnik, prikazuje se poruka pogreške da ta funkcionalnost nije dostupna. Funkcionalnost se može proširiti na pregledavanje podataka o zaposleniku, dodavanje novog zaposlenika i uređivanje podataka o zaposleniku. Pregled podataka o zaposleniku i uređivanje podataka o zaposleniku uključuje dohvaćanje podataka o istom iz baze podataka, dok uređivanje uključuje i uređivanje tih podataka u bazi. Dodavanje novog zaposlenika uključuje samo zapisivanje novih podataka u bazu. Na glavnoj formi korisnik može pregledavati klijente te ta funkcionalnost uključuje dohvaćanje popisa svih klijenata iz baze. Po potrebi, ista se proširuje kreiranjem novih klijenata, uređivanjem klijenata, brisanjem klijenata, ažuriranjem statusa članarine te pregledavanjem mjerenja određenog klijenta. Kreiranje klijenata uključuje zapisivanje podataka o istom u bazu. Uređivanje klijenata uključuje dohvaćanje trenutnih podataka o klijentu, a nakon mijenjanja, uključuje se spremanje promijenjenih podataka u bazu. Brisanje klijenata uključuje i brisanje tih podataka u bazi. Ažuriranje statusa članarine klijenta uključuje provjeru trenutne članarine, ukoliko nije istekla, funkcionalnost se proširuje i porukom pogreške. Da bi se ažurirao status moraju se dohvatiti sve dostupne vrste članarine pa se zato i uključuje dohvaćanje svih članarina. Pregledavanje mjerenja uključuje dohvaćanje prethodnih mjerenja jer se podatci o tome automatski dohvaćaju iz baze i prikazuju na formi. Dodatno, funkcionalnost se može proširiti dodavanjem novih mjerenja, te se nakon dodavanja ta mjerenja automatski zapisuju u bazu. Pregledavanje članarine uključuje dohvaćanje svih članarina iz baze podataka. Funkcionalnost se može proširiti i dodavanjem nove vrste članarine te brisanjem i uređivanjem postojećih vrsta članarine. Dodavanje uključuje zapisivanje nove vrste u bazu, brisanje uključuje brisanje te vrste iz baze, dok uređivanje uključuje promjenu tih podataka u bazi.
## 4.3. Dijagrami aktivnosti
Na slici ispod se nalazi dijagram aktivnosti vezan uz **prijavu u aplikaciju**.
Pokretanjem aplikacije se otvara forma za prijavu. Korisnik unosi svoje korisničke podatke koji uključuju korisničko ime i lozinku. Ti podatci se uspoređuju s onima u bazi podataka, ukoliko se poklapaju, korisniku se prikazuje glavna forme aplikacije, a ukoliko se ne poklapaju, korisniku se prikazuje poruka pogreške.

![](https://github.com/foivz/r19037/blob/master/Tehnicka%20dokumentacija/Dijagram%20aktivnosti-prijava%20zaposlenika%20u%20sustav.png?raw=true)

Na slici ispod se nalazi dijagram aktivnosti vezan uz **dodavanje novog zaposlenika**.
Korisnik otvara formu za zaposlenike, ukoliko je korisnik djelatnik, odnosno zaposlenik, aplikacija prikazuje odgovarajuću poruku, a ukoliko je korisnik ujedno i vlasnik, aplikacija mu prikazuje formu za unos. Upisuju se potrebni podatci o zaposleniku, a aplikacija generira korisničko ime i lozinku koji služe kod kasnije prijave u aplikaciju.

![](https://github.com/foivz/r19037/blob/master/Tehnicka%20dokumentacija/Dijagram%20aktivnosti-unos%20novog%20zaposlenika.png?raw=true)

Na slici ispod se nalazi dijagram aktivnosti vezan uz **obradu novog zahtjeva za članstvo**.
Nakon zahtjeva za učlanjenje od strane klijenta i preuzimanja svih potrebnih podataka, zaposlenik otvara formu za unos novog klijenta. U formu unosi sve preuzete podatke o klijentu, ukoliko isti iz određenog razloga već postoji u bazi prikazuje se poruka u postojećem članu, ukoliko ne postoji, novi član se zapisuje u bazu podataka.

![](https://github.com/foivz/r19037/blob/master/Tehnicka%20dokumentacija/Dijagram%20aktivnosti-zahtjev%20za%20clanstvo.png?raw=true)

Na slici ispod se nalazi  dijagram aktivnosti vezan uz **unos nove vrste članarine**.
Korisnik otvara formu "Članarine" te na toj formi pritisne gumb za dodavanje nove članarine i upisuje podatke o novoj vrsti, članarina se zapisuje u bazu podataka. Aplikacija zatim ispisuje poruku o uspješnom zapisivanju te zatim korisnik istu i potvrđuje.

![](https://github.com/foivz/r19037/blob/master/Tehnicka%20dokumentacija/Dijagram%20aktivnosti-%20unos%20nove%20vrste%20%C4%8Dlanarine.png?raw=true)

Na slici ispod se nalazi dijagram aktivnosti vezan uz **ažuriranje statusa članarine određenog klijenta**.
Korisnik otvara formu "Klijenti" na kojoj su prikazani svi klijenti teretane, odabire željenog klijenta te mu se nakon pritiska na gumb "detaljno" i "ažuriraj status" otvara forma koju mora popuniti da bi ažurirao status. Aplikacija provjerava je li trenutna članarina istekla, ukoliko je istekla, podaci o novoj se spremaju za tog klijenta, ukoliko nije, prikazuje se poruka pogreške.

![](https://github.com/foivz/r19037/blob/master/Tehnicka%20dokumentacija/Dijagram%20aktivnosti-a%C5%BEuriranje%20statusa%20%C4%8Dlanarine.jpg?raw=true)

Na slici ispod se nalazi dijagram aktivnosti vezan uz **dodavanje i pregledavanje mjerenja za određenog klijenta**.
Korisnik otvara formu "Klijenti" te odabire klijenta kojem je potreban unos novog mjerenja. Pritisne na gumb "Mjerenja" i prikazuje se forma na kojoj su prikazana sva prethodna mjerenja te se nudi i mogućnost novog unosa. Korisnik popuni sve potrebne podatke u toj formi, podatci se zatim spremaju u bazu te se prikazuje poruka o uspješnom unosu, korisnik zatim potvrđuje istu.

![](https://github.com/foivz/r19037/blob/master/Tehnicka%20dokumentacija/Dijagram%20aktivnosti-unijeti%20novo%20ili%20vidjeti%20prethodna%20mjerenja%20%E2%80%93%20kopija.png?raw=true)

## 4.6. Dijagrami slijeda

### Dijagram slijeda dodavanja novog mjerenja

![](https://github.com/foivz/r19037/blob/master/Tehnicka%20dokumentacija/Dijagram%20slijeda%20-%20dodavanje%20novog%20mjerenja.png?raw=true)

Dijagram slijeda aktivnosti dodavanja novog mjerenja za klijenta prikazuje slijed aktivnosti između zaposlenika i aplikacije prilikom dodavanja novog mjerenja za određenog klijenta. Zaposlenik u formi klijenti gdje se nalazi popis klijenata, traži određenog klijenta tako da upiše njegovo ime i prezime. Kada ga upiše iz repozitorija klijenata se dohvaća klijent s tim imenom i prezimenom. Na formi se zatim prikazuje gumb mjerenja na koji klikne zaposlenik. Klikom na taj gumb otvara se forma Mjerenja i dohvaćaju se sva mjerenja od klijenta kako bi se mogli prikazat grafovi i kako bi se mogao vidjet napredak klijenta. Forma se osvježava. Zaposlenik unosi visinu i težinu i klikom na gumb dodaj, dodaje to mjerenje klijentu. Zatim se forma osvježava i vide se prošla mjerenja i upravo dodano mjerenje. 

### Dijagram slijeda ažuriranja statusa klijenta

![](https://github.com/foivz/r19037/blob/master/Tehnicka%20dokumentacija/Dijagram%20slijeda%20-%20azuriranje%20statusa%20klijenta.png?raw=true)

Zaposlenik u glavnoj formi gymAdmin klikne na formu klijenti koja dohvaća sve klijente iz repozitorija. Zaposlenik odabire klijenta za kojeg želi ažurirati status članarine. Zatim se otvara forma detaljno koja dohvaća podatke o odabranom klijentu iz repozitorija i prikazuje ih. Zaposlenik klikne na gumb ažuriraj status i otvori se nova forma gdje odabire željenu članarinu. Obavlja se provjera je li klijentu istekla članarina. Ako je istekla, ažurira se status klijenta i zaposleniku se ispisuje poruka uspjeha koju mora potvrdit. Ako nije istekla onda se samo prikazuje poruka neuspjeha. Na kraju se osvježava forma.

### Dijagram slijeda za unos novog klijenta

![](https://github.com/foivz/r19037/blob/master/Tehnicka%20dokumentacija/Dijagram%20slijeda%20-%20dodavanje_klijenta.png?raw=true)

Klijent od zaposlenika zahtjeva članstvo. Zaposlenik od klijenta traži njegove osobne podatke (ime, prezime, broj mobitela, …) Kada zaposlenik dobije osobne podatke od klijenta, klikne na gumb Dodaj novog koji otvara formu Novi klijent. Zaposlenik ispunjava formu podacima i klikne na gumb dodaj. Zatim se obavi provjera da se vidi postoji li već klijent u repozitoriju. Ako postoji prikaže se poruka neuspjeha koju zaposlenik mora potvrditi. Ako ne postoji, onda se klijent dodaje u repozitorij i prikaže se poruka uspjeha koju zaposlenik mora potvrditi.

## 4.7. Dizajn korisničkog sučelja

Na temelju svih prethodnih informacija iz ovog dokumenta možemo predstaviti ideju za dizajn korisničkog sučelja aplikacije „GymAdmin“. Dizajn korisničkog sučelja temelji se na početnoj rezoluciji 1000x500, pa je tako aplikacija u originalnom stanju dostupna na svim zaslonima rezolucije 1024x768 ili veći. Kao sučelja boje odabrane su prepoznatljive boje teretane naručitelja, tamno siva (R:37, B:41, G:43), crvena (R:192, B:0, G:0) i svijetlo siva (R:227, B:227, G:227). Font sučelja je Segoe UI, veličine 12pt.

![](https://github.com/foivz/r19037/blob/master/Tehnicka%20dokumentacija/wireframe.png?raw=true)

Na slici iznad prikazan je izgled jednog zaslona aplikacije u kojemu korisnik može upravljati podacima zaposlenika. Sa lijeve strane nalazi se fiksni izbornik sa navigacijom kroz aplikaciju. Ostatak aplikacije prekriva panel na kojem se nalazi odjeljak za prezentaciju podataka o zaposlenicima, odjeljak za pretraživanje tih istih podataka, te gumbi za manipulaciju tih podataka koji na klik otvaraju nove forme u kojima korisnik može npr. uređivati podatke zaposlenika.