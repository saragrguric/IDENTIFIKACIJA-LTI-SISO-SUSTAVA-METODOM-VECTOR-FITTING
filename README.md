# Identifikacija LTI SISO sustava metodom vector fitting

Seminarski projekt **Sare i Lovre** iz kolegija **Matematičko modeliranje i znanstveno
računanje**. Projekt povezuje matematički izvod metode vector fitting (VF), implementaciju
u Pythonu i primjenu na modeliranje dielektričnih svojstava ljudskih tkiva.

**[Pisani rad (PDF)](materijali/rad.pdf)** · [Rezultati](docs/izvodi/b6-najmanji-red.md) ·
[Dokumentacija](docs/INDEX.md)

## Problem i pristup

Gabrielov Cole–Coleov model opisuje ovisnost permitivnosti tkiva o frekvenciji. U ovom
projektu aproksimiramo ga racionalnim modelima i istražujemo koliko je Debyejevih članova
(realnih negativnih polova s pozitivnim rezidualima) potrebno za zadanu točnost u pojasu
**10 MHz–10 GHz**.

Uspoređujemo VF, inačicu temeljenu na kvadraturi prilagođenu konačnom frekvencijskom pojasu
(QuadVF) i referentnu metodu s fiksnim polovima. Modele vrednujemo najvećom relativnom
pogreškom permitivnosti i relativnom $\mathcal{H}_2$ pogreškom na pojasu, za razine točnosti
5 %, 1 % i 0,1 %. Pronađeni redovi ovise o postupku i njegovim postavkama; nisu dokaz
matematički najmanjeg mogućeg reda.

Teorijska je osnova rad Z. Drmača, S. Gugercina i C. Beattieja,
*Quadrature-Based Vector Fitting for Discretized H2 Approximation*
(SIAM Journal on Scientific Computing, 2015). [Pregled literature](docs/research/LITERATURE.md)
povezuje izvor s izvodima u projektu, a [opis podataka](data/README.md) objašnjava Gabrielov
model, pripremu tablice i njezina ograničenja.

## Rad, prezentacija i rezultati

Rad i prezentacija izrađuju se u Overleafu. PDF rada dostupan je u zajedničkoj mapi
[materijali](materijali/); prezentacija će biti dodana naknadno.

Matematička razrada, implementacija i zapisi eksperimenata dostupni su u repozitoriju:

- [VF i SK iteracija](docs/izvodi/a3-problem-sk.md),
  [polovi i reziduali](docs/izvodi/a5-polovi-reziduali.md) te
  [kvadratura i QuadVF](docs/izvodi/b2-h2-kvadratura.md).
- [Glavni eksperiment](docs/izvodi/b6-najmanji-red.md): najmanji pronađeni redovi na završnim
  skupinama tkiva, usporedbe metoda i ograničenja zaključaka.
- [Osjetljivost i uvjetovanost](docs/izvodi/b7-osjetljivost.md) te
  [neovisna reprodukcija rezultata](docs/izvodi/z4-reprodukcija-b.md).

## Sadržaj repozitorija

| Mapa | Sadržaj |
|---|---|
| [materijali](materijali/) | Mjesto za završni rad i prezentaciju iz Overleafa |
| [src/vfdebye](src/vfdebye/) | Model tkiva, VF, kvadratura, mjere pogreške i referentna metoda |
| [experiments](experiments/) | Skripte za ponovljive eksperimente i izradu slika |
| [tests](tests/) | Numeričke provjere implementacije |
| [data](data/) | Upute i skripta za pripremu ulaznih podataka |
| [docs](docs/INDEX.md) | Matematički izvodi, rezultati, metodologija i projektna dokumentacija |

## Pokretanje

Potrebni su Git i [uv](https://docs.astral.sh/uv/). Iz korijena repozitorija pripremite
zaključano Python 3.12 okruženje i pokrenite provjere na sintetičkim sustavima:

```bash
uv sync --locked
uv run python experiments/vf_checks.py
```

Za eksperimente na tkivima najprije pripremite Gabrielovu tablicu prema
[uputama za podatke](data/README.md):

```bash
uv run python data/fetch_gabriel.py
uv run python experiments/min_order.py --experiments final_base
```

Pokretanja spremaju postavke, podatke o podrijetlu i rezultate u lokalnu mapu
results/runs/, koja je isključena iz Gita. Točne naredbe i identifikatori izvornih
pokretanja navedeni su uz pojedine [zapise rezultata](docs/INDEX.md).

Za cjelovitu provjeru dokumentacije, alata i numeričkog koda pokrenite:

```bash
uv run --no-project python tools/check_before_stop.py
```

Za snalaženje u dokumentaciji služi [kazalo](docs/INDEX.md). Upute za suradnju nalaze se u
[AGENTS.md](AGENTS.md), a detalji okruženja i provjera u
[tijeku rada](docs/plan/PIPELINE.md).
