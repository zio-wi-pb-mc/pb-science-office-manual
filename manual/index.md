# ZIO — co robić teraz

**Cel: działający system dla Działu Nauki do 31 stycznia 2027 r.**

**Stan 01.12.2026:** trwały model projektów, CRUD i kontrola dostępu są już na `dev` (`9fe7513`, [CI PASS](https://github.com/zio-wi-pb-mc/pb-science-office/actions/runs/46701466947)). Najpierw niezależny odbiór [#246](https://github.com/zio-wi-pb-mc/pb-science-office/issues/246) i pokaz Działowi Nauki. Serwer testowy jest w uzgodnieniu; lokalnych testów nie odkładamy.

## Priorytety integracji — 1 grudnia

- [#272](https://github.com/zio-wi-pb-mc/pb-science-office/pull/272) jest na `dev`: dodatkowe testy dostępu dwóch kont; #174 i #240 zamknięte jako zastąpione.
- F: [#269](https://github.com/zio-wi-pb-mc/pb-science-office/pull/269) ma CI PASS i niezależne APPROVE. Po integracji jawny seed projektów, następnie seed kont. Uzgodnić kolejność z finansami #248 oraz wyszukiwaniem #257.
- B: #261 → #262 → #263, testy [#268](https://github.com/zio-wi-pb-mc/pb-science-office/pull/268) i #245 równolegle. #261/#263 wymagają aktualizacji względem `dev`.
- E/F: [#270](https://github.com/zio-wi-pb-mc/pb-science-office/pull/270) scenariusze dostępu, [#271](https://github.com/zio-wi-pb-mc/pb-science-office/pull/271) panel przypisań — review i integracja po #269.
- C: #246 wykonać już na bieżącym `dev`, powtórzyć po #269. Nie czekać na finanse, SAML2 ani VM.

## Najbliższe zajęcia i kolejny tydzień

| Zespół | Najbliższe zadania | Kolejny krok |
|---|---|---|
| A | Finanse [PR #248](https://github.com/zio-wi-pb-mc/pb-science-office/pull/248) → [PR #250](https://github.com/zio-wi-pb-mc/pb-science-office/pull/250) → [PR #251](https://github.com/zio-wi-pb-mc/pb-science-office/pull/251) → [PR #252](https://github.com/zio-wi-pb-mc/pb-science-office/pull/252); niezależny odbiór [#264](https://github.com/zio-wi-pb-mc/pb-science-office/issues/264) | Raporty i CSV [#215](https://github.com/zio-wi-pb-mc/pb-science-office/issues/215), porównanie sald |
| B | F02 [PR #261](https://github.com/zio-wi-pb-mc/pb-science-office/pull/261) → [PR #262](https://github.com/zio-wi-pb-mc/pb-science-office/pull/262) → [PR #263](https://github.com/zio-wi-pb-mc/pb-science-office/pull/263), testy [#244](https://github.com/zio-wi-pb-mc/pb-science-office/issues/244)/[#245](https://github.com/zio-wi-pb-mc/pb-science-office/issues/245) | Naprawa testu F01 [#253](https://github.com/zio-wi-pb-mc/pb-science-office/issues/253); odbiór obu formularzy |
| C | Odbiór Demo [#246](https://github.com/zio-wi-pb-mc/pb-science-office/issues/246), backup [#230](https://github.com/zio-wi-pb-mc/pb-science-office/issues/230), reverse proxy [#266](https://github.com/zio-wi-pb-mc/pb-science-office/issues/266) | Wdrożenie testowe [#217](https://github.com/zio-wi-pb-mc/pb-science-office/issues/217) po udostępnieniu VM; role DB [PR #247](https://github.com/zio-wi-pb-mc/pb-science-office/pull/247) |
| D | Importer [PR #259](https://github.com/zio-wi-pb-mc/pb-science-office/pull/259) i niezależna kontrola migracji [#265](https://github.com/zio-wi-pb-mc/pb-science-office/issues/265) | Mapowanie wydziałów i finansów z A/F |
| E | Uzgodnienie [#173](https://github.com/zio-wi-pb-mc/pb-science-office/issues/173)/[#120](https://github.com/zio-wi-pb-mc/pb-science-office/issues/120), testy odmów [#181](https://github.com/zio-wi-pb-mc/pb-science-office/issues/181), SAML2 [#249](https://github.com/zio-wi-pb-mc/pb-science-office/issues/249) | Wspólne uprawnienia z F i metadane do administratora |
| F | Seed [#254](https://github.com/zio-wi-pb-mc/pb-science-office/issues/254), wyszukiwanie [#255](https://github.com/zio-wi-pb-mc/pb-science-office/issues/255), wydziały [#256](https://github.com/zio-wi-pb-mc/pb-science-office/issues/256), przypisania [#267](https://github.com/zio-wi-pb-mc/pb-science-office/issues/267) | Odbiór CRUD [#221](https://github.com/zio-wi-pb-mc/pb-science-office/issues/221), wsparcie integracji finansów i importera |

**Nie czekamy na inne zespoły:** testy i zależne PR-y przygotowujemy na uzgodnionych gałęziach. Po integracji powtarzamy CI na `dev`. Studenci samodzielnie scalają zaakceptowane PR-y.

## Pokaz i serwer testowy

- [#246](https://github.com/zio-wi-pb-mc/pb-science-office/issues/246): login, dwa konta, odmowy HTML/JSON, CRUD, F01; wynik na aktualnym `dev`.
- [#266](https://github.com/zio-wi-pb-mc/pb-science-office/issues/266): lokalna próba adresu `/test/` przed udostępnieniem VM.
- [#249](https://github.com/zio-wi-pb-mc/pb-science-office/issues/249): SAML2 równolegle; pierwszy pokaz może korzystać z kont testowych.
- [#265](https://github.com/zio-wi-pb-mc/pb-science-office/issues/265): zanonimizowany dump wyłącznie w izolowanym środowisku po sprawdzeniu warunków dostępu; pokaz na danych syntetycznych.

[**Sprawdź swoje zadanie i wykonawców**](16-propozycje-zadan-po-audycie.md)

[Start](index.md) · [Aktualne zadania](16-propozycje-zadan-po-audycie.md) · [Dashboard i leaderboard](19-dashboard-projektu.md) · [Roadmapa](21-roadmap-3-tygodnie.md) · [Środowiska](18-srodowiska-mvp.md) · [Plan do 31 stycznia](23-plan-do-31-stycznia.md)
