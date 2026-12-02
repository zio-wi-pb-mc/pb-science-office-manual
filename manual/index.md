# ZIO — co robić teraz

**Cel: działający, odebrany system dla Działu Nauki do 31 stycznia 2027.**

**Stan 02.12.2026:** `dev` = `28ab093b`, [CI PASS](https://github.com/zio-wi-pb-mc/pb-science-office/actions/runs/46757280971). Model F02 (#261) oraz wyszukiwanie i paginacja (#257) są już na dev. Odbiór Demo [#246](https://github.com/zio-wi-pb-mc/pb-science-office/issues/246) pozostaje do wykonania.

## Teraz najważniejsze

- C: odbiór Docker Demo [#246](https://github.com/zio-wi-pb-mc/pb-science-office/issues/246) na aktualnym dev, przed pokazem pracownikom.
- A/F: scalić #248 po dwóch APPROVE, następnie #250–#252; wdrożyć uzgodniony przez A/F słownik wydziałów [#256](https://github.com/zio-wi-pb-mc/pb-science-office/issues/256); D potwierdza mapowanie historyczne. Wyszukiwanie #257 jest na dev; A może już korzystać ze wspólnego filtra w eksporcie #215.
- B: #261 scalony; poprawić spójność modelu i migracji w #262, następnie widoki/testy F02. E: minimalny dostęp #173 odebrany; kolejne prace #270/#271 i SAML2 #249. D: #259/#265, migracja próbna.
- Serwer: preferowany oddzielny host testowy, adres do uzgodnienia z administratorem. Pierwszy pokaz na danych syntetycznych.

**[Sprawdź swoje zadanie i plan pracy →](16-propozycje-zadan-po-audycie.md)**

[Dashboard i leaderboard](19-dashboard-projektu.md) · [Roadmapa](21-roadmap-3-tygodnie.md) · [Środowiska](18-srodowiska-mvp.md) · [Plan odbioru](23-plan-do-31-stycznia.md)

Po review i CI studenci scalają własne PR-y do dev. Nie czekajcie na cały moduł z rozpoczęciem testów i review.
