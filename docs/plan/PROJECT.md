# Opseg seminara i predaja

## Dogovoreni cilj

Tema: **identifikacija LTI SISO sustava metodom vector fitting**. Kolegij:
**Matematičko modeliranje i znanstveno računanje**. Tim: **Sara i Lovro**. Svaki član mora razumjeti cijeli projekt.

Proučiti vector fitting (VF) za linearne vremenski nepromjenjive sustave s jednim ulazom i
jednim izlazom uz rad Z. Drmača, S. Gugercina i C. Beattieja, *Quadrature-Based Vector Fitting
for Discretized H2 Approximation*, kao glavni i jedini izvor koji tim trenutačno ima.
Razraditi matematiku detaljnije od uvodne definicije, razumjeti odabranu numeričku metodu,
implementirati je u Pythonu i primijeniti na nov konkretan problem i skup podataka.
Prihvatljiva je poznata domena s drugim konkretnim problemom i podacima. Moguća je i nova
domena; istraživačka novost algoritma nije uvjet.

Lovro je 2026-10-28 naveo da seminar ima ista pravila i strukturu kao projekt
nonneg-matrix-fact-clustering, uz drugu temu i kolegij, da je priloženi rad jedini izvor i da
ovaj put rade samo Sara i on. Naziv kolegija naveo je isti dan, nakon postavljanja tijeka rada.
Vidjeti
[ADR-0001](adr/0001-seminar-scope-and-shared-understanding.md). Ne pretpostavljati da je Sara
odobrila određeni skup podataka, inačicu metode ili pregled tijeka rada.

## Što se predaje i trenutačno stanje

| Stavka | Obvezni sadržaj | Trenutačno stanje |
|---|---|---|
| Pisani seminar | Motivacija, detaljna matematika, algoritam, podaci i metodologija, eksperimenti, interpretacija, ograničenja i literatura | [Objavljen PDF od 36 stranica](../../materijali/rad.pdf); izvor u Overleafu |
| Prezentacija | Povezano objašnjenje istog modela, metode, rezultata i zaključaka | Planirana na hrvatskom; format i trajanje otvoreni |
| Python kod | Dogovorena inačica VF-a, smislene provjere i dokumentirano pokretanje koje omogućuje reprodukciju rezultata | Implementirano i provjereno; postavke u ADR-0008, okruženje u ADR-0006 |
| Rezultati | Numerički rezultati i nalazi u domeni s jasnim podrijetlom, slike i tablice te iskreno navedena ograničenja | Provedeni razvojni i završni pokusi B5–B7; [neovisna reprodukcija Z4](../izvodi/z4-reprodukcija-b.md) |

## Razumijevanje cijelog projekta

Zadatak može imati privremenog nositelja i drugu osobu koja ga pregledava. Time se ne smije
stvoriti matematički stručnjak koji jedini razumije izvod ili programerski stručnjak koji
jedini zna pokrenuti projekt. Predložena podjela na niti i međusobni pregled zapisani su u
[podjeli rada](PODJELA.md) i [ADR-0005](adr/0005-divide-work-into-end-to-end-threads.md).

Na ključnim točkama zajednički proći matematiku, algoritam, podatke, kod i interpretaciju.
Oba člana trebaju moći objasniti:

1. Odakle potječu uzorci frekvencijskog odziva, u kojim su jedinicama i kako opisuju LTI SISO
   sustav; zašto je Debyejeva aproksimacija racionalna, dok je Cole–Coleov model općenito
   neracionalan.
2. Što predstavljaju red, polovi i reziduali aproksimanta te što nije jednoznačno određeno
   (poredak polova, izbor baricentričnih točaka).
3. Što funkcija cilja najmanjih kvadrata mjeri i kako iz linearizacije, SK iteracije i
   premještanja polova slijede implementirani problemi najmanjih kvadrata.
4. Koje su tvrdnje o konvergenciji, stabilnosti i kvaliteti aproksimacije opravdane te uz koje
   pretpostavke, a što je u radu ostalo otvoreno.
5. Kako reproducirati rezultate pokretanja, protumačiti prikazane metrike i objasniti
   ograničenje ili neuspjeh.

Stvarna pitanja i preostale nejasnoće zabilježiti u zadatku ili primopredaji. Popis za provjeru
poticaj je za stvarni razgovor, a ne dokaz da se razgovor održao. Svaka osoba potvrđuje vlastito
razumijevanje; AI alat to ne može potvrditi umjesto nje.

## Dogovorene postavke i preostali posao

- Opseg i trajanje seminara i prezentacije te kriteriji ocjenjivanja, koje utvrđuje
  nastavnik. Izlaganje i predaja svih materijala su 2026-12-01 (prema Lovrinoj izjavi od 2026-11-25). Seminar i prezentaciju pišemo u Overleafu, izvan ovog repozitorija; [PDF rada](../../materijali/rad.pdf) dostupan je u [mapi materijala](../../materijali/README.md), a prezentacija će biti dodana naknadno.
- Primjena, pitanje i podaci odlučeni su u
  [ADR-0004](adr/0004-choose-debye-models-of-human-tissues.md): Gabrielov model permitivnosti
  tkiva, koji se može računati u proizvoljnim točkama i služi kao referentni model. Razine
  točnosti 5 %, 1 % i 0,1 % odlučene su u dodatku ADR-0004 od 2026-11-09. Pojas 10 MHz–10 GHz te
  razvojni i završni podskup tkiva prihvaćeni su u Z2
  ([ADR-0008](adr/0008-accept-z2-experiment-plan.md)). Temu smatramo prihvatljivom i ne tražimo prethodnu potvrdu nastavnika.
- Postavke metode: VF i QuadVF uspoređuju se s referentnom metodom fiksnih polova. Težine,
  čvorovi, prilagodba kvadrature pojasu bez parametra $L$, redovi, početni polovi, zrcaljenje,
  rješavač, izostanak regularizacije i kriterij zaustavljanja prihvaćeni su u ADR-0008. Plan je zaključan nakon
  razvojnih provjera B5 (dodatak ADR-0008).
- Unos Sarina probnog koda u repozitorij i ponovno pokretanje probnog pokusa.
- Referentna bibliotečna implementacija. Python 3.12, ovisnosti i uv odlučeni su u ADR-0006, a
  provodi ih zadatak A1.
- Referentna metoda, metrike i opseg eksperimenata prihvaćeni su u ADR-0008;
  [zapis B6](../izvodi/b6-najmanji-red.md) donosi završne rezultate i ograničenja.
- Potvrda GitHub identiteta: repozitorij je pod računom `saragrguric`, a Lovro radi kao
  `LRazum`.
- Dostupnost zaštite grana na GitHubu te povjerenje i aktivacija hookova na pojedinom računalu.

Za važne izbore pripremiti argumente i prijedlog, zatim dogovor zabilježiti u ADR-u i ažurirati
povezane dokumente. Postavljanje tijeka rada ne donosi te odluke.

## Granice opsega

Vector fitting za SISO sustave središnja je metoda. QuadVF prilagođen konačnom pojasu dio je
prihvaćene usporedbe. SobVF, RegVF i formulacija za šumne podatke proširenja su iz rada izvan
dogovorenog opsega. IRKA je u radu referentna metoda za usporedbu; njezina implementacija nije zahtjev.
MIMO sustavi i Loewnerov okvir izvan su opsega rada (rad ih spominje kao srodne pristupe ili
buduće smjerove) i nisu projektni zahtjev. Trenutačno nisu potrebni web-proizvod, postupak
objave aplikacije ni produkcijska usluga.
