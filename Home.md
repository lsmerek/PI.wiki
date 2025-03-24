# Specifikacija softverskih zahtjeva za Vozni Park
Kolegij: Programsko inženjerstvo

Akademska godina: 2025.

Autor: Leo Šmerek

## 1. Uvod
### 1.1. Svrha
Ovaj dokument namijenjen je voditelju voznog parka iz razloga da se u njihov sustav uvede digitalizacija zahtjeva za rezervaciju službenih vozila. Ova digitalizacija bi ubrzala i poboljšala procese rezervacije službenih automobila te poboljšala praćenje stanja automobila. Ovu aplikaciju bi mogli koristiti zaposlenici za rezerviranje službenih automobila i voditelj voznog parka za odobrenje ili odbijanje zahtjeva.

### 1.2. Opseg
Najveći problem kod trenutačne rezervacije automobila je ručno slanje i odobravanje zahtjeva što može potrajati dugo bez razloga. Zato je digitalizacija ovog procesa krucijalna. Softver bi se koristio isključivo za rezervaciju službenih vozila za zaposlenike te bi se lakše pratili svi podatci o službenom vozilu koje bi se koristilo. Za početak softver će moći koristiti zaposlenici s početnom registracijom u sustav te naknadno za odabir rezervacije određenog službenog auta. Kako bi zaposlenik poslao zahtjev odabire koje službeno vozilo želi rezervirati te mora upisati podatke kao što su datum odlaska i dolaska, mjesto putovanja, kilometražu i razlog putovanja. S voditeljeve strane bi došli zahtjevi da zaposlenik želi rezervirati određeno vozilo i mogao bi odobriti ili odbiti taj zahtjev. Voditelj također može vidjeti koje je vozilo u upotrebi te sve podatke o vozilu kao što su tko je sve vozio auto i kada, kilometraža i zadnja registracija ili servis. Ovo je novo softversko rješenje na trenutačni sistem koji vozni park vodi zvan AuGo. AuGo će biti brži jer se na mora sve ručno slati i odobravati i točniji jer neće zaposlenici morati otprilike zapisivati kilometražu i možda pogriješiti u zapisu jer bi krivo procijenili putovanje nego bi se sve automatski zapisivalo.

### 1.3. Definicije, akronimi i skraćenice
Službeno vozilo - vozilo koje koriste isključivo zaposlenici u svrhu obavljanja nekog posla.

Kilometraža - broj kilometara koje je neki auto prošao.

Registracija - zapisivanje svih podataka o nekom automobilu te provjera je li taj auto ispravan.

### 1.4. Reference
“830-1998 - IEEE Recommended Practice for Software Requirements Specifications.” IEEE, 1998.
[Online]. Available: http://ieeexplore.ieee.org/servlet/opac?punumber=5841

### 1.5. Struktura dokumenta
U poglavlju 2 će se više promatrati funkcije i perspektive koje pridonosi AuGo. Također će se opisati karakteristike korisnika i ograničenja koja mogu utjecati na softver i pretpostavke i ovisnosti.

U poglavlju 3 ćemo proći funkcionalne zahtjeve za AuGo to jest kako bi programeri mogli razviti samu aplikaciju.

U poglavlju 4 ćemo proći nefunkcionalne zahtjeve za AuGo to jest kako će izgledati softver te koje su njegove performanse, upotrebljivost, izvođenje i njegova sigurnost.

U poglavlju 5 ćemo vizualno prikazati izgled softverskog rješenja AuGo.

## 2. Općeniti Opis
### 2.1. Perspektiva proizvoda
AuGo je samostalno softversko rješenje i zamjena za trenutačni ručni sustav. U sustav se mogu prijaviti dvije vrste osoba. Voditelj koji promatra bazu podataka zbog odobrenja zahtjeva i klijentska aplikacija koju koriste zaposlenici za slanje zahtjeva. Interakcija s drugim sustavima koji nemaju veze s AuGom ili uvoz podatak iz nekog drugog sustava nisu predviđeni. Nije predviđeno da Augo koristi bilo kakve hardver ili komunikacijske tehnologije u svom sustavu.

### 2.2. Funkcije proizvoda
U AuGo softverskom rješenju će biti moguće sljedeće mogućnosti:
* Prijava radnika u sustav
* Odabir službenog vozila za poslovno korištenje
* Slanje zahtjeva korištenja vozila
* Odobravanje ili odbijanje zahtjeva
* Pregled stanja službenog vozila
* Promjena stanja vozila

