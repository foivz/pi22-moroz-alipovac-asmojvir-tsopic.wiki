# Caffe bar "U miru"
## O projektu
**(Naziv softwarea)** je projekt baziran na izradi aplikacije koja bi zaposlenicima Caffe bar "U miru" olakšala i modernizirali obavljanje svojih dužnosti i zadataka tijekom radnog dana. 
## Projektni tim
Članovi tima: 
* **Marin Oroz**
1. **Prijava** - Izrada sučelja za prijavu korisnika u ulogama admina, zaposlenika ili gosta.
2. **Pregled i dodavanje rezervacije** - Admin i zaposlenik imaju mogućnost dodavanja rezervacije lokala na zahtjev gosta. Mogućnost pregleda rezervacije imaju sve uloge, dakle gost, zaposlenik i admin.
3. **Upravljanje rasporedom smjena** - Mogućnost upravljanja, uređivanja i kreiranja rasporeda smjena ima samo uloga admina.
* **Antonio Lipovac**
1. **Kreiranje narudžbe** - Gost se prijavljuje u aplikaciju (u slučaju da je na lokaciji lokala) te ima mogućnost unosa nove narudžbe pića. Pri unosu nove narudžbe se prikazuje popis ponuđenih pića i njihova cijena.
2. **Generiranje statistike za narudžbe** - Zaposlenik ili admin ima mogućnost automatskog generiranja statistike narudžbi koja se nakon generiranja šalje na e-mail vlasnika restorana.
3. **Pregled podataka o zaposleniku** - Admin i zaposlenik imaju mogućnost pregleda podataka u zaposlenicima, no samo admin ima mogućnost promjene podataka o zaposleniku te dodavanje novog zaposlenika.
* **Antun Smojvir**
1. **Kreiranje i izdavanje računa** - Zaposlenik izdaje račun gostu na kojemu se nalazi QR kod koji vodi na aplikaciju gdje se može platiti navedeni iznos, no nije nužno. U slučaju da gost izrazi želju, račun se može poslati i u PDF obliku na uneseni e-mail.
2. **Pregled cjenika pića** - Admin, zaposlenik i gost imaju mogućnost pregleda cjenik pića.
3. **Kreiranje i pregled izvještaja** - Admin ima mogućnost kreiranja izvještaja o radu za određeno vremensko razdoblje.
* **Tin Sopić**
1. **Pregled narudžbi** - Zaposlenik ima mogućnost pregleda svih narudžbi te dodjeljivanja statusa pojedine narudžbe.
2. **Izmjena cjenika pića** - Admin ima mogućnost izmjene cjenika pića te ispisa cjenika u PDF obliku.
3. **Odobravanje rezervacije** - Admin pregledava i upravljaju na dodane rezervacije gostiju. Slanje obavijesti o rezervaciji gostu.

Mentor: **Marko Mijač**
## Opis aplikacijske domene
Ovaj projekt je usmjeren na izradu aplikacije koja će ubrzati i pojednostaviti rad ugostiteljskih lokala, odnosno kafića. Cilj je implementacija aplikacije u informacijski sustav kafića te tako prilagoditi rad kafića prema aplikaciji koja bi zaposlenicima i adminima olakšala određene zadatke i funkcije.

Razlog odabira ove tematike je ta što, po iskustvu, ugostiteljski lokali, pa s tim i kafići, često funkcioniraju u neorganiziranom okruženju u kojemu se ne zna tko što radi i slično. Pomoću ove aplikacije bi pokušali organizirati rad kafića te pojednostaviti određene dnevne zadatke i funkcije zaposlenika, a samim time i ubrzali njihov rad. S tim bi povećali zadovoljstvo gostiju jer će prije biti posluženi, ali i njima omogućili drugačije načine obavljanja određenih radnji kao što su naručivanje pića, plaćanje računa, iznajmljivanje prostora i slično.

Dakle, prijava gosta bi se vršila preko QR koda koji bi se nalazio na stolu u kafiću te bi on vodio na formu za prijavu. U slučaju da nema QR koda, može se prijaviti i otvaranjem aplikacije pri čemu bi se provjeravala lokacija gosta. Gostu se odma nudi opcija naručivanja pri kojoj se vidi cjenik pića, a potvrdom narudžbe zaposleniku stiže obavijest o novoj narudžbi koju može početi pripremati. Zaposlenik izdaje račun na kojem se nalazi QR kod preko kojeg je moguće platiti isti, no može se i klasično gotovinom. 

Što se tiče funkcija zaposlenika, on može pregledati cjenik pića, generirati statistiku narudžbi, pregledati i dodati rezervaciju i pregledati podatke o zaposlenicima. Admin može sve što i zaposlenik uz dodatne funkcije kao što su izmjena cjenika pića, odobravanje rezervacije, kreiranje i uređivanje podataka o zaposleniku, upravljanje rasporedom smjena te kreiranje izvještaja za određeni vremenski period. Ulogu admina ima vlasnik kafića te šef smjene.

## Tehnologije i oprema
* Microsoft Visual Studio 2022
* Microsoft Project 2013
* C# (.NET Framework)
* Microsoft SQL Server
* GitHub
* GitHub Classroom
* Microsoft Word
* Draw.io
* Visual Paradigm
