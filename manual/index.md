# ZIO — co robić teraz

**Cel: działający, odebrany system dla Działu Nauki do 31 stycznia 2027.**

**Stan 02.12.2026:** `dev` = `cbb89a82`, [CI PASS](https://github.com/zio-wi-pb-mc/pb-science-office/actions/runs/46867241625). Model F02 (#261), wyszukiwanie i paginacja (#257) oraz podstawowe operacje finansowe (#248) są na dev. Odbiór Demo [#246](https://github.com/zio-wi-pb-mc/pb-science-office/issues/246) pozostaje do wykonania.

## Teraz najważniejsze

- C: odbiór Docker Demo [#246](https://github.com/zio-wi-pb-mc/pb-science-office/issues/246) na aktualnym dev, przed pokazem pracownikom.
- A/F: #248 scalony; teraz #250 (korekty), [#273](https://github.com/zio-wi-pb-mc/pb-science-office/pull/273) (wydziały, aktualizacja po #248), następnie #251 (rezerwy) i #252 (interfejs finansów). D potwierdza mapowanie historyczne wydziałów. Wyszukiwanie #257 jest na dev; A może już korzystać ze wspólnego filtra w eksporcie #215.
- B: #261 scalony; poprawić spójność modelu i migracji w #262, następnie widoki/testy F02. E: minimalny dostęp #173 odebrany; kolejne prace #270/#271 i SAML2 #249. D: #259/#265, migracja próbna.
- Serwer: preferowany oddzielny host testowy, adres do uzgodnienia z administratorem. Pierwszy pokaz na danych syntetycznych.

**[Sprawdź swoje zadanie i plan pracy →](16-propozycje-zadan-po-audycie.md)**

[Dashboard i leaderboard](19-dashboard-projektu.md) · [Roadmapa](21-roadmap-3-tygodnie.md) · [Środowiska](18-srodowiska-mvp.md) · [Plan odbioru](23-plan-do-31-stycznia.md)

Po review i CI studenci scalają własne PR-y do dev. Nie czekajcie na cały moduł z rozpoczęciem testów i review.
