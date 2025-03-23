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
* Odobravanje/odbijanje zahtjeva
* Pregled stanja službenog vozila

### 2.3. Karakteristike korisnika
Softversko rješenje AuGo će koristiti dvije vrste korisnika, zaposlenici i voditelji. Korisnička uloga voditelj će imati veća prava od korisničke uloge zaposlenik. Zaposlenici će moći vidjeti koja su vozila u uporabi, na servisu ili moguće korištenje. Za one koje imaju moguća korištenja mogu poslati zahtjev za uporabu. Voditelji mogu vidjeti koji zaposlenik vozi koje vozilo i povijest vožnje na svakom vozilo kao i trenutačno stanje svakog vozila (kilometraža, zadnji datum servisiranja i registracije). Još mogu odobravati i odbijati zahtjeve zaposlenika. Svaki će se radnik morati prijaviti u sustav da se može pratiti koja je osoba koristila koje vozilo na koliko dugo. Voditelji će morati imati napredniju računalnu i tehničku pismenost od zaposlenika.

### 2.4. Ograničenja
Softversko rješenje AuGo nema nikakva stroga ograničenja korisnika. Voditelji su potrebni vidjeti koje je vozilo svaki zaposlenik koristio te koga su ostali voditelji odobrili za korištenje automobila. Zaposlenici moraju moći vidjeti koristi li neki drugi zaposlenik neko službeno vozilo i moguću komunikaciju s voditeljima za odobrenje vozila.

### 2.5. Pretpostavke i ovisnosti
Ne očekuju se nikakve izmjene zahtjeva niti krucijalne promjene za mijenjanje softverskih zahtjeva.

### 2.6. Ostalo
Nema još nekih aspekta za dodatno obrazloženje.

## 3. Funkcionalni zahtjev
### 3.1. Dinamika realizacije zahtjeva

## 4. Nefunkcionalni zahtjev
### 4.1. Izgled softvera
### 4.2. Upotrebljivost softvera
### 4.3. Performanse softvera
### 4.4. Izvođenje softvera i okruženje
### 4.5. Sigurnost i privatnost
### 4.6. Ostalo

## 5. Skice zaslona
skica
