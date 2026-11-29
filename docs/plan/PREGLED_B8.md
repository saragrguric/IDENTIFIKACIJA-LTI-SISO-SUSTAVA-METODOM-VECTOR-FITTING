# Pregled Sarinih poglavlja seminara (B8), 2026-11-28

**Što ovo jest.** AI alat u Lovrinoj sesiji pripremio je ovaj pregled 2026-11-28, na Lovrin
zahtjev. To nije Lovrin pregled ni odobrenje dok ga Lovro ne pročita. Ne bilježi ni Sarino
slaganje. Svaki nalaz je prijedlog, a o ispravku odlučuje Sara.

**Što je pregledano.** Pregledana je snimka Overleaf projekta preuzeta 2026-11-28, uz Lovrine
datoteke niti A iz iste večeri. Obuhvaćeni su uvod, poglavlje 4, uvod poglavlja 5, odjeljci
5.1 i 5.3, poglavlje 7, odjeljci 8.2–8.6, rasprava, zaključak, dodatak i literatura. Sara je
tekst nakon toga možda mijenjala, pa nalaz koji više ne vrijedi samo prekrižite. Slajdovi B10
nisu pronađeni na Lovrinu računalu, pa nisu pregledani. Brojevi redaka odnose se na tu snimku.

**Kako je provjereno.**

- Brojke su uspoređene sa zapisima [B2](../izvodi/b2-h2-kvadratura.md),
  [B5](../izvodi/b5-razvoj.md), [B6](../izvodi/b6-najmanji-red.md),
  [B7](../izvodi/b7-osjetljivost.md), [Z4](../izvodi/z4-reprodukcija-b.md) i
  [ADR-0008](adr/0008-accept-z2-experiment-plan.md), a tvrdnje o L1 s izvornim radom.
- Brojke poglavlja 4 ponovno su izračunane neovisnom jednokratnom skriptom izvan repozitorija.
  Skripta je koristila lokalnu Gabrielovu tablicu (SHA-256 `0644be91…`) i reviziju `12724d2`.
  Ona nije pokretanje koje se citira, nego samo provjera.
- Cijeli rukopis preveden je lokalnim pdflatexom (TeX Live 2023) u 42 stranice. Prijevod je
  pokazao dvostruku oznaku, jednu nedefiniranu referencu i šest preljeva redaka.

## Ukratko

Brojke u 8.2–8.4 i tablica u dodatku podudaraju se sa zapisima B5 i B6. Provjereni su
minimumi, medijani i maksimumi iz dodatka. Izvod u poglavlju 4 u osnovi je ispravan, uz
sitne propuste navedene u dijelu C. Neovisni račun
potvrđuje gotovo sve brojke poglavlja 4: udio norme kod mišića, broj dekada i 36 od 41,
pogreške trapezne i Gauss–Legendreove formule te primjer $L=0{,}1$ i $L=10$. Iznimka je
nalaz 3.

Za predaju su najvažniji:

1. prazni odjeljci 5.3, Rasprava i Zaključak;
2. jedna brojčana pogreška u 4.4;
3. četiri mjesta gdje tekst tvrdi više nego zapisi B6, B7 i Z4;
4. tri pogreške referenci.

## A. Mora se riješiti prije predaje

1. **5.3 QuadVF je prazan** (007_metode/quadVF.tex). Na njega upućuju uvod poglavlja 5, 7.3
   i 8.5 (`sec:quadvf`). Bez njega seminar ne opisuje metodu iz naslova rada. Prijedlog
   sadržaja prema [B2](../izvodi/b2-h2-kvadratura.md), §6:
   - QuadVF je ista funkcija `vector_fit` s čvorovima i težinama (`eq:gl-tezine`);
   - parametra $L$ i retka $M_+$ nema, jer za $\alpha>0$ granica $M_+$ ne postoji;
   - to je naš odmak od L1, pa se tvrdnje L1 o QuadVF-u ne prenose automatski.
2. **Rasprava i Zaključak su prazni** (011_rasprava/rasprava.tex, zakljucak/zakljucak.tex).
   Seminar bez njih nema odgovora na istraživačko pitanje ni pregleda ograničenja.
