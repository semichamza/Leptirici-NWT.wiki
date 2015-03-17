# O projektu
...

## Specifikacija aplikacije po modulima

1. Sistemski modul
- tipovi korisnika: gost, prijavljeni korisnik
- prijavljeni korisnik može imati privilegije: administrator, standardni korisnik
2. Registracija korisnika i prijava na aplikaciju
- nudi se opcija gostu da se registrira gdje se otvara prozor za registraciju gdje on unosi potrebne podatke i pravi nalog
- ukoliko korisnik ima već kreiran nalog onda je dovoljno uraditi prijavu
3. Korisnički modul
- standardni korisnik ima uvid u informacije o svom profilu kao i privilegije da upravlja istim
- također moguće je i brisanje naloga (tačnije deaktivacija)
- omogućeno je kreiranje projekata i pregled istih koji su u relaciji sa prijavljenim korisnikom
- ovo je ujedno i feed modul za korisnika gdje će mu biti prikazani i njegovi projekti i taskovi
4. Admin modul
- korisnik prijavljen kao administrator ima pregled korisnika kao i mogućnost brisanja istih
5. Upravljanje projektima
- nakon što korisnik kreira projekat, on je automatski i njegov vlasnik i ima pristup kontrolisanju i upravljanju istim, kao npr. dodavanje korisnika koji su dio tog projekta i neke druge osobine važne za upravljanje i definiciju projekta
- na uvid će biti dat i pregled dosad urađenog na projektu i aktivnih stvari u njemu
6. Upravljanje taskovima
- kada je kreiran projekat, onda je moguće i ubacivati taskove (zadatke) u njega što će biti omogućeno
- taskovi se dodjeljuju korisnicima koji su dio projekta sa određenom estimacijom i nivoom važnosti
- task u zavisnosti od toga dokle je sa završetkom može biti u stanju "aktivno", "u progresu", "na čekanju"
- ukoliko je task uspješno završen on se označava kao gotov
7. Modul za komentare na taskovima
- na svakom tasku će biti omogućeni komentari gdje će korisnici moći brzo i lahko da razmjenjuju svoja mišljenja vezana za task (doduše mogu vezano i za žene, nema restrikcija :smile: )
8. Projektna dokumentacija

