# ZIO — co robić teraz

**Cel:** działający, odebrany system dla Działu Nauki do **31 stycznia 2027 r.**

**Stan 21.12.2026:** dev `8a96c17`, [CI PASS](https://github.com/zio-wi-pb-mc/pb-science-office/actions/runs/50801460852). [Studenckie /test/](https://nauka.pb.edu.pl/test/) uruchomiono 18.12 na syntetycznej bazie (zgłoszony SHA `d008a8e`, smoke PASS, [#266](https://github.com/zio-wi-pb-mc/pb-science-office/issues/266)); [PR #286](https://github.com/zio-wi-pb-mc/pb-science-office/pull/286) scalony 20.12. [Instancja prowadzącego /test/mc/](https://nauka.pb.edu.pl/test/mc/) pozostaje odrębna. Niezależny odbiór [#246](https://github.com/zio-wi-pb-mc/pb-science-office/issues/246) na /test/ i aktualnym SHA nadal otwarty.

!!! warning "Uwaga: strona główna /test/"
    Prowadzący potwierdził 21.12, że wejście na `/test/` nadal wyświetla techniczny JSON zamiast aplikacji. Naprawa: [#314](https://github.com/zio-wi-pb-mc/pb-science-office/issues/314). Do czasu poprawki można wejść bezpośrednio na [stronę logowania](https://nauka.pb.edu.pl/test/accounts/login/).

## Zadania do przejęcia — bez wykonawcy (21.12)

**Masz wolne moce? Wybierz jedno zgłoszenie z poniższej listy, przypisz się jako Assignee i zacznij pracę.** Można działać poza swoim zespołem; przy zmianach finansów, uprawnień i infrastruktury najpierw uzgodnij rozwiązanie z opiekunem modułu.

- [ ] **P0 · [#309 — drugi zapis planu pokazuje mylący sukces](https://github.com/zio-wi-pb-mc/pb-science-office/issues/309)** — A/F: odtworzyć w dwóch kartach; odróżnić konflikt od ponowienia identycznej operacji; test PostgreSQL.
- [ ] **Pilne · [#314 — strona główna /test/ wyświetla JSON](https://github.com/zio-wi-pb-mc/pb-science-office/issues/314)** — F/C: przekierowanie do logowania/dashboardu, zachować health i prefiks; mały samodzielny PR.
- [ ] **[#308 — wydatek z rezerwy do kategorii spoza planu](https://github.com/zio-wi-pb-mc/pb-science-office/issues/308)** — A/F: sprawdzić regułę, formularz, kwoty i saldo; test regresji.
- [ ] **[#313 — odtwarzalne uprawnienia grup](https://github.com/zio-wi-pb-mc/pb-science-office/issues/313)** — E/F: uzgodnić macierz z #311, test nowego konta i odebrania członkostwa.
- [ ] **[#310 — niezależne testy ról i przypisań](https://github.com/zio-wi-pb-mc/pb-science-office/issues/310)** — E lub inny zespół: testy HTML/JSON/CSV, odmowy i cofnięcia dostępu; zapisać rolę, SHA i wyniki.
- [ ] **[#300 — panel przypisań administratora](https://github.com/zio-wi-pb-mc/pb-science-office/issues/300)** — E/F: sprawdzić istniejący panel i prawa, dodawanie/cofanie przypisań bez nadawania superusera.

!!! note "Nie dubluj pracy"
    #304, #305, #307 i #312 są formalnie bez wykonawcy, ale obejmuje je otwarty [PR #315](https://github.com/zio-wi-pb-mc/pb-science-office/pull/315). Pomóż w review lub testach autora zamiast otwierać konkurencyjny PR.

**Jak przejąć zadanie:** sprawdź najnowsze komentarze i istniejące PR-y → przypisz się → napisz krótko plan i ewentualną blokadę → PR z testem → niezależne review, CI i retest. Za zakończone zadania i merytoryczne review przysługują punkty zgodnie z [zasadami leaderboardu](19-dashboard-projektu.md#zasady).

[Aktualna lista zgłoszeń bez wykonawcy](https://github.com/zio-wi-pb-mc/pb-science-office/issues?q=is%3Aissue+is%3Aopen+no%3Aassignee) — pomiń wpisy organizacyjne, profile i raporty postępów.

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