3. **Brojčana pogreška u 4.4** (4-norma-pojas.tex:8). Rečenica „pojas nosi najviše 33 %
   norme …, a za 29 od njih manje od 5 %” miješa dvije veličine:
   - 33 % je udio **kvadrata** norme;
   - 29 je broj skupina kojima je **omjer normi** $\|H\|_{\text{pojas}}/\|H\|$ manji od 5 % (B2,
     §2, raspon 0,3–58 %).

   Po udjelu kvadrata norme ispod 5 % je 31 skupina. Prijedlog: „… najviše 33 % kvadrata
   norme, a za 29 od njih omjer $\|H\|_{\text{pojas}}/\|H\|_{\mathcal H_2}$ manji je od 5 %”.
4. **Kvadrat norme nazvan je normom** (1-h2-norma.tex:50). Za Debyejev član je
   $\|G\|^2_{\mathcal H_2}=\Delta\varepsilon^2/(2\tau)$, pa norma iznosi
   $\Delta\varepsilon/\sqrt{2\tau}$. Treba pisati „kvadrat norme je …”.
5. **Nedefinirana referenca** `sec:reproducibilnost` (010_rezultati/spojeno.tex:7). Dodatak s
   pokretanjima ne postoji. Možete ga dodati ili preformulirati rečenicu. Pokretanja koja
   rukopis koristi:
   - B5: `20261125T144135977334Z-min_order`;
   - B6: `20261125T150024274524Z-min_order`;
   - B7: `20261125T151857241449Z-sensitivity`;
   - A7: `20261125T090048328276Z-convergence`;
   - slike: `20261128T151040646704Z-figures_a7`;
   - krv: `20261125T091152576258Z-z1_blood`;
   - reprodukcija Z4 niti B: tri pokretanja u [zapisu Z4](../izvodi/z4-reprodukcija-b.md).

   Uz popis treba navesti reviziju koda, SHA-256 tablice i naredbu `uv sync`.
6. **Oznaka iza `\subsection*` daje pogrešan broj** (dodatak/tablicaskupine.tex:2). U
   prijevodu je `sec:tablica-skupine` dobio broj 10, a to je broj Zaključka. Rečenica u 8.3
   zato upućuje na krivi odjeljak. Prijedlog: numeriran dodatak (`\appendix` i
   `\section{…}`) ili tekst „u tablici na kraju rada” bez `\ref`.
7. **Dvostruka oznaka** `eq:kvadratura-os` (3-kvadratura-os.tex:10 i :89). Ista formula je
   prikazana dvaput. Prvu oznaku treba ukloniti ili prvi prikaz pisati kao `equation*`.

## B. Tvrdnje jače od zapisa (AGENTS.md, pravilo 2)

1. **Osjetljivost na N** (2-postavke.tex:61; 6-osjetljivost_uvjetovanost.tex:8 i :10).
   Tekst kaže „nije promijenila nijedan zaključak”, „na redovima koji određuju rezultate
   ($r\le10$) ni jedna presuda se ne mijenja” i „Izbor $N=240$ dakle ne mijenja zaključke”.
   [B7](../izvodi/b7-osjetljivost.md), §2, zaključuje drukčije: od redova 1–10 ispitani su samo
   4 i 8, pa pokus ne potvrđuje neovisnost svih zaključaka B6 o N. Prijedlog: „na ispitanim
   redovima 4 i 8 nijedna se presuda ne mijenja”.
2. **Uzrok lošije uvjetovanosti VF-a** (6-osjetljivost_uvjetovanost.tex:48). Rečenica „…
   jer stupci $\operatorname{diag}(h)C$ imaju drukčiju skalu” iznosi uzrok kao činjenicu. B7,
   §4, to navodi kao mogući uzrok koji nije provjeren pokusom. Usto se uspoređuju različite
   veličine: najveća uvjetovanost kroz sve VF korake i uvjetovanost samo završne matrice $C$.