### 2.3. Karakteristike korisnika
Softversko rješenje AuGo će koristiti dvije vrste korisnika, zaposlenici i voditelji. Korisnička uloga voditelj će imati veća prava od korisničke uloge zaposlenik. Zaposlenici će moći vidjeti koja su vozila u uporabi, na servisu ili moguće korištenje. Za one koje imaju moguća korištenja mogu poslati zahtjev za uporabu. Voditelji mogu vidjeti koji zaposlenik vozi koje vozilo i povijest vožnje na svakom vozilo kao i trenutačno stanje svakog vozila (kilometraža, zadnji datum servisiranja i registracije). Još mogu odobravati i odbijati zahtjeve zaposlenika. Svaki će se radnik morati prijaviti u sustav da se može pratiti koja je osoba koristila koje vozilo na koliko dugo. Voditelji će morati imati napredniju računalnu i tehničku pismenost od zaposlenika.

### 2.4. Ograničenja
Softversko rješenje AuGo nema nikakva stroga ograničenja korisnika. Voditelji su potrebni vidjeti koje je vozilo svaki zaposlenik koristio te koga su ostali voditelji odobrili za korištenje automobila. Zaposlenici moraju moći vidjeti koristi li neki drugi zaposlenik neko službeno vozilo i moguću komunikaciju s voditeljima za odobrenje vozila.

### 2.5. Pretpostavke i ovisnosti
Ne očekuju se nikakve izmjene zahtjeva niti krucijalne promjene za mijenjanje softverskih zahtjeva.

### 2.6. Ostalo
Nema još nekih aspekta za dodatno obrazloženje.

## 3. Funkcionalni zahtjev
Identifikator|FZ-1
-|-
Zahtjev|Prijava radnika u sustav
Obrazloženje|Svaki radnik bio on voditelj ili običan zaposlenik se mora prijaviti u sustav
Način provjere|Upis valjanih podataka omogućuje ulaz u sustav dok krivo ispisani podatci ne dopuštaju korisniku ulaz u sustav
Prioritet|1
Izvor|Voditelj i zaposlenici voznog parka

