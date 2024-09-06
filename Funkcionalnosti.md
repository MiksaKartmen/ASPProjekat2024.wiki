# Implementirane funkcionalnosti
Projekat je izrađen u skladu sa svim principima dobre prakse u softverskom inženjeringu, što osigurava visoku kvalitetu, održivost i skalabilnost sistema. Sledeće funkcionalnosti su implementirane:

## Autentifikacija i autorizacija
Registracija korisnika: Proces registracije novih korisnika sa potvrdom putem emaila. Kada se korisnik registruje moze da se uloguje sa mail-om i sifrom koje je upisao. Autorizacija pomoću JWT tokena: Osigurava bezbedan pristup zaštićenim delovima aplikacije korišćenjem JSON Web Tokena.

## CRUD operacije
CRUD (kreiranje, čitanje, ažuriranje, brisanje) za sve tabele: Omogućava kompletno upravljanje podacima u bazi, obezbeđujući fleksibilnost i kontrolu nad informacijama. Neke tabele nemaju mogućnost neke funkcionalnosti gde sam uvideo da je to bespotrebno. Kao primer dajem azuriranje cene, u tabelu se unosi novi zapis kad želimo da ažuriramo cenu nekog jela kako bi zadržali prethodne cene.
Omogućeno je i dohvatanje podataka iz skoro svih tabela sa pretragom po ključnim rečima: Omogućava korisnicima brzo i efikasno pretraživanje podataka. Dohvatanje podataka iz svih tabela po ID-u: Precizno dohvatanje specifičnih zapisa iz baze podataka.

## Validacija
Validacija svakog endpointa koji menja stanje sistema. Svako dodavanje, brisanje i ažuriranje se detaljno provera pomoću validatora.

## Rezervacija
Rezervacija stola za neki obrok. Korisnik unosi svoje podatke, datum i vreme rezervacije i broj ljudi. Urađena je detaljna provera da sto može da prihvati taj broj ljudi, da rezervacija bude minimum 2 sata posle prethodne rezervacije za taj sto. Za svaku proveru se ispisuje poruka koja objašnjava zašto korisnik ne može da izvrši rezervaciju. U suprotnom, rezervacija se zapisuje u bazu.

## Filtriranje i paginacija
Filtriranje proizvoda: Napredne opcije filtriranja kako bi korisnici lako pronašli proizvode koji im odgovaraju. Paginacija rezultata pretrage: Podela rezultata pretrage na strane za lakše pregledanje.

## Logovanje
Logovanje svih use case-ova omogućava detaljno praćenje svih operacija koje se izvršavaju u sistemu radi lakšeg praćenja i dijagnostike, uz dodatnu mogućnost prikaza svih logova sa filtriranjem po različitim kriterijumima i paginacijom.Logovanje grešaka: Beleženje svih grešaka koje se javljaju, omogućavajući bržu identifikaciju i rešavanje problema.

## Globalni middleware
Globalni middleware za hvatanje svih mogućih grešaka: Centralizovano upravljanje greškama koje poboljšava stabilnost sistema.

## Granulacija prava pristupa
Granulacija use case-ova na nivou korisnika: Detaljno definisanje prava i mogućnosti svakog korisnika, omogućavajući preciznu kontrolu pristupa.

## Slanje mejlova
Slanje mejla pri registraciji korisnika: Automatsko slanje mejlova za potvrdu registracije, čime se poboljšava sigurnost i komunikacija sa korisnicima.

## Upload slika
Upload slika za korisnika i galeriju: Omogućava dodavanje i ažuriranje slika korisnika i galerije.

## Komande i upiti
Svi use case-ovi su podeljeni na komande i query: Jasna separacija odgovornosti unutar sistema, poboljšavajući čitljivost i održivost koda.

## Dodatne funkcionalnosti
I mnoge druge dodatne funkcionalnosti koje čine sistem robusnim i fleksibilnim, spremnim za buduće nadogradnje i proširenja.

## Funcionalnosti i UseCase-ovi
![aspUseCase](https://github.com/user-attachments/assets/330f5a1f-390f-4b25-b4f2-cdebba407e3c)
![aspUseCase2](https://github.com/user-attachments/assets/60f7e52b-a65a-40fd-bd57-b4ae03d8f119)
