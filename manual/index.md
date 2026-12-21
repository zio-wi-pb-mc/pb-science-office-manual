# ZIO — co robić teraz

**Cel: działający, odebrany system dla Działu Nauki do 31 stycznia 2027.**

**Stan 21.12.2026:** dev `8a96c17`, [CI PASS](https://github.com/zio-wi-pb-mc/pb-science-office/actions/runs/50801460852). [Studenckie /test/](https://nauka.pb.edu.pl/test/) uruchomiono 18.12 na syntetycznej bazie (zgłoszony SHA `d008a8e`, smoke PASS, [#266](https://github.com/zio-wi-pb-mc/pb-science-office/issues/266)); [PR #286](https://github.com/zio-wi-pb-mc/pb-science-office/pull/286) scalony 20.12. [Instancja prowadzącego /test/mc/](https://nauka.pb.edu.pl/test/mc/) pozostaje odrębna. Niezależny odbiór [#246](https://github.com/zio-wi-pb-mc/pb-science-office/issues/246) na /test/ i aktualnym SHA nadal otwarty.

/test/ jest uruchomione według raportu C. Nie wdrażamy bez uzgodnienia: najpierw zielone CI, backup, jawny SHA, smoke i niezależny retest.

## Najbliższe dni — praca samodzielna

**Jeden produkt, jeden interfejs.** [#302 — wspólny layout i nawigacja](https://github.com/zio-wi-pb-mc/pb-science-office/issues/302) koordynuje F z B, A dostosowuje finanse, E sprawdza role, C wdrożenie. C odpowiada za studenckie `/test/`, prowadzący za niezależny odbiór `/test/mc/`. W swoich Issues podajcie wykonawcę, następny krok i blokadę, jeśli jest. Nie czekajcie na kolejne zajęcia.

**C — dwa pilne zadania:** [niezależny odbiór /test/](https://github.com/zio-wi-pb-mc/pb-science-office/issues/246) i [przygotowanie docelowej bazy PostgreSQL](https://github.com/zio-wi-pb-mc/pb-science-office/issues/306). Wdrożenie #266 i odbiór backup/restore #279 są zakończone; #230 wymaga formalnego domknięcia.

**Pilne nowe błędy finansowe:** [#309](https://github.com/zio-wi-pb-mc/pb-science-office/issues/309) (mylące potwierdzenie planu) i [#308](https://github.com/zio-wi-pb-mc/pb-science-office/issues/308) (wydatek z rezerwy). Docelowy odczyt ról: [#311](https://github.com/zio-wi-pb-mc/pb-science-office/issues/311); testy E: [#310](https://github.com/zio-wi-pb-mc/pb-science-office/issues/310).

## Aktualne zadania po 16 grudnia

- **F:** [PR #315](https://github.com/zio-wi-pb-mc/pb-science-office/pull/315) — filtrowanie, kolumna wydziału i powrót z zachowaniem kontekstu (#304/#305/#307/#312); CI PASS, poprawka czyszczenia filtrów po review, następnie retest w przeglądarce. Nie zamyka #302.
- **B/E/F:** [#316](https://github.com/zio-wi-pb-mc/pb-science-office/issues/316) — uzgodnić powiązanie F01 z projektem; [#317](https://github.com/zio-wi-pb-mc/pb-science-office/issues/317) — uzgodnić wspólny interfejs formularzy; #298 — scenariusze F02 po merge #263.
- **E/F:** [#313](https://github.com/zio-wi-pb-mc/pb-science-office/issues/313) — odtwarzalne uprawnienia grup; [#314](https://github.com/zio-wi-pb-mc/pb-science-office/issues/314) — start aplikacji kieruje do dashboardu/logowania.

## Po wspólnych testach 16 grudnia

- Bieżące testy na [studenckim /test/](https://nauka.pb.edu.pl/test/); wersję i wynik podajemy w Issue. /test/mc/ pozostaje do odbioru prowadzącego. Dane syntetyczne, konta przekazane prywatnie.
- Lista i szczegóły projektów działają; administrator i Dział Nauki mają dostęp do tworzenia i edycji przypisanych projektów. Dziekan i rektor mają tymczasowy odczyt. Trzeba jeszcze potwierdzić zapis i izolację zakresów.
- Najpilniejsze: menu na małym ekranie, F02 ([PR #263](https://github.com/zio-wi-pb-mc/pb-science-office/pull/263)), docelowe role ([#311](https://github.com/zio-wi-pb-mc/pb-science-office/issues/311)), niezależny odbiór serwera ([#246](https://github.com/zio-wi-pb-mc/pb-science-office/issues/246)).
- Nowe zgłoszenia: [#299 — menu i paginacja](https://github.com/zio-wi-pb-mc/pb-science-office/issues/299) · [#300 — panel przypisań](https://github.com/zio-wi-pb-mc/pb-science-office/issues/300) · [#301 — proces F01](https://github.com/zio-wi-pb-mc/pb-science-office/issues/301).
- F01 jest osobnym formularzem; powiązanie z projektem wymaga uzgodnienia. Nie jest to dowód utraty danych.
- Każdy student kończy scenariusze i zgłasza rzeczywiste błędy: URL, rola, kroki, oczekiwany/rzeczywisty wynik, czas i wersja. Nie publikujemy haseł ani danych rzeczywistych.

**[Zadania dla A–F i wyniki testów →](16-propozycje-zadan-po-audycie.md)**

[Dashboard i leaderboard](19-dashboard-projektu.md) · [Plan odbioru](23-plan-do-31-stycznia.md) · [Środowiska](18-srodowiska-mvp.md) · [Zgłoszenia](https://github.com/zio-wi-pb-mc/pb-science-office/issues)

Po merytorycznym review i zielonym CI studenci samodzielnie scalają własne PR-y do dev. Nie traktujemy lokalnego PASS ani samego GET 200 jako pełnego odbioru produktu.
