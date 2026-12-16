# ZIO — co robić teraz

**Cel: działający, odebrany system dla Działu Nauki do 31 stycznia 2027.**

**Stan 16.12.2026 po wspólnych testach:** dev `78bd23d`, [CI PASS](https://github.com/zio-wi-pb-mc/pb-science-office/actions/runs/49726454704). Instancja prowadzącego [/test/mc/](https://nauka.pb.edu.pl/test/mc/) działa na danych syntetycznych. Zawiera lokalne poprawki, których nie ma jeszcze w dev. Odrębny [/test/](https://nauka.pb.edu.pl/test/) wymaga potwierdzenia przez C (ostatni raport [PR #293](https://github.com/zio-wi-pb-mc/pb-science-office/pull/293): HTTP 503).

Routing Nginx dla `/test/` na port 18081 został przygotowany 16.12 (test konfiguracji i reload OK). C może uruchomić backend bez oczekiwania na zmianę proxy. Publiczny dostęp potwierdzić po uruchomieniu aplikacji; lokalny backend `/test/mc/` jest ready.

## Najbliższe dni — praca samodzielna

**Jeden produkt, jeden interfejs.** [#302 — wspólny layout i nawigacja](https://github.com/zio-wi-pb-mc/pb-science-office/issues/302) koordynuje F z B, A dostosowuje finanse, E sprawdza role, C wdrożenie. C odpowiada za studenckie `/test/`, prowadzący za niezależny odbiór `/test/mc/`. W swoich Issues podajcie wykonawcę, następny krok i blokadę, jeśli jest. Nie czekajcie na kolejne zajęcia.

**C — dwa pilne zadania:** [uruchomienie /test/ krok po kroku](18-srodowiska-mvp.md#zespol-c-uruchomienie-test-krok-po-kroku) ([#266](https://github.com/zio-wi-pb-mc/pb-science-office/issues/266)) i [przygotowanie docelowej bazy PostgreSQL](https://github.com/zio-wi-pb-mc/pb-science-office/issues/306). Proste błędy: Issue → samodzielna naprawa → review/CI → merge → retest; można poprawiać także cudzy moduł.

**Pilne nowe błędy finansowe:** [#309](https://github.com/zio-wi-pb-mc/pb-science-office/issues/309) (mylące potwierdzenie planu) i [#308](https://github.com/zio-wi-pb-mc/pb-science-office/issues/308) (wydatek z rezerwy). Docelowy odczyt ról: [#311](https://github.com/zio-wi-pb-mc/pb-science-office/issues/311); testy E: [#310](https://github.com/zio-wi-pb-mc/pb-science-office/issues/310).

## Po wspólnych testach 16 grudnia

- Bieżące testy na [studenckim /test/](https://nauka.pb.edu.pl/test/) po uruchomieniu przez C. Do tego czasu lokalne Demo lub uzgodniony retest na [instancji prowadzącego](https://nauka.pb.edu.pl/test/mc/). Dane syntetyczne, konta przekazane prywatnie.
- Lista i szczegóły projektów działają; administrator i Dział Nauki mają dostęp do tworzenia i edycji przypisanych projektów. Dziekan i rektor mają tymczasowy odczyt. Trzeba jeszcze potwierdzić zapis i izolację zakresów.
- Najpilniejsze: menu na małym ekranie, F02 ([PR #263](https://github.com/zio-wi-pb-mc/pb-science-office/pull/263)), docelowe role ([#311](https://github.com/zio-wi-pb-mc/pb-science-office/issues/311)), niezależny odbiór serwera ([#246](https://github.com/zio-wi-pb-mc/pb-science-office/issues/246)).
- Nowe zgłoszenia: [#299 — menu i paginacja](https://github.com/zio-wi-pb-mc/pb-science-office/issues/299) · [#300 — panel przypisań](https://github.com/zio-wi-pb-mc/pb-science-office/issues/300) · [#301 — proces F01](https://github.com/zio-wi-pb-mc/pb-science-office/issues/301).
- F01 jest osobnym formularzem; powiązanie z projektem wymaga uzgodnienia. Nie jest to dowód utraty danych.
- Każdy student kończy scenariusze i zgłasza rzeczywiste błędy: URL, rola, kroki, oczekiwany/rzeczywisty wynik, czas i wersja. Nie publikujemy haseł ani danych rzeczywistych.

**[Zadania dla A–F i wyniki testów →](16-propozycje-zadan-po-audycie.md)**

[Dashboard i leaderboard](19-dashboard-projektu.md) · [Plan odbioru](23-plan-do-31-stycznia.md) · [Środowiska](18-srodowiska-mvp.md) · [Zgłoszenia](https://github.com/zio-wi-pb-mc/pb-science-office/issues)

Po merytorycznym review i zielonym CI studenci samodzielnie scalają własne PR-y do dev. Nie traktujemy lokalnego PASS ani samego GET 200 jako pełnego odbioru produktu.