3. **H2 za obje mjere** (5-hipoteze.tex:14). Plan je za $E_\infty$ izričito rekao „Isti
   ishod ne pretpostavlja se”. Zato H2 nije „podržana za obje mjere”. Prema B6, §4, podržana je
   za $E_2$, a za $E_\infty$ vrijedi isto *dodatno opažanje*, koje nije bilo unaprijed
   postavljeno.
4. **Točni brojevi statusa** (3-debyejeviModeli.tex:31; 6-osjetljivost_uvjetovanost.tex:6).
   Prema [Z4](../izvodi/z4-reprodukcija-b.md), §2–3, brojevi statusa ovise o računalu:
   - B6, `vf_log`: 628 ustaljenih i 7 kruženja ovdje, a 626 i 9 u reprodukciji;
   - B7: 0 promjena statusa uz promjenu N ovdje, a 1 u reprodukciji.

   Tablice redova se ne mijenjaju. Z4 preporučuje navoditi te brojeve kao približne, uz
   napomenu o ovisnosti o računalu.
5. **„Potvrđuje”** (4-općiModeli.tex:25). Širi raspon pomaže fiksnim polovima, ali to ne
   *potvrđuje* mehanizam. Bolje je „u skladu je s tim da …”.
6. **Uvod** (003_uvod/uvod.tex:6):
   - „Takav model je točan” proturječi poglavlju 2, gdje stoji nesigurnost ±5–15 %;
   - tvrdnja o biranju frekvencije „da se pogodi točno određeni dio tijela” nema izvor.
7. **„Gabrielov model pouzdan je tek iznad oko 1 MHz”** (4-norma-pojas.tex:5,
   2-postavke.tex:33). Tvrdnja nema izvor u repozitoriju. Poglavlje 2 navodi samo veću
   nesigurnost na niskim frekvencijama. Treba dodati izvor ili ublažiti tvrdnju.

## C. Usklađenost brojeva i oznaka

1. **Fiksni polovi za 5 %**: 15–23 pola (2-postavke.tex:43, prema B5) i 15–25 pola (:71,
   prema pokretanju A7) u istom odjeljku. Treba odabrati jedan izvor i navesti ga.
2. **Tablica uvjetovanosti** (6-osjetljivost_uvjetovanost.tex:41). Za širi raspon prema B7, §4,
   piše $4\cdot10^{2}$–$3\cdot10^{3}$ za $r=1$–4 (ne $3\cdot10^{2}$) i
   $2$–$3\cdot10^{12}$ za $r=9$–16.
3. **Kontrola iteracije** (2-postavke.tex:82):
   - prag je $\delta_m\le10^{-8}$, a ne „manji od”;
   - nedostaju statusi `poles_and_denominator_settled` (uz $q_m\le10^{-8}$),
     `max_iterations` i `invalid_relocated_poles`, koje poglavlje 6 navodi.
4. **Težine $\rho_j$ i $\rho_j^2$** (2-ls-i-h2.tex:7 i (`eq:zbroj-kvadratura`)). Cilj
   (`eq:ls-cilj`) koristi $\rho_j$, a kvadratura $\rho_j^2$, kao u L1 (1.1) i (3.3).
   Poglavlje 3 povezuje $w_k$ s $\rho_j$, a QuadVF zapravo koristi $w_k=\rho_j^2$ iz
   (`eq:gl-tezine`). Treba jednom rečenicom navesti koja je veza. To je zajednički ispravak
   s poglavljem 3.
5. **„Obični VF”** (2-ls-i-h2.tex:37). U smislu L1 (str. A633) to su jednako razmaknuti
   čvorovi uz $\rho_j=1$. U našem radu „VF” znači `vf_log`, s logaritamskim čvorovima, pa
   treba dodati „u smislu L1”.
6. **„Uz repove”** (2-ls-i-h2.tex:24). Zbroj u čvorovima aproksimira integral **bez** repova,
   a repove pokrivaju članovi $M_\pm$.
7. **LS zbroj i $\mathcal H_2$ pogreška** (3-kvadratura-os.tex:23). Zbroj je približno
   $2\pi\|H-H_r\|^2$, a ne sama pogreška.
