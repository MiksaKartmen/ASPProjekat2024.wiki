# Dizajn baze podataka
![aspBaza](https://github.com/user-attachments/assets/a3e1b47d-9ce3-4174-8814-7d2c3d9be804)

# Opis baze podataka
Ova baza podataka je dizajnirana da podrži sve funkcionalnosti koje su implementirane u projektu. Struktura baze je prilagođena specifičnim potrebama restorana.

Stavke sa menija: Svaka stavka iz menija (MenuItems tabela) pripada jednoj kategoriji, a kategorija može da ima podkategorije. Svaka stavka ima svoju posebnu cenu, ima određeno vreme od kada do kada se služi to jelo (doručak, ručak, večera), jedno jelo može da se posluži u više obroka.

Reyervacija: Korisnik može da napravi rezervaciju koja je povezana sa predordeđenim stolovima u restoranu. Svaki sto ima određen broj ljudi koji prihvata i u rezervaciji se pored svega upisuje i broj ljudi.

Korisnici: Svaki korisnik ima definisan skup funkcionalnosti koje može da izvršava. Ove funkcionalnosti su definisane u tabeli UserUseCases, koja omogućava precizno upravljanje pravima i dozvolama korisnika u sistemu.

Baza podataka je dizajnirana tako da bude efikasna i laka za proširenje, omogućavajući buduće nadogradnje i dodavanje novih funkcionalnosti bez potrebe za značajnim promenama u postojećoj strukturi.
