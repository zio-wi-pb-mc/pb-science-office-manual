# Plan dostawy ZIO — do 31 stycznia 2027

**Cel: wdrożony, przetestowany i odebrany system.**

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

## Etapy prac i kryteria odbioru

| Orientacyjny okres | Etap | Sprawdzamy |
|---|---|---|
| **W najbliższych dniach** | Uzgodnienie współpracy i kontraktu | Liderzy ustalają identyfikację projektu, granice prac E/F/C, B/F, D/F i A/F oraz kto odpowiada za integrację. Zapisują obecny wynik Demo PASS/FAIL i uzgadniają kolejne prace |
| **W kolejnym tygodniu** | Pierwsze przyrosty implementacji | Małe PR-y/testy dla przypisań, modelu projektów, formularzy i finansów; próba dwóch kont oraz ustalenie braków |
| **Na przełomie listopada i grudnia** | Pierwszy pokaz i przegląd współpracy | Pokaz bezpiecznych, działających funkcji; uwagi Działu Nauki i uzgodnienie zakresu potrzebnego do odbioru; ocena współpracy między zespołami |
| **Na początku grudnia** | Projekty w PostgreSQL | Model/migracje, właściwy typ/rok/projekt, F3 i F4 bez odczytu z `SyntheticProject` |
| **W pierwszej połowie grudnia** | Operacje na projektach i F01 | Operator tworzy/edytuje projekt; F01 przechodzi tworzenie, zapis i ponowny odczyt, kontrola właściciela |
| **Przed przerwą świąteczną** | Główna ewidencja finansowa | Trwałe plany, rezerwacje, wydatki, saldo i korekty; testy finansów |
| **Na początku stycznia** | Eksport i migracja próbna | Raport CSV/druk z bazy; importer z walidacją, idempotencją i raportem niezgodności |
| **Po domknięciu funkcjonalności** | Feature freeze | Wszystkie wymagane funkcje gotowe do testów, zgłoszone luki mają jasny status |
| **Około połowy stycznia** | Wdrożona aplikacja | System działa w uzgodnionym środowisku, dostępne konta, migracje i backup |
| **W drugiej połowie stycznia** | Testy użytkowników i odbiór | Pracownicy Działu Nauki przechodzą scenariusze i zgłaszają poprawki |
| **Przed odbiorem końcowym** | Retesty i stabilizacja | Bezpieczeństwo, backup/restore, odtwarzalny instalator, instrukcja operatora |
| **31.01** | **Gotowy system** | Aplikacja wdrożona, przetestowana i odebrana |

## Krytyczna ścieżka

1. **E/F:** dostęp per projekt ([#173](https://github.com/zio-wi-pb-mc/pb-science-office/issues/173)). Bez tego nie ma bezpiecznego demonstratora.
2. **F/C:** usunięcie blokady `DEBUG=False` ([#219](https://github.com/zio-wi-pb-mc/pb-science-office/issues/219)) i test użytkownika, nie tylko health.
3. **F/D:** kanoniczny model projektu ([#220](https://github.com/zio-wi-pb-mc/pb-science-office/issues/220)) jest wymagany przez CRUD ([#221](https://github.com/zio-wi-pb-mc/pb-science-office/issues/221)), finanse ([#214](https://github.com/zio-wi-pb-mc/pb-science-office/issues/214)) i importer ([#216](https://github.com/zio-wi-pb-mc/pb-science-office/issues/216)).
4. **B:** F01 [PR #222](https://github.com/zio-wi-pb-mc/pb-science-office/pull/222)/[PR #223](https://github.com/zio-wi-pb-mc/pb-science-office/pull/223)/[PR #224](https://github.com/zio-wi-pb-mc/pb-science-office/pull/224) jest scalona; pozostał odbiór integracyjny, nie kolejny model.
5. **A/F/D:** zapis finansowy → raporty i importer docelowy. Rozwijamy zapis danych i pełny przebieg operacji w rzeczywistej bazie.
6. **C + uczelnia:** hosting, dostęp, bezpieczeństwo środowiska, backup i sposób przekazania — uzgodnić teraz, nie w styczniu.

**Etapy pośrednie planujemy elastycznie, na podstawie postępów i zależności między zespołami.**

**Ryzyko terminowe:** dla ograniczonego, uzgodnionego zakresu plan może być wykonalny przy sprawnej integracji. Pełnego zastąpienia wszystkich funkcji legacy nie potwierdza aktualny stan repozytorium. Zakres musi zostać zatwierdzony przez Dział Nauki, bez dodawania nieustalonych nowych formularzy.

## Propozycje kierunków A–F

| Zespół | Praktyczny wkład do wyboru |
|---|---|
| **A** | Reguły i zapisy finansowe, test salda, eksport |
| **B** | Integracja F01 i następne uzgodnione formularze/operacje |
| **C** | Demo/E2E, wdrożenie, backup, instrukcje operatora |
| **D** | Import do ORM, zgodność danych, porównanie z legacy |
| **E** | Przypisania, role i brak dostępu do cudzych danych |
| **F** | Projekty w bazie, CRUD, integracja budżetu i Demo |

Każdy zespół wybiera sensowne zadania, a wspólnym kryterium jest **działający, sprawdzalny rezultat** i końcowy odbiór aplikacji.

[Roadmap zespołów](21-roadmap-3-tygodnie.md) · [Audyt legacy](22-audyt-legacy-parity.md) · [Dashboard](19-dashboard-projektu.md)