8. **Najniži čvor** (3-kvadratura-os.tex:104). Za paran $\ell$ najniži pozitivni čvor je
   $\approx L\pi/(2(\ell+1))$, pa tablica s 3,3, 5,3, 7,3 i 8,5 dekada daje 0,3 dekade više od
   formule iznad nje. Tablica je točna, a formulu treba dopuniti.
9. **Nedefiniran $\theta$** (1-h2-norma.tex:75). Treba pisati $<(1-\alpha)\pi/2\le\pi/2$.
10. **Uvjet konačnosti integrala** (1-h2-norma.tex:37). Integral po osi konačan je i za
    nestabilnu strogo pravu funkciju bez polova na osi. Uvjet „bez polova u
    $\overline{\mathbb C_+}$” je uvjet pripadnosti prostoru $\mathcal H_2$.
11. **Za koji postupak vrijede brojke** (3-debyejeviModeli.tex:25). Rečenica „5–6 članova za
    5 %, 8–10 za 0,1 %” vrijedi za VF uz $E_\infty$. QuadVF treba 4–5 i 8–9.
12. **Dodatak**:
    - tablica navodi samo prvi naziv skupine; „Gland” pokriva pet naziva, a „Body fluid” i
      Vitreous humor;
    - nazivi su engleski, a tekst hrvatski;
    - dodatak/oznake.tex je prazan.
13. **Indeks $k$** (4-mjere.tex:34). Indeks $k$ ovdje broji točke mreže, a drugdje je to
    indeks čvora.

## D. Literatura

1. Ako Lovrin ispravak iz Overleaf paketa nije unesen, `\end{thebibliography}` stoji iza prve
   stavke (literatura/literatura.tex:9), pa se Gabriel citira kao [0].
2. Citat `Kelley2007` (uvod) nije upisan u [literaturu](../research/LITERATURE.md). Prema
   AGENTS.md, §1, rad postaje izvor tek kad ga tim doda. Rad treba upisati i navesti tko ga je
   pročitao ili ukloniti citat.
3. `Boukamp1995` i `AS1972` nalaze se u popisu literature, ali se nigdje ne citiraju.

## E. Prijevod i jezik

- Preljevi redaka:
  - 3-kvadratura-os.tex: dvije duge jednadžbe;
  - 2-postavke.tex: tablica;
  - 3-postupci.tex: tablica;
  - 6-osjetljivost_uvjetovanost.tex: tablica, 55 pt.
- Pravopis i stil:
  - „zamjenjen” → „zamijenjen” (1-h2-norma.tex:105);
  - „neaju” → „nemaju” (2-postavke.tex:33);
  - „primjeniti” → „primijeniti” (uvod);
  - „za svaki $l$” → $\ell$ (3-kvadratura-os.tex:99);
  - „Za svih 41 skupova” → „Za svaki od 41 skupa” (4.4 i 4.5);
  - nedostaje točka iza „LS rezidual” (2-ls-i-h2.tex:10);
  - „u idućem poglavlju” → „u idućem odjeljku” (fixed_poles.tex:71);
  - „ali to je samo referentna metoda pa nam je to u redu” treba napisati formalnije
    (2-postavke.tex:44).

## Provjereno bez nalaza

Izvod da Cole–Coleov član pripada $\mathcal H_2$ uz $\alpha<1/2$, a najveći $\alpha$ u tablici
je 0,3. Izvod kvadrature (3.4)–(3.5) i rubnog člana. Brojke Primjera 3.1 iz L1. Svih 55
disperzivnih naziva ima član s $\alpha>0$. Frekvencije relaksacije mišića. Kao skupine
duplikata provjerene su 41 skupina, 8 razvojnih naziva i 47 završnih naziva. Formula
`eq:gl-tezine`. Tablice 8.2–8.4 i dodatak prema B5 i B6. Tablica početnih raspona u 8.6 prema
B7. Opis plana prema ADR-0008. Licenca CC BY-NC-SA 4.0 prema data/README.md.