Skica prijave u sustav:
![20250324_160256](https://github.com/user-attachments/assets/cb2e52c5-c95b-4d46-9f1e-f02df88f87ac)

Identifikator|FZ-2
-|-
Zahtjev|Sustav će omogućiti prikaz svih službenih vozila u sustavu
Obrazloženje|U sustavu trebaju biti prikazani sva moguća vozila makar su u upotrebi ili na servisu
Način provjere|Moguć će biti pregled svih vozila te odabir bilo kojeg vozila koje se može odabrati na strani zaposlenika
Prioritet|1
Izvor|Voditelj i zaposlenici voznog parka

Skica pregleda svih vozila:
![20250324_160320](https://github.com/user-attachments/assets/74d08e9e-f0bb-4b5b-918f-57d18651baad)

Identifikator|FZ-3
-|-
Zahtjev|Za svakog zaposlenika, sustav će omogućiti odabir svakog vozila za rezervaciju
Obrazloženje|Zaposlenici trebaju imati način rezervirati auto, a da se to ne radi ručno
Način provjere|Svaki zaposlenik može odabrati auto koji želi ako nije u uporabi ili na servisu
Prioritet|1
Izvor|Zaposlenici voznog parka

Identifikator|FZ-4
-|-
Zahtjev|Za svakog zaposlenika, sustav omogućuje slanje zahtjeva za rezervaciju automobila
Obrazloženje|Potrebno je ispuniti zahtjev u kojem se nalaze svi potrebni podatci za zapisivanje
Način provjere|Kada je zaposlenik odabrao auto upisuje datum odlaska i dolaska, maksimalnu kilometražu koju misli iskoristiti, mjesto na koje misli otići i razlog uzimanja vozila. Osnovne podatke kao ime i prezime sustav automatski zapisuje kada se šalje zahtjev voditelju
Prioritet|1
Izvor|Zaposlenici voznog parka

Skica slanja zahtjeva za rezervaciju vozila:
![20250324_160330](https://github.com/user-attachments/assets/97170d6a-2e90-47ad-b103-d067ec4c5e6f)

Identifikator|FZ-5
-|-
Zahtjev|Za svakog voditelja, sustav omogućuje primanje i odbijanje ili odobravanje zahtjeva
Obrazloženje|Potrebno je odabrati je li svaki zahtjev dovoljno valjan ili je li auto dostupan
Način provjere|Kada zaposlenik pošalje zahtjev voditelj može pregledati zahtjev te ga odobriti ili odbiti
Prioritet|1
Izvor|Voditelj voznog parka

Identifikator|FZ-6
-|-
Zahtjev|Sustav omogućava prestanak korištenja nekog automobila
Obrazloženje|Ako je zaposlenik ima službeni auto u sistemu tog zaposlenika piše da koristi službeni auto te je potrebna mogućnost prestanka korištenja kada zaposleniku više nije potreban auto
Način provjere|Kada je vrijeme zaposlenik pritišće gumb da u sistemu ne piše da koristi vozilo. Također treba unijeti točnu kilometražu koju je zaposlenik prošao za točno praćenje korištenja automobila
Prioritet|1
Izvor|Zaposlenik voznog parka

Identifikator|FZ-7
-|-
Zahtjev|Sustav omogućava pregled svakog službenog vozila
Obrazloženje|Kako bi voditelji lakše pratili stanje vozila mogu odabrati vozilo i pregledati njegovo stanje
Način provjere|Korisnik odabire vozilo po želji te piše je li vozilo u uporabi ili servisu, Kada je zadnji put bio registriran i na servisu te povijest osoba koje su vozile to vozilo uključujući njihove zahtjeve.
Prioritet|2
Izvor|Voditelj voznog parka

Skica pregleda službenog vozila:
![20250324_160336](https://github.com/user-attachments/assets/3ec4778a-84ae-4c45-9298-2b8ffc89eac6)

Identifikator|FZ-8
-|-
Zahtjev|Samo za voditelje, sustav omogućuje promjenu stanja vozila
Obrazloženje|Ako je vozilo izvan upotrebe potrebno je to prikazati svim zaposlenicima
Način provjere|Ako je vozilo u upotrebi već nekog zaposlenika sistem automatski zapisuje da je vozilo u upotrebi kada voditelj odobrava zahtjev te ime i prezime osobe koja ga koristi. Ako je autu potreban servis ili ako ističe registracija voditelji mogu odabrati službeno vozilo te promijeniti stanje iz moguće korištenje u na servisu
Prioritet|2
Izvor|Voditelj voznog parka

Identifikator|FZ-9
-|-
Zahtjev|Sustav omogućuje način zapisivanja kilometraže
Obrazloženje|Potrebna je točna kilometraža koju prođe vozilo kako bi voditelji znali kada je potrebno odvesti auto na servis
Način provjere|U sustavu je zapisana trenutna kilometraža automobila nakon zadnjeg servisa. Kada zaposlenik završava korištenje vozila treba upisati točnu kilometražu koju je prošao dok kilometraža koju zapisuje u zahtjevu je samo prijedlog maksimalne kilometraže koju misli koristiti. Kada napiše kilometražu ona se automatski zbraja u trenutnu kilometražu koja će postati crvena ako se taj broj približi 20000 km jer bih tada taj auto trebao ići na servis. Taj broj voditelj vraća na 0 nakon servisa
Prioritet|3
Izvor|Voditelj voznog parka

Identifikator|FZ-10
-|-
Zahtjev|Sustav omogućuje način praćenja zadnjeg servisa i registracije
Obrazloženje|Potrebno je zabilježiti datum kada je automobil zadnji put bio na servisu ili kada se registrirao za bolje praćenje sistema
Način provjere|Za svako vozilo je zapisano kada je zadnji put bio na servisu i kada se registrirao te broj dana koliko je prošlo od servisa ili registracije. Ako se taj broj približi 365 postat će crven isto kao za kilometražu. Nakon obavljenog servisa u sustavu se zapisuje trenutačni datum za buduće praćenje
Prioritet|3
Izvor|Voditelj voznog parka

Identifikator|FZ-11
-|-
Zahtjev|Sustav omogućuje izrada izvještaja svih zaposlenika koji su vozili neko vozilo između servisa
Obrazloženje|Kako bi voditelji znali tko je kada vozio koje vozilo kada se svi podatci restartiraju nakon obavljenog servisa potrebni su podatci svih osoba koje su vozile vozilo
Način provjere|Na popisu će biti prikazani svi zaposlenici koji su koristili vozilo između prijašnjeg servisa i trenutnog servisa
Prioritet|4
Izvor|Voditelj voznog parka

Identifikator|FZ-12
-|-
Zahtjev|Sustav omogućuje ručni unos svih novih zaposlenika
Obrazloženje|Ako se nova osoba zaposli tada voditelji ručno zapisuju novu osobu u sustav tako da ne može bilo tko ući u sustav
Način provjere|Voditelj sam unosi sve važne podatke koji će se automatski slati u zahtjevima kao što su ime i prezime ili radno mjesto zaposlenika
Prioritet|3
Izvor|Voditelj voznog parka

### 3.1. Dinamika realizacije zahtjeva
U inicijalnoj verziji softvera realizirani su samo zahtjevi s najvećim prioritetom što su:
* FZ-1 - Prijava radnika u sustav
* FZ-2 - Sustav će omogućiti prikaz svih službenih vozila u sustavu
* FZ-3 - Za svakog zaposlenika, sustav će omogućiti odabir svakog vozila za rezervaciju
* FZ-4 - Za svakog zaposlenika, sustav omogućuje slanje zahtjeva za rezervaciju automobila
* FZ-5 - Za svakog voditelja, sustav omogućuje primanje i odbijanje ili odobravanje zahtjeva
* FZ-6 - Sustav omogućava prestanak korištenja nekog automobila

U narednim verzijama će biti realizirani ostali zahtjevi:
* FZ-7 - Sustav omogućava pregled svakog službenog vozila
* FZ-8 - Samo za voditelje, sustav omogućuje promjenu stanja vozila
* FZ-9 - Sustav omogućuje način zapisivanja kilometraže
* FZ-10 - Sustav omogućuje način praćenja zadnjeg servisa i registracije
* FZ-11 - Sustav omogućuje izrada izvještaja svih zaposlenika koji su vozili neko vozilo između servisa
* FZ-12 - Sustav omogućuje ručni unos svih novih zaposlenika

## 4. Nefunkcionalni zahtjev
### 4.1. Izgled softvera
* NFZ-1 - Sustav će imati grafičko interakcijsko sučelje s korisnikom
* NFZ-2 - Sustav će koristiti formalan to jest korporativan stil

### 4.2. Upotrebljivost softvera
* NFZ-3 - Sustav će ponuditi mehanizme koji će smanjiti pogrešan unos kod ispunjavanja zahtjeva
* NFZ-4 - Sustav će biti lak za korištenje osobama s poteškoćama

### 4.3. Performanse softvera
* NFZ-5 - Sustav će biti brz u unošenju podatka jer uključuje dijelove samostalnog unošenja
* NFZ-6 - Sustav će biti moguć koristiti 24 sata na dan 365 dana u godini
* NFZ-7 - Sustav će omogućiti 100 korisnika simultanog korištenja

### 4.4. Izvođenje softvera i okruženje
* NFZ-8 - Sustav će raditi na Samsung i Iphone uređajima
* NFZ-9 - Sustav može raditi na računalima s instaliranim Windows 10

### 4.5. Sigurnost i privatnost
* NFZ-10 - Sustav će omogućiti odobrenje zahtjeva isključivo voditeljima
* NFZ-11 - Sustav će omogućiti zaštitu podataka korisnika aplikacije

### 4.6. Ostalo
Nema još nefunkcionalnih zahtjeva za dodatno naglašavanje

## 5. Skice zaslona
### 5.1. Skica zaslona za prijavu u sustav
![20250324_160256](https://github.com/user-attachments/assets/49116c6c-2d47-4e28-a154-03ef282da55d)

### 5.2. Skica zaslona za odabir službenog vozila
![20250324_160320](https://github.com/user-attachments/assets/76005a38-f8e1-4bb7-aba7-d0becf292a0e)

### 5.3. Skica zaslona za pregled i promjenu stanja vozila (voditelji)
![20250324_160336](https://github.com/user-attachments/assets/acb36e0c-3ed6-4c37-8b0a-7f950982570c)

### 5.4. Skica zaslona za slanje zahtjeva za rezervaciju vozila (zaposlenici)
![20250324_160330](https://github.com/user-attachments/assets/2e27b7c8-b841-4830-98c0-97d229b7121d)
