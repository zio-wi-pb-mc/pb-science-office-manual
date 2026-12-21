# ZIO — co robić teraz

**Cel:** działający, odebrany system dla Działu Nauki do **31 stycznia 2027 r.**

**Stan 21.12.2026:** dev `8a96c17`, [CI PASS](https://github.com/zio-wi-pb-mc/pb-science-office/actions/runs/50801460852). [Studenckie /test/](https://nauka.pb.edu.pl/test/) uruchomiono 18.12 na syntetycznej bazie (zgłoszony SHA `d008a8e`, smoke PASS, [#266](https://github.com/zio-wi-pb-mc/pb-science-office/issues/266)); [PR #286](https://github.com/zio-wi-pb-mc/pb-science-office/pull/286) scalony 20.12. [Instancja prowadzącego /test/mc/](https://nauka.pb.edu.pl/test/mc/) pozostaje odrębna. Niezależny odbiór [#246](https://github.com/zio-wi-pb-mc/pb-science-office/issues/246) na /test/ i aktualnym SHA nadal otwarty.

!!! warning "Uwaga: strona główna /test/"
    Prowadzący potwierdził 21.12, że wejście na `/test/` nadal wyświetla techniczny JSON zamiast aplikacji. Naprawa: [#314](https://github.com/zio-wi-pb-mc/pb-science-office/issues/314). Do czasu poprawki można wejść bezpośrednio na [stronę logowania](https://nauka.pb.edu.pl/test/accounts/login/).

## Najbliższe zadania

### P0 — przed pokazem i niezależnym odbiorem

- [ ] **C / F:** [#314 — wejście do aplikacji](https://github.com/zio-wi-pb-mc/pb-science-office/issues/314): dashboard lub logowanie zamiast JSON; monitorowanie pod /health/.
- [ ] **C:** [#246 — niezależny odbiór serwera](https://github.com/zio-wi-pb-mc/pb-science-office/issues/246): aktualny SHA, smoke, izolacja ról i GO/NO-GO.
- [ ] **F / B:** [#302 — wspólny layout i nawigacja](https://github.com/zio-wi-pb-mc/pb-science-office/issues/302), w tym [#299 — menu na małym ekranie](https://github.com/zio-wi-pb-mc/pb-science-office/issues/299).
- [ ] **A / F:** [#309 — mylące potwierdzenie planu](https://github.com/zio-wi-pb-mc/pb-science-office/issues/309) i [#308 — wydatek z rezerwy](https://github.com/zio-wi-pb-mc/pb-science-office/issues/308).
- [ ] **E / F:** [#311 — docelowe role](https://github.com/zio-wi-pb-mc/pb-science-office/issues/311), [#313 — uprawnienia grup](https://github.com/zio-wi-pb-mc/pb-science-office/issues/313), [#310 — niezależne testy](https://github.com/zio-wi-pb-mc/pb-science-office/issues/310).
- [ ] **B:** [PR #263 — F02](https://github.com/zio-wi-pb-mc/pb-science-office/pull/263), następnie [#298 — testy formularza](https://github.com/zio-wi-pb-mc/pb-science-office/issues/298).
- [ ] **C / D:** [#306 — przygotowanie docelowej bazy PostgreSQL](https://github.com/zio-wi-pb-mc/pb-science-office/issues/306); uzgodnić miejsce, migracje, role i backup.

### Kolejne zadania

- [ ] **F:** [PR #315 — filtrowanie projektów](https://github.com/zio-wi-pb-mc/pb-science-office/pull/315): poprawka czyszczenia filtrów po review, następnie retest w przeglądarce.
- [ ] **B / E / F:** [#316 — F01 i powiązanie z projektem](https://github.com/zio-wi-pb-mc/pb-science-office/issues/316) oraz [#317 — wspólny interfejs formularzy](https://github.com/zio-wi-pb-mc/pb-science-office/issues/317).
- [ ] **E / F:** [#300 — panel przypisań](https://github.com/zio-wi-pb-mc/pb-science-office/issues/300).
- [ ] **C:** formalne domknięcie [#230 — backup/restore](https://github.com/zio-wi-pb-mc/pb-science-office/issues/230).

### Zakończone

- [x] **C:** wdrożenie studenckiego /test/ ([#266](https://github.com/zio-wi-pb-mc/pb-science-office/issues/266), [PR #286](https://github.com/zio-wi-pb-mc/pb-science-office/pull/286)).
- [x] **C:** niezależny raport backup/restore ([#279](https://github.com/zio-wi-pb-mc/pb-science-office/issues/279), [PR #280](https://github.com/zio-wi-pb-mc/pb-science-office/pull/280)).

## Gdzie testować?

| Środowisko | Przeznaczenie |
|---|---|
| [Studenckie /test/](https://nauka.pb.edu.pl/test/) | Bieżące testy i wdrożenia przez C |
| [Prowadzący /test/mc/](https://nauka.pb.edu.pl/test/mc/) | Niezależny odbiór przez prowadzącego |
| [Local Demo](18-srodowiska-mvp.md#docker-demo) | Testy przed wdrożeniem |

Dane syntetyczne, konta przekazane prywatnie. Na /test/mc/ odczyt dziekana/rektora jest tymczasowy; nie zastępuje implementacji #311.

## Jak kończymy zadanie?

1. Przypisz się do istniejącego Issue, uzgodnij zakres i zgłoś blokady.
2. Przygotuj mały PR: test regresji, zielone CI, niezależne review.
3. Scal własny PR do dev; C wdraża po uzgodnieniu i zapisuje SHA.
4. Powtórz test na /test/ i zgłoś wynik w Issue.

**Jeden produkt, jeden interfejs.** Nie czekaj na następne zajęcia. Proste błędy możesz poprawiać także w innym module. Nie zmieniaj wspólnej bazy ani /test/mc/ bez uzgodnienia.

**[Zadania dla A–F i wyniki testów →](16-propozycje-zadan-po-audycie.md)**

[Dashboard i leaderboard](19-dashboard-projektu.md) · [Plan odbioru](23-plan-do-31-stycznia.md) · [Środowiska](18-srodowiska-mvp.md) · [Zgłoszenia](https://github.com/zio-wi-pb-mc/pb-science-office/issues)
