## Projektni zadatak – Play Trade (trgovina i razmjena društvenih igara)

Projektni zadatak grupe Tim1, u sklopu predmeta Programsko inženjerstvo, obuhvaćao je izradu web-aplikacije za kupnju, prodaju i razmjenu društvenih igara između korisnika. Motivacija za izradu aplikacije proizašla je iz potrebe korisnika za centraliziranom platformom na kojoj mogu ponuditi igre koje više ne koriste, razmijeniti ih s drugim korisnicima ili pronaći nove igre prema vlastitim preferencijama (težina igre, broj igrača, trajanje igre i slično).

Projekt je trajao 14 tjedana, uz dva formalna ocjenjivanja – u 7. tjednu i na kraju projekta u 14. tjednu.

Aplikacija omogućuje:

registraciju i prijavu korisnika (profil, sign up / login)

objavu oglasa za društvene igre (upload oglasa)

pregled i pretraživanje igara prema kriterijima poput težine, broja igrača,...

interakciju između korisnika vezanu uz ponudu i potražnju igara

## Izazovi tijekom provedbe projekta

Tijekom razvoja projekta suočili smo se s nizom izazova koje smo podijelili u tri glavne kategorije.

### 1) Timski rad

Timski rad se pokazao jednim od najvećih izazova tijekom projekta. Posebno su bili zahtjevni dijelovi aplikacije koji su bili međusobno snažno povezani, a na kojima je radilo više članova tima. Takve cjeline zahtijevale su vrlo preciznu komunikaciju i usklađenost vremenskih rokova.

U ranim fazama projekta komunikacija unutar tima nije bila dovoljno strukturirana, što je povremeno dovodilo do neusklađenosti u implementaciji. Kako je projekt napredovao, unaprijedili smo način komunikacije uvođenjem jasnije dokumentacije i preciznijeg definiranja odgovornosti, čime se značajno poboljšala suradnja unutar tima.

### 2) Tehnički (implementacijski) izazovi

Tehnički izazovi prvenstveno su proizlazili iz nedovoljne upoznatosti članova tima s radnim okvirima Spring Boot (backend) i React (frontend), koji su bili obvezni za izradu projekta. Prvih 4–5 tjedana bilo je velikim dijelom posvećeno upoznavanju s tehnologijama, postavljanju razvojnog okruženja i razumijevanju arhitekture aplikacije.

Kako je projekt sazrijevao, fokus problema se pomaknuo na integraciju pojedinih komponenti sustava – povezivanje baze podataka, backend logike i frontend prikaza. Za rješavanje takvih problema organizirali smo zajedničke sastanke na kojima smo analizirali problem od njegovog izvora (npr. strukture baze podataka) do krajnjeg prikaza na korisničkom sučelju.

### 3) Vanjske kompatibilnosti

Problemi vanjskih kompatibilnosti pojavili su se prilikom rada s dodatnim servisima i alatima, poput deploya aplikacije i autentifikacijskih servisa. Većina korištenih alata imala je više verzija, pri čemu su besplatne verzije često imale stroga ograničenja i slabiju dokumentaciju.

Unatoč početnim poteškoćama, nakon uspješne implementacije i razumijevanja specifičnosti pojedinog servisa, njihova daljnja primjena u projektu bila je stabilna i učinkovita.

Organizacija rada i stečena znanja

Projekt je bio podijeljen u dva glavna dijela:

izradu dokumentacije i arhitekturnog rješenja

implementaciju i testiranje programskog koda

Prvih 7 tjedana bilo je primarno posvećeno dokumentaciji i dizajnu sustava, dok je ostatak vremena bio usmjeren na razvoj funkcionalnosti i testiranje aplikacije.

Tijekom projekta unaprijedili smo znanja iz:

CSS-a, Jave i SQL-a

oblikovanja i modeliranja baza podataka

rada s radnim okvirima React i Spring Boot

timskog rada, vođenja projekta i dokumentiranja programske potpore

Budući da je ovo bio prvi veći projekt za većinu članova tima, stečeno je vrijedno iskustvo u povezivanju različitih dijelova aplikacije. Projekt bi se mogao izvesti brže i kvalitetnije uz veće početno poznavanje korištenih tehnologija i realnije planiranje rokova.

Mogućnosti daljnjeg razvoja

Daljnji razvoj aplikacije mogao bi se usmjeriti na dovršavanje funkcionalnosti koje nisu u potpunosti implementirane, kao što su:

lanci razmjene igara (logika i baza su pripremljeni, ali nije dovršena cijela obrada)

integracija vanjskog servisa za prikaz dodatnih informacija o igrama (npr. recenzije, izdavači)

Dodatno, aplikacija bi se mogla unaprijediti uvođenjem novih funkcionalnosti:

chatbot za informacije o dostupnim igrama i oglasima

sustav autentifikacije igara (npr. potvrda stanja ili originalnosti)

sustav za procjenu vrijednosti igre pri prodaji ili razmjeni

implementacija online plaćanja

razvoj mobilne aplikacije za pametne telefone