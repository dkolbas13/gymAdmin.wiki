# 1. Uvod

Prilikom odabira teme ovog projekta okrenuli smo se nekom problemu kojeg smo primijetili u našem svakodnevnom životu. Svi članovi našeg tima su u nekom trenutku svojeg studiranja posjećivali lokalnu teretanu, te smo uočili da puno procesa u poslovanju teretane nije informatizirano, a vrlo lako bi boli biti i to bi uvelike olakšalo i ubrzalo njihovo poslovanje. Primijetili smo da se bilježenje informacija o članovima bilježi na papiru, a razne evidencije u tabličnim kalkulatorima. Za poslovanje teretane bilo bi lijepo kad bi sav taj posao mogli odraditi u jednoj kompaktnoj desktop aplikaciji, koja ne samo da bi ubrzala, nego i unaprijedila njihovo poslovanje pružanjem novih prilika kao što je npr. analiza potrošnje njihovih članova. U razgovoru sa vlasnikom lokalne teretane utvrdili smo koje bi zahtjeve jedna takva aplikacija trebala zadovoljavati, te smo definirali glavne  funkcionalnosti koje su vlasniku i zaposlenicima bile bitne. Glavne funkcionalnosti aplikacije odnose se na upravljanje vlastitim zaposlenicima  od strane vlasnika, ali će isto tako biti i glavni alat zaposlenicima u radu sa korisnicima teretane. Zaposlenici će moći dodavati nove korisnike teretane, upravljati i ažurirati njihove podatke, pratiti njihov napredak, te brisati neaktivne članove. Također će moću upravljati vrstama članarina i povezivati ih sa korisnicima. Više o funkcionalnostima biti će rečeno kasnije. Glavni nam je cilj objediniti sve funkcionalnosti aplikacije i tako maksimalno olakšati upravljanje klijentima što bi u konačnici trebalo rezultirati većim prihodom za vlasnika teretane.

# 2. Projektni plan

Provedba ovog projekta počinje  22. travnja. 2019. godine i traje do 4. lipnja 2019. godine. Za vrijeme trajanja ovog projekta, tim je dužan definirati zahtjeve sudionika ovog projekta, analizirati te zahtjeve i na temelju toga dizajnirati aplikaciju koja će zadovoljiti sve potrebe naručitelja softvera. Projekt će se nastaviti sa implementacijom u tehnologijama navedenim kasnije. Zaključno će biti obavljena verifikacija kako bi se osigurala kvaliteta. Završetkom ovog projekta mora biti isporučena sva do sad navedena dokumentacija i upotrebljiv softver koji će zadovoljiti sve zahtjeve sudionika.

## 2.1 Projektni tim

Projektni tim sastoji se od 3 člana koja će u nastavku biti pobliže opisana i predstavljena kroz njihova zaduženja.

**Ivan Kušter** – Team Leader, Programer

Svoja zaduženja pronalazi u fazama specifikacije zahtjeva, implementacije i verifikacije vezanim za funkcionalnosti registracije novog zaposlenika, njegove prijave u sustav, prikaz svih zaposlenika i njihovih profila, te uređivanje i ažuriranje njihovih podataka. Dodatno još radi na funkcionalnosti mjerenja napretka klijenta kroz vrijeme, tj. pregledavanje podataka o mjerenju.

**Denis Kolbas** – Project Manager, Programer

Svoja zaduženja pronalazi u fazama specifikacije zahtjeva, implementacije i verifikacije vezanim za funkcionalnosti upravljanja članarinama teretane, tj. dodavanje nove članarine, pregleda svih članarina, uređivanje i ažuriranje članarina i naposlijetku, brisanje članarina. Radi i na funkcionalnosti mjerenja napretka klijenta kroz vrijeme, tj. dodavanje novih mjerenja.

**Matija Perković** – Poslovni Analitičar, Programer

Svoja zaduženja pronalazi u fazama specifikacije zahtjeva, implementacije i verifikacije vezanim za funkcionalnosti dodavanja novog klijenta teretane, prikaz svih klijenata, pregled i uređivanje njihovih podataka, ažuriranje njihovih statusa, te brisanje nepotrebnih klijenata.

## 2.2 Resursi

Za izradu i provođenje ovog projekta potrebni su nam resursi koji se sačinjavaju od 3 radnika, tj. prethodno navedenih članova tima, te 3 računala. Računala koja će biti korištena će biti osobna računala svakog člana tima, pa će tako u nastavku projekta njihovi troškovi biti samo njihova amortizacija i režije koje prouzrokuju. Na to će biti nadodani troškovi plaće svakog pojedinačnog člana tima, dok su zauzeća  pojedinih resursa biti prikazana u vremenskom planu projekta.

## 2.3 Tehnologije

