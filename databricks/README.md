# BRZAKORPA

### Kontekst
BrzaKorpa je e-commerce firma koja posluje u 5 gradova Srbije. Cilj projekta je obrada podataka sistema za dostavu BrzaKorpe korišćenjem Medallion arhitekture. Podaci se obrađuju kroz tri sloja: Bronze, Silver i Gold. Bronze čuva izvorne, primljene podatke, Silver sadrži očišćene i transformisane podatke, dok Gold predstavlja agregirane podatke za poslovnu analizu i donošenje odluka. Osnovu Medallion arhitekture čine podaci o samim dostavama, dok se oko njih nalaze inertnije tabele, šifarnici kao što su: kurirske_sluzbe, zone_dostave, ocene_kupaca, nacini_placanja itd. 

### Bronze sloj: 
Izvorni, sirovi podaci se zaprimaju u obliku dnevnih csv fajlova (čuvaju se u Volume) koji se u celosti (svi primljeni podaci) upsertuju u Bronze kolonu '`**dostava**`' (MERGE prema delivery_id) uz dodatak podataka o poreklu, imena fajla iz kog potiču (`izvorni_fajl`) i vremena učitavanja (`ucitano_u`). Određeni broj kasnih večernjih dostava se prima u fajlu narednog dana.
U tabeli `dostava`, pored metapodataka, svaki red **predstavlja jednu dostavu** (`delivery_id`) koja sadrži jedan ili više paketa (`package_count`) određene vrednosti (`order_value`) koje je određenog datuma u određeno vreme (`pickup_datetime`, `dropoff_datetime`) izvršila određena kurirska služba (`courier_id`), preuzimajući porudžbinu sa određene lokacije (`pickup_location_id`), otpremajući je na određenu lokaciju (`dropoff_location_id`), sa dodatnim podacima o vremenu, razdaljini (`delivery_distance`), načinu plaćanja (`payment_type`) i strukturi troškova (`delivery_fee`, `handling_fee`, `extra_fee`). 

### Silver sloj: 
U Silver sloju se podaci prenose iz Bronze tabele prenose u Silver tabelu `delivery`, gotovo iste strukture kolona, ali se u Silver sloju podaci čiste na sledeći način:
- Uklanjanje duplikata: uklanjanje potpuno dupliranih redova ili duplikata po ključu
- Validacija cena: isključivanje dostava sa negativnom vrednošću delivery_fee
- Validacija vremena: isključivanje dostava kod kojih je vreme isporuke pre ili jednako vremenu preuzimanja
- Validacija paketa: isključivanje dostava sa praznim ili brojem paketa 0 
- Konverzija tipova: konverzija datuma, vremena i numeričkih vrednosti u odgovarajuće tipove
- Izračunavanje trajanja isporuke: dodavanje kolone `trajanje_min`, koja predstavlja trajanje dostave u minutima
- Provera nedostajućih vrednosti: identifikacija i obrada NULL vrednosti u ključnim kolonama.

### Gold sloj: 
Gold sloj sadrži agregirane podatke u tabelama koje odgovaraju poslovnim potrebama BrzeKorpe i omogućavaju sagledavanje različitih dimenzija poslovanja.

**Tabela 1: Dostave po regionu po kurirskoj službi.**

Daje pregled dostava po regionima (gradovima) prema kurirskoj službi. U ovoj tabeli jedan red je jedna kombinacija regiona i kurirske službe. Služi za praćenje regionalnog poslovanja i poređenje kurirskih službi unutar istog regiona, kao i pregled  rezultata iste službe između različitih regiona. Podaci se mogu povezivati sa drugim tabelama preko regiona i kurirske službe, uz odgovarajuće ključeve. 
Sadrži:
- kurirsku službu
- region
- agregiran broj dostava
- prosečno vreme dostave
- minimalnog i maksimalnog vremena dostave prema udaljenosti
- procenat dostava koje prevazilaze obećano vreme
- ukupne i prosečne razdaljine,
- kao i agregirano zadovoljstvo korisnika.

**Tabela 2: Dostave po danu po regionu.**

Daje pregled dnevnih fluktuacija poslovanja po regionu, odnosno objašnjava vremenske trendove, kako se obim i efikasnost dostave razlikuju po danima (u nedelji) i regionima. 
Jedan red predstavlja dostave jednog dana u jednom regionu. Na ovaj način omogućena je analiza dnevnih trendova, poređenje radnih dana i vikenda, identifikacija perioda sa povećanim obimom dostava i praćenje kvaliteta usluge kroz vreme. Tabela se može povezivati sa tabelom regiona preko regiona, a sadrži:
- vremensku odrednicu (datum i dan u nedelji)
- region
- agregiran broj dostava
- prosečno vreme dostave
- minimalnog i maksimalnog vremena dostave prema udaljenosti
- procenat dostava koje prevazilaze obećano vreme
- kao i agregirano zadovoljstvo korisnika.


Prilog: ERD
![image_1796599153986.png](./image_1796599153986.png "image_1796599153986.png")