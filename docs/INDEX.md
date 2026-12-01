# Dokumentacija projekta

[Uvod i pokretanje](../README.md) · **[Pisani rad (PDF)](../materijali/rad.pdf)** ·
**[Prezentacija (PDF)](../materijali/prezentacija.pdf)** · [Materijali za predaju](../materijali/README.md)

## Rezultati i reprodukcija

- [Glavni eksperiment B6](izvodi/b6-najmanji-red.md): najmanji pronađeni redovi na 36 završnih skupina tkiva, usporedbe metoda i ograničenja.
- [Osjetljivost i uvjetovanost B7](izvodi/b7-osjetljivost.md): utjecaj broja čvorova i početnih polova.
- [Neovisna reprodukcija Z4](izvodi/z4-reprodukcija-b.md): ponavljanje B5–B7 iz čistog klona; podudaranje tablica i razlike statusa petlje među računalima.
- [Razvojni pokusi B5](izvodi/b5-razvoj.md): provjera razvojnih kriterija i usporedba s probnim pokusom.
- [Ponašanje iteracija A7](izvodi/a7-konvergencija.md): razvojne skupine, rang, zaustavljanje i slike iteracija.
- [Podaci](../data/README.md): izvor Gabrielove tablice, priprema i ograničenja.

## Matematika i implementacija

- [Model, racionalni problem i SK iteracija — A3](izvodi/a3-problem-sk.md).
- [Premještanje polova i završni reziduali — A5](izvodi/a5-polovi-reziduali.md).
- [VF petlja i sintetičke provjere — A4](izvodi/a4-implementacija.md).
- [Norma H2, kvadratura i QuadVF — B2](izvodi/b2-h2-kvadratura.md).
- [Metodologija](plan/METHODOLOGY.md): oznake, matematička razrada i postavke pokusa.
- [Prihvaćeni plan Z2](plan/Z2_PRIJEDLOG.md): skupine, čvorovi, težine, redovi i vrednovanje.
- [Literatura](research/LITERATURE.md): izvori i vodič kroz izvorni rad.

## Projekt i suradnja

- [Opseg i predaja](plan/PROJECT.md), [zadaci i povijest rada](plan/TASKS.md).
- [Podjela rada](plan/PODJELA.md), [nit A — Lovro](plan/podjela/a-lovro.md), [nit B — Sara](plan/podjela/b-sara.md).
- [Ishod početnog sastanka Z0](plan/Z0_PRIJEDLOG.md) i [vodič za prolaz Z1](plan/Z1_PROLAZ.md).
- [Pravila repozitorija](../AGENTS.md), [protokol promjena](CHANGE_PROTOCOL.md).
- [Struktura i provjere](plan/PIPELINE.md), [pregled i nalazi](plan/AI_REVIEW.md).

## Zapisi odluka

- [Format zapisa](plan/adr/README.md).
- [ADR-0001](plan/adr/0001-seminar-scope-and-shared-understanding.md): opseg i zajedničko razumijevanje.
- [ADR-0002](plan/adr/0002-workflow-and-reproducibility.md): tijek rada i ponovljivost.
- [ADR-0003](plan/adr/0003-human-authorship-of-ai-assisted-work.md): autorstvo.
- [ADR-0004](plan/adr/0004-choose-debye-models-of-human-tissues.md): odabir Debyejevih modela tkiva.
- [ADR-0005](plan/adr/0005-divide-work-into-end-to-end-threads.md): podjela na dvije niti.
- [ADR-0006](plan/adr/0006-choose-python-environment.md): Python 3.12 i uv.
- [ADR-0007](plan/adr/0007-ai-tool-acts-for-its-user-in-git.md): ovlaštene Git i GitHub radnje.
- [ADR-0008](plan/adr/0008-accept-z2-experiment-plan.md): prihvat i zaključavanje plana eksperimenata.