Tehnologije i softver korištene na ovom projektu 
su:
* **Microsoft Visual Studio 2017** – IDE za razvoj programskog proizvoda po načelima objektno-orijentiranog principa koristeći C# i .NET tehnologije.
* **MS SQL Server 2017** – Sustava za upravljanje bazom podataka
* **Microsoft SQL Server Management Studio 2017** – Okruženje za rad sa bazom podataka
* **Draw.io** – Online alat za izradu dijagrama i vizuala
* **Microsoft Word 2016** – Uređivač teksta korišten za pisanje i prezentaciju dokumentacije
* **Microsoft Project 2016** – Alat za upravljanje projektima
* **Git** – Sustav za upravljanje verzioniranjem koda i datoteka
* **GitHub** – Online alat za verzioniranje baziran na git-u

## 2.4 Metodika razvoja softvera

Za potrebe ovog projekta odabrana je vodopadna metodika razvoja softvera. 

![](https://github.com/foivz/r19037/blob/master/Projektna%20dokumentacija/Slike/Vodopadni%20model.png?raw=true)
**Slika 1:** Shematski prikaz vodopadne metodike razvoja softvera

Tijek projekta odbija se iz faze u fazu i prelazak se odvija tek nakon što se jedna faza završi. Nakon završetka jedne faze odvija se kontrola postavljenih zadataka u toj fazi i ukoliko neki kriterij nije zadovoljen, projekt se može vratiti nazad u tu fazu dok se zahtjev ne ispuni. 

Glavna prednost ove metodike jest njen fokus na dokumentaciju. Upravo to smanjuje trošak izrade softvera, jer dobra specifikacija zahtjeva i dizajn smanjuju vrijeme izrade softvera i smanjuju šansu za pronalazak i otklanjanje grešaka kasnije procesu. Vodopadni model pruža jasno vidljivu strukturu projekta u kojoj je lako identificirati granične i kontrolne točke. 

Vodopadni model prima i neke kritike, a jedna od njih je na primjer da naručitelj često ne zna sve svoje zahtjeve dok ne vidi radni softver, te često dolazi do promjene njegovih zahtjeva što zahtjeva promjenu specifikacije zahtjeva i redizajna, a te faze su već u potpunosti zaključene. U našem projektu se toga ne trebamo bojati jer su cijevi i opseg našeg projekta fiksni i tehnologija je jasno razumljiva.

## 2.5 Vremenski plan projekta

Za upravljanje projektom korišten je programski alat Microsoft Project 2016. Svakoj fazi projekta dodijeljena je vremenska crta koja sadržava zadatke i prekretnice. Svakom zadatku su dodijeljeni resursi potrebni za obavljanje tog zadatka. Nadalje, svaki zadatak ima svoje vremensko trajanje i vremensku zavisnost prema drugim zadacima.  Izradom plana došli smo do vremenskih rokova potrebnih za pravilan tijek projekta, te njegovo u ukupno trajanje koje iznosi 33 dana. U nastavku prikazan je popis zadataka sa njihovim vremenskim trajanjima i zavisnostima, te potrebnim resursima. Dok je za grafičku reprezentaciju vremena korišten gantogram.

![](https://github.com/foivz/r19037/blob/master/Projektna%20dokumentacija/Slike/Popis_aktivnosti.png?raw=true)

**Slika 2:** Popis zadataka, vremena izvođenja, vremenskih zavisnosti i resursa

![](https://github.com/foivz/r19037/blob/master/Projektna%20dokumentacija/Slike/Gantogram.png?raw=true)

**Slika 3:** Gantogram

## 2.5 Troškovi

Troškovi ovoga projekta svode se na troškove resursa potrebnih za njegovu izradu. Najveći udio troškova iznose ljudski resursi koji  se sastoje od 3 zaposlenika, dok manji dio iznose troškovi opreme, kao što su npr. laptopi, te ostali troškovi.

![](https://github.com/foivz/r19037/blob/master/Projektna%20dokumentacija/Slike/Troskovi.png?raw=true)

Iz prethodne tablice se može iščitati da troškovi izrade ovog projekta iznose 57,475.00 kn.

## 2.6 Ponuda

Na sljedećem linku je moguće preuzeti ponudu za naručitelja: [Ponuda](https://github.com/foivz/r19037/raw/master/Projektna%20dokumentacija/Ponuda.odt)


# 3. Zaključak

Ovaj projektni plan biti će izveden prema vremenskom planu i prema tome je njegovo procijenjeno vremensko trajanje 33 dana. Razvoj programskog proizvoda biti će temeljen na već opisanoj vodopadnoj metodici razvoja, te će nakon svake faze postojati kontrola i otklanjanje grešaka. Tijekom razvoja tim će biti u komunikaciji sa naručiteljem softvera i prilagođavati se promjenama i eventualnim novih zahtjevima. Rezultat završetka ovog projekta treba biti u potpunosti funkcionalan i isporučen softver sa svom pripadnom tehničkom i korisničkom dokumentacijom.








