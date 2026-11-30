# Roadmapa zespołów A–F — początek grudnia

**Stan 30.11.2026:** trwały model projektów, CRUD i kontrola dostępu są już na `dev` (`aa93c8f8`, [CI PASS](https://github.com/zio-wi-pb-mc/pb-science-office/actions/runs/45660791018)). Najpierw niezależny odbiór [#246](https://github.com/zio-wi-pb-mc/pb-science-office/issues/246) i pokaz Działowi Nauki. Serwer testowy jest w uzgodnieniu; lokalnych testów nie odkładamy.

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

## Bramki terminowe

| Termin | Kryterium |
|---|---|
| **Najbliższy termin po odbiorze #246** | Ograniczony pokaz F01, listy/szczegółów/budżetu i ewentualnie CRUD — **tylko jeśli #246 potwierdzi PASS** |
| **Początek grudnia** | Odbiór zintegrowanych projektów i CRUD, naprawa uwag z odbioru F01 |
| **18.12** | Podstawowe operacje finansowe na trwałych danych i sprawdzony bilans |
| **08.01** | CSV/raporty i importer z kontrolą jakości |
| **15.01** | Planowany feature freeze uzgodnionego zakresu |
| **Druga połowa stycznia** | Testy użytkownika, bezpieczeństwo, hosting, backup i dokumentacja operatorska |
| **31.01** | Odbiór i przekazanie działającej aplikacji |

**Ryzyko biznesowe:** nie potwierdzono pełnego pokrycia legacy. Przy pierwszym pokazie Dział Nauki powinien wskazać zakres MUST (w tym F02, role, operacje i raporty), a nie zakładać wykonanie wszystkich opisanych formularzy.

[Start](index.md) · [Bieżące zadania](16-propozycje-zadan-po-audycie.md) · [Dashboard](19-dashboard-projektu.md) · [Plan do końca stycznia](23-plan-do-31-stycznia.md)
