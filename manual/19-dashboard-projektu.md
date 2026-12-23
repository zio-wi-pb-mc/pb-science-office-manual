# Dashboard projektu i leaderboard

**Stan 23.12.2026:** dev `5efc5a9`, [CI PASS](https://github.com/zio-wi-pb-mc/pb-science-office/actions/runs/51199014727). [Studenckie /test/](https://nauka.pb.edu.pl/test/) uruchomiono 18.12 na syntetycznej bazie (zgłoszony SHA `d008a8e`, smoke PASS, [#266](https://github.com/zio-wi-pb-mc/pb-science-office/issues/266)); [PR #286](https://github.com/zio-wi-pb-mc/pb-science-office/pull/286) scalony 20.12. [Instancja prowadzącego /test/mc/](https://nauka.pb.edu.pl/test/mc/) pozostaje odrębna. Niezależny odbiór [#246](https://github.com/zio-wi-pb-mc/pb-science-office/issues/246) na /test/ i aktualnym SHA nadal otwarty.

**Priorytet P0:** [#302 — jeden spójny interfejs](https://github.com/zio-wi-pb-mc/pb-science-office/issues/302). F/B wspólny layout, A finanse, E role, C wdrożenie.

**C — P0:** [#246](https://github.com/zio-wi-pb-mc/pb-science-office/issues/246) niezależny odbiór /test/, [#306](https://github.com/zio-wi-pb-mc/pb-science-office/issues/306) docelowa baza. #266/#286 i #279/#280 zakończone.

## Priorytet na najbliższy cykl pracy

[Zaległe PR-y i zadania do domknięcia](16-propozycje-zadan-po-audycie.md#co-kazdy-robi-teraz) · [Zadania bez wykonawcy](16-propozycje-zadan-po-audycie.md#zadania-do-przejecia-bez-wykonawcy-2312)

Każdy student: aktywne Issue, konkretne review lub test. W pierwszej kolejności domykamy #259 → #283, #263, #287, #246 oraz #247/#290 → #306. Nie zmieniamy oceny ani punktacji bez weryfikacji wkładu.

## Aktualizacja 23 grudnia

- [x] **F:** [#315](https://github.com/zio-wi-pb-mc/pb-science-office/pull/315) scalony 22.12; czyszczenie filtrów i paginacja poprawione po review. #304/#305/#307/#312 formalnie nadal otwarte — po retestach zamknąć ręcznie, bez ponownej implementacji.
- [ ] **E/F:** [#319](https://github.com/zio-wi-pb-mc/pb-science-office/pull/319) / #303 — stabilny klucz po zmianie roku, CI PASS i peer APPROVE; autor domyka merge i retest.
- [ ] **E/F:** [#320](https://github.com/zio-wi-pb-mc/pb-science-office/pull/320) / #299 — mobilna nawigacja i paginacja, Draft/CI PASS; uzgodniono osobny merge przed #321.
- [ ] **F/B:** [#321](https://github.com/zio-wi-pb-mc/pb-science-office/pull/321) / #318 — wspólny szablon i nawigacja, Draft/CI PASS; po #320 rebase, sprawdzić jednokrotne ładowanie Bootstrap i widoki 390/768/1134/1440 px. Następnie podpiąć finanse/F01/F02 do wspólnego layoutu (#302).
- [ ] **F/E:** [#323](https://github.com/zio-wi-pb-mc/pb-science-office/pull/323) / #322 — podpowiedzi kierownika, Draft/CI PASS; uzgodnić zakres widocznych kont i upewnić się, że wybór nazwiska nie nadaje uprawnień.
- [ ] **B/E/F:** #301/#316 — uzgodniono roboczo maks. jeden F01 na projekt; operator tworzy projekt i przydziela dostęp właścicielowi przez ProjectAssignment. Spisać cały proces (w tym F01 przed projektem) i przekazać prowadzącemu do akceptacji przed implementacją.
- [ ] **C:** #247/#290 — sprawdzić aktualizację istniejącego wolumenu i restore z rolami; następnie #306. #293/#295 — dopiąć peer review oraz niezależny odbiór #246 na /test/. #230 formalnie otwarte.
- **B/E/F:** [#316](https://github.com/zio-wi-pb-mc/pb-science-office/issues/316) — uzgodnić powiązanie F01 z projektem; [#317](https://github.com/zio-wi-pb-mc/pb-science-office/issues/317) — uzgodnić wspólny interfejs formularzy; #298 — scenariusze F02 po merge #263.
- **E/F:** [#313](https://github.com/zio-wi-pb-mc/pb-science-office/issues/313) — odtwarzalne uprawnienia grup; [#314](https://github.com/zio-wi-pb-mc/pb-science-office/issues/314) — start aplikacji kieruje do dashboardu/logowania.

## Wyniki testów — 16.12

- **P0** [#309](https://github.com/zio-wi-pb-mc/pb-science-office/issues/309): drugi zapis planu z inną kwotą daje mylący sukces. A/F: odróżnić konflikt od identycznego ponowienia, test dwóch kart i PostgreSQL; sprawdzić również klucze operacji.
- **P1** [#308](https://github.com/zio-wi-pb-mc/pb-science-office/issues/308): kategoria spoza planu przy finansowaniu z rezerwy — A/F sprawdzają zgodność formularza, usługi i reguły finansowej, test kwoty, narzutów, salda oraz storna.
- **P1** [#303](https://github.com/zio-wi-pb-mc/pb-science-office/issues/303): kolizja klucza po zmianie roku projektu; F/D, nie zmieniać istniejących kluczy bez kontroli powiązań.
- **P2** [#307](https://github.com/zio-wi-pb-mc/pb-science-office/issues/307): kolumna wydziału; [#304](https://github.com/zio-wi-pb-mc/pb-science-office/issues/304) (duplikat [#305](https://github.com/zio-wi-pb-mc/pb-science-office/issues/305)): automatyczne filtrowanie. Małe naprawy w ramach wspólnego UI [#302](https://github.com/zio-wi-pb-mc/pb-science-office/issues/302).
- [#120](https://github.com/zio-wi-pb-mc/pb-science-office/issues/120) zamknięte jako dokumentacja. Wdrożenie ról to nowe zadanie [#311](https://github.com/zio-wi-pb-mc/pb-science-office/issues/311), koordynuje E z F/A; niezależne testy [#310](https://github.com/zio-wi-pb-mc/pb-science-office/issues/310). Nie uznawać lokalnego odczytu /test/mc/ za implementację w dev.

/test/ jest uruchomione według raportu C. Nie wdrażamy bez uzgodnienia: najpierw zielone CI, backup, jawny SHA, smoke i niezależny retest.

## Stan produktu po zajęciach

| Obszar | Stan |
|---|---|
| Projekty | Odczyt działa na /test/mc/, formularz dodawania dostępny dla operatorów; zapisy i edycja do niezależnego retestu. [PR #284](https://github.com/zio-wi-pb-mc/pb-science-office/pull/284), [PR #291](https://github.com/zio-wi-pb-mc/pb-science-office/pull/291) scalone. |
| Finanse | [#204](https://github.com/zio-wi-pb-mc/pb-science-office/issues/204) zamknięte po próbie lokalnej; [PR #287](https://github.com/zio-wi-pb-mc/pb-science-office/pull/287) otwarty z APPROVE. Raporty i CSV na dev ([PR #285](https://github.com/zio-wi-pb-mc/pb-science-office/pull/285)), testy zapisu na stagingu do powtórzenia. |
| F01 | Lista ograniczona do właściciela; brak powiązania z projektem, do uzgodnienia. |
| F02 | Model i walidacja na dev; [PR #263](https://github.com/zio-wi-pb-mc/pb-science-office/pull/263) otwarty, [#298](https://github.com/zio-wi-pb-mc/pb-science-office/issues/298) gotowe scenariusze; BLOCKED na stagingu. |
| Dostęp | Dwie role kierownika, operatorzy; lokalnie dodany odczyt dziekana/rektora. Macierz [#120](https://github.com/zio-wi-pb-mc/pb-science-office/issues/120) zamknięta; implementacja [#311](https://github.com/zio-wi-pb-mc/pb-science-office/issues/311) otwarta. |
| Import | [PR #259](https://github.com/zio-wi-pb-mc/pb-science-office/pull/259) poprawiony, peer APPROVE; [PR #283](https://github.com/zio-wi-pb-mc/pb-science-office/pull/283) do integracji. Baza historyczna zachowana oddzielnie; spójność przypisań i sekwencji do audytu. |
| Staging | /test/ zgłoszony jako działający (18.12, smoke PASS, `d008a8e`); #266 zamknięte, #286 scalony. #246 — niezależny odbiór serwera nadal otwarty. /test/mc/ niezależne. |
| UX | #315 na dev, #320/#321 w Draft (CI PASS); #302 nadal otwarte. |
| Backup/restore | #280 scalony 21.12, #279 zamknięte (PASS z uwagami, osobna baza); #230 nadal otwarte. #247/#290 otwarte. |

**12 otwartych PR-ów:** #247, #259, #263, #283, #287, #290, #293, #295, #319, #320, #321, #323. [Bieżąca lista PR](https://github.com/zio-wi-pb-mc/pb-science-office/pulls).

**Nowe zgłoszenia:** [#299 — menu i paginacja](https://github.com/zio-wi-pb-mc/pb-science-office/issues/299) · [#300 — panel przypisań](https://github.com/zio-wi-pb-mc/pb-science-office/issues/300) · [#301 — proces F01](https://github.com/zio-wi-pb-mc/pb-science-office/issues/301).

**Status odbioru:** GO do dalszych testów syntetycznych; brak formalnego GO do pokazu Działowi Nauki. [Wyniki R1–R6 i zadania](16-propozycje-zadan-po-audycie.md).

**Punkty:** ostatnie formalne rozliczenie 07.12 pozostaje bez zmian. Wkład od 08.12 (w tym testy 16.12) wymaga oddzielnej weryfikacji #86; nie naliczamy punktów automatycznie.

## Contribution Leaderboard — 07.12

**236 pkt** (ostatnie rozliczenie 07.12, bez zmian). #242/#244 zamknięte po odbiorze; #181 i #276 nadal otwarte. Nowe punkty wymagają osobnego rozliczenia zgodnie z #86; #281/#278 wymaga weryfikacji merytorycznego review. Zestawienie zgodne z [Issue #86](https://github.com/zio-wi-pb-mc/pb-science-office/issues/86). Nie jest automatyczną oceną z przedmiotu.

### Ranking indywidualny — aktualizacja 07.12.2026

Stan 02.12 jest punktem wyjścia. Kolumny przyrostu dotyczą rozliczenia 07.12.

| # | Student | GitHub | Zespół | Stan 02.12 | Nowe taski | Nowe review | Razem |
|---:|---|---|:---:|---:|---:|---:|---:|
| 1 | Weronika Sosnowska | @wersosn | C | 25 | +2 | — | **27** |
| 2 | Mykola Nishchymnyi | @kolyasiquez | C | 21 | — | — | **21** |
| 2 | Nazar Hrinchenko | @Grinnazar | C | 21 | — | — | **21** |
| 4 | Vladislav Matveev | @Leucist | C | 19 | — | — | **19** |
| 5 | Daniel Perkowski | @dperkowski | A | 16 | — | +1 | **17** |
| 5 | Łukasz Bondar | @lukaszbondar1 | F | 15 | — | +2 | **17** |
| 7 | Maciej Sawicki | @Maciek-Sawicki | C | 15 | — | +1 | **16** |
| 7 | Paweł Kozikowski | @Pawelkoz201 | F | 15 | — | +1 | **16** |
| 9 | Patryk Bura | @Patryk-Bura | F | 8 | +5 | — | **13** |
| 10 | Klaudia Natalia Klim | @Hackeristi | B | 10 | — | — | **10** |
| 11 | Jakub Mirończuk | @mielonxd | A | 9 | — | — | **9** |
| 11 | Patrycja Choćko | @patrycjachocko | B | 9 | — | — | **9** |
| 13 | Aleksandra Masiejczyk | @Olinda-M | A | 8 | — | — | **8** |
| 13 | Karina Chilkiewicz | @karichil | B | 8 | — | — | **8** |
| 15 | Gabriel Chomiczewski | @Camed | B | 7 | — | — | **7** |
| 15 | Jakub Pawlak | @NacomiTagiera | F | 4 | +2 | +1 | **7** |
| 17 | Bartłomiej Karanowski | @Zapsiu | B | 6 | — | — | **6** |
| 18 | Cezary Babik | @CzaroAmaro | E | 2 | — | — | **2** |
| 18 | Miłosz Dubowski | @Orangunio | D | 2 | — | — | **2** |
| 20 | Tomasz Sidoruk | @TS40 | D | 1 | — | — | **1** |
| 21 | Emilia Drewnowska | @Emili-d | E | 0 | — | — | **0** |
| 21 | Michał Borawski | @michalborawski | E | 0 | — | — | **0** |

### Ranking zespołów — po rozliczeniu

| # | Zespół | Suma | Aktywni | Punkty / osobę |
|---:|:---:|---:|---:|---:|
| 1 | C | **104** | 5 | 20.80 |
| 2 | F | **53** | 4 | 13.25 |
| 3 | B | **40** | 5 | 8.00 |
| 4 | A | **34** | 3 | 11.33 |
| 5 | D | **3** | 2 | 1.50 |
| 6 | E | **2** | 3 | 0.67 |

### Rozliczenie 07.12.2026 — +15 pkt

| Student | Przyrost | Podstawa |
|---|---:|---|
| @Patryk-Bura | +5 | #256 / #273, M zatwierdzone przed merge przez leada F; zamknięte Issue i niezależne review. Słownik odebrany; mapowanie źródłowe w #216/#265. |
| @NacomiTagiera | +2 | #267 / #271, S domyślnie, zamknięte Issue, niezależne APPROVE i testy współbieżności |
| @wersosn | +2 | #238 / #239, S, zamknięte Issue; ręczny odbiór F01 z ujawnionym niestabilnym testem #253, poprawki po peer review |
| @Maciek-Sawicki | +1 | Review #239 (konkretne uwagi inline do brakującego sprawdzenia migracji i #253) |
| @Pawelkoz201 | +1 | Review i re-review #271, odtworzenie i naprawa wyścigu na PostgreSQL |
| @NacomiTagiera | +1 | Review #250, niezależne testy korekt i współbieżności |
| @lukaszbondar1 | +2 | Review #273 i #251, po 1 pkt |
| @dperkowski | +1 | Review #274, niezależny test CSV i kontrola zakresu Issue |

**Łącznie 236 pkt (+9 za taski, +6 za review).** Limit 3 pkt review na osobę na tydzień 30.11–06.12 uwzględnia wcześniej rozliczone recenzje. Kolejne wartościowe recenzje #251/#252 przez @NacomiTagiera, #252 przez @lukaszbondar1 i #274 przez @Pawelkoz201 odnotowane, ale ponad limitem. Nie odejmujemy punktów. #214 i #215 są otwarte: nie rozliczamy jeszcze całych zadań, mimo scalonych przyrostów. Rozmiar L #214 nadal wymaga decyzji prowadzącego; nie zatwierdzamy go automatycznie po merge.

### Uzupełnienie rozliczenia 02.12.2026 — +2 pkt

| Student | Przyrost | Podstawa |
|---|---:|---|
| @NacomiTagiera | +1 | Merytoryczne review i re-review #248, potwierdzenie poprawek i 68 testów PostgreSQL |
| @lukaszbondar1 | +1 | Niezależne merytoryczne review #248, weryfikacja integracji i regresji |

**Łącznie 221 pkt.** #248 scalony przez autora, CI dev PASS; zadanie #214 pozostaje otwarte (dalszy stos #250–252), więc nie naliczamy jeszcze punktów za całe zadanie. Jedna recenzja na PR dla każdego recenzenta, bez podwójnego punktowania re-review.

### Rozliczenie 02.12.2026 — +9 pkt

| Student | Przyrost | Podstawa |
|---|---:|---|
| @Camed | +2 | #241 / #261, zamknięte Issue, CI PASS, peer review; S domyślnie, brak zatwierdzenia M przed merge |
| @lukaszbondar1 | +5 | #255 / #257, zatwierdzone M, zamknięte Issue, poprawki po review i studencki merge |
| @Hackeristi | +1 | Merytoryczne review modelu i migracji #261 |
| @Pawelkoz201 | +1 | Review i re-review #257, dwa potwierdzone błędy i testy regresji (jeden punkt za PR) |

**Łącznie 219 pkt; +7 za zadania, +2 za review.** Wcześniejsze punkty bez zmian.

### Uzupełnienie rozliczenia 01.12.2026 — +3 pkt

| Student | Przyrost | Podstawa |
|---|---:|---|
| @CzaroAmaro | +2 | #173 / #272, scalony przyrost E, zamknięte Issue i niezależne review; S domyślnie (brak potwierdzenia zatwierdzenia M przed merge) |
| @Pawelkoz201 | +1 | [Niezależne review #272](https://github.com/zio-wi-pb-mc/pb-science-office/pull/272#issuecomment-7320860761), 60 PASS na PostgreSQL |

**Łącznie 210 pkt; +11 pkt w obu rozliczeniach 01.12.** Wcześniejsze punkty bez zmian.

### Rozliczenie 01.12.2026 — +8 pkt

| Student | Przyrost | Podstawa |
|---|---:|---|
| @Patryk-Bura | +5 | #221 / #236, M zatwierdzone przez leada przed merge, zamknięte Issue, niezależne APPROVE |
| @Pawelkoz201 | +2 | #254 / #269, zamknięte Issue, niezależny odbiór i CI PASS; S domyślnie, brak zatwierdzenia M przed merge |
| @NacomiTagiera | +1 | Merytoryczne review i niezależna próba Demo #269 (01.12) |

**7 pkt za zadania + 1 pkt za review. Razem 207 pkt.** Nie odejmujemy wcześniej przyznanych punktów. E/#272 został odebrany w uzupełnieniu rozliczenia 01.12. #230 oczekuje na raport odtworzenia. Pozostałe zaległości rozliczamy według dowodów, nie liczby PR-ów.

### Rozliczenie 30.11.2026 — +21 pkt

| Student | Przyrost | Podstawa |
|---|---:|---|
| @Pawelkoz201 | +5 | #219 / PR #235 (M, zamknięte Issue) |
| @lukaszbondar1 | +7 | #220 / PR #237 (M); review #235 i #236 (po 1 pkt, jedna recenzja na PR) |
| @kolyasiquez | +5 | #196 / PR #234 (M), niezależny odbiór #260 i zamknięcie #196 |
| @Patryk-Bura | +1 | review #237 |
| @dperkowski | +1 | review #237 |
| @wersosn | +1 | review #232 z 26.11 |
| @Olinda-M | +1 | merytoryczny niezależny odbiór #234 w #196/#260; rozliczony jako review, bez drugiego punktowania #260 jako tasku bez PR |

**15 pkt za zadania + 6 pkt za recenzje.** #221 / #236 (M=5) oczekiwało w dniu 30.11; rozliczone 01.12. #230 (L=8) ma już peer review, ale nadal oczekuje na niezależny raport backup/restore. #214 i #216 pozostają otwarte. Nie rozliczamy jeszcze niescalonych prac.

### Audyt merge 10–18.11.2026 — zaksięgowane punkty

| Student | Przyrost | Podstawa |
|---|---:|---|
| @wersosn | **+2** | #205 / PR #207 (S) |
| @dperkowski | **+1** | review PR #209 |
| @Hackeristi | **+1** | review PR #222 |
| @patrycjachocko | **+3** | #200 / PR #231 (S); review PR #223 |
| @karichil | **+2** | #198 / PR #223 (S) |
| @Olinda-M | **+7** | #134 / PR #136 + korekta #210 (M, jedno Issue: 5); #208 / PR #209 (S: 2) |
| @Pawelkoz201 | **+3** | #195 / PR #211 (S); review PR #218 |
| @Camed | **+3** | #197 / PR #222 (S); review PR #231 |
| @lukaszbondar1 | **+1** | review PR #211 |
| @Patryk-Bura | **+2** | review PR #207 i PR #211 |

Łącznie zaksięgowano **+25 pkt**: **17 za 7 ukończonych zadań** (6 × S oraz 1 × M) i **8 za merytoryczne review**; uwzględniono limit 3 pkt/tydzień na review. Zmiany zostały przypisane rzeczywistym autorom/assignees i recenzentom, **bez względu na to, że prowadzący wykonał za nich merge**. #195 uzupełniono o jednoznacznego assignee @Pawelkoz201. Dla zadania #134 policzono punkty **tylko raz** dla @Olinda-M, a PR #210 (korekta tego zadania przez @dperkowski) nie generuje dodatkowego drugiego taska.

### Audyt merge — jeszcze niezaksięgowane (nie odejmujemy punktów za cudzy merge)

| Issue / PR | Autor | Przyczyna i dalszy krok |
|---|---|---|
| #199 / #224 | @Hackeristi | Zamknięte, ale peer review ma charakter ogólny — potrzebna konkretna ocena implementacji/odbioru |
| #201 / #229 | @Zapsiu | Zamknięte, ale review nie odnosi się merytorycznie do testów — potrzebna konkretna ocena kodu |
| #227 / #228 | @wersosn | Zamknięte, brak studenckiego peer review — wystarczy niezależna rzeczowa recenzja |
| #167 / #185 | @dperkowski | Zamknięte, zbyt ogólne peer review — potrzebna konkretna ocena dokumentacji |
| #230 / #232 | @Maciek-Sawicki | **L=8 zatwierdzone przez prowadzącego (jawny wyjątek terminowy)**; Issue otwarte: niezależny raport backup/restore; peer review wykonane 26.11 |
| #204 / #218 | @dperkowski | PR scalony, ale Issue pozostaje otwarte; po odbiorze zadania zweryfikować punkty |
| #124 / #225 | @TS40 | Issue otwarte; brak peer review, sprawdzić zakres odbioru i formalną kategorię L |
| #216 / #226 | @TS40 | Pierwszy etap importera; Issue pozostaje otwarte, brak peer review, dalszy zakres ORM |

**Rozmiary M/L:** wstępne M wpisane w treści Issue nie jest zatwierdzeniem leada. Zadania #197, #198, #200 mają w tym rozliczeniu bazowe S=2; wyższe M wymaga dowodu zatwierdzenia przez leada przed merge lub osobnej jawnej decyzji prowadzącego. Nie ma automatycznego przyznawania L po merge. Review napisane po merge można zweryfikować retrospektywnie, skoro to prowadzący wykonał merge bez udziału studentów.

### Zasady

- **S = 2 pkt** — domyślnie.
- **M = 5 pkt** — po zatwierdzeniu przez uprawnionego leada **przed merge**.
- **L = 8 pkt** — po zatwierdzeniu przez @mczajkowskipb **przed merge**.
- Merytoryczne peer review: **+1 pkt**, maks. 3 pkt / tydzień.
- Samo kliknięcie Approve bez merytorycznej treści nie gwarantuje punktu.
- Punkty za task: zamknięte Issue, jeden właściwy Assignee, merge do `dev` (lub Release do `main`), merytoryczne peer review.
- Jedno Issue punktujemy tylko raz.
- Nie punktujemy liczby commitów, linii, samych Issue/PR ani sztucznego dzielenia pracy.

### Historyczne pozycje nierozliczone na 03.11 — archiwalne przypomnienie

Uwaga: poniżej zachowano ślad historycznego backlogu z 03.11; aktualne rozliczenie PR 10–18.11 znajduje się w tabelach wyżej. Nie sumować tych wpisów drugi raz.


- #136 / #134 — Aleksandra Masiejczyk: **rozliczono 18.11 (+5 M)** po PR #210 i zamknięciu #134.
- #164 / #125 — Miłosz Dubowski: brak studenckiego merytorycznego peer review PR.
- #117 / #116 — Cezary Babik: Issue #116 otwarte.
- #123 / #120 — Emilia Drewnowska: Issue otwarte i dwóch Assignees.
- #99 / #81 — Aleksandra Masiejczyk: Issue #81 otwarte.
- #105 / #79 — Patrycja Choćko: brak merytorycznego peer review studenta.
- #88 / #87 — Jakub Mirończuk: brak merytorycznego peer review studenta.
- #63 / #30 — Daniel Perkowski: brak merytorycznego peer review studenta.
- #29 / #20 — Aleksandra Masiejczyk: brak merytorycznego peer review studenta.
- #27 / #26 — Jakub Mirończuk: brak merytorycznego peer review studenta.


### Decyzja prowadzącego — #230 / PR #232 (18.11.2026)

- **Rozmiar L (8 pkt) zatwierdzony** dla #230 / #232, mimo że PR był już scalony. To **jawny, jednostkowy wyjątek** od wymogu zatwierdzenia L przed merge; nie zmienia ogólnej zasady dla kolejnych zadań.
- Wykonawcę i punkty rozliczamy po sprawdzeniu pozostałych warunków leaderboardu oraz niezależnego odbioru backup → restore na osobnej bazie; nie dopisujemy 8 pkt automatycznie do snapshotu z 03.11.
- Studenci samodzielnie scalają PR-y do `dev`. Wydania `dev` → `main` pozostają w gestii prowadzącego; wcześniejsze scalenia nie wykluczają rozliczenia wkładu.


---

## Aktywność studentów — 10–18 listopada

**Historyczne zestawienie: 16 scalonych PR w okresie 10–18 listopada, 12 różnych autorów, 5 zespołów.** To nowa aktywność i realna implementacja, ale PR-y mają różny zakres. Tabela opisuje *zakończone scalenia*, nie punkty i nie indywidualne oceny.

| Zespół | Autorzy i scalone PR | Rezultat |
|---|---|---|
| **A — 4 PR** | Daniel Perkowski [PR #210](https://github.com/zio-wi-pb-mc/pb-science-office/pull/210), [PR #185](https://github.com/zio-wi-pb-mc/pb-science-office/pull/185), [PR #218](https://github.com/zio-wi-pb-mc/pb-science-office/pull/218); Aleksandra Masiejczyk [PR #209](https://github.com/zio-wi-pb-mc/pb-science-office/pull/209) | Referencyjne kwoty, testy i obsługa błędów |
| **B — 5 PR** | Gabriel Chomiczewski [#222](https://github.com/zio-wi-pb-mc/pb-science-office/pull/222), Karina Chilkiewicz [#223](https://github.com/zio-wi-pb-mc/pb-science-office/pull/223), Klaudia Klim [#224](https://github.com/zio-wi-pb-mc/pb-science-office/pull/224), Patrycja Choćko [#231](https://github.com/zio-wi-pb-mc/pb-science-office/pull/231), Bartłomiej Karanowski [#229](https://github.com/zio-wi-pb-mc/pb-science-office/pull/229) | Model, formularz, widoki i testy F01 |
| **C — 4 PR** | Weronika Sosnowska [#207](https://github.com/zio-wi-pb-mc/pb-science-office/pull/207), [#228](https://github.com/zio-wi-pb-mc/pb-science-office/pull/228); Maciej Sawicki [#232](https://github.com/zio-wi-pb-mc/pb-science-office/pull/232); Mykola Nishchymnyi [#234](https://github.com/zio-wi-pb-mc/pb-science-office/pull/234) | Konta demo, wymagania odbioru, backup/restore i doctor.py |
| **D — 2 PR** | Tomasz Sidoruk [PR #225](https://github.com/zio-wi-pb-mc/pb-science-office/pull/225), [PR #226](https://github.com/zio-wi-pb-mc/pb-science-office/pull/226) | Plan zgodności i pierwszy importer |
| **F — 1 PR** | Paweł Kozikowski [PR #211](https://github.com/zio-wi-pb-mc/pb-science-office/pull/211) | Mobilny widok F3 |
| **E — bez nowego merge** | [PR #174](https://github.com/zio-wi-pb-mc/pb-science-office/pull/174) był wówczas Draftem | Otwarta krytyczna praca nad uprawnieniami |

**Jak to czytać:** tabela obejmuje wszystkie 16 merge z 10–18 listopada. Punkty są teraz rozliczane indywidualnie według tabeli poniżej, a nie automatycznie według liczby merge. Największe wdrożeniowe przyspieszenie nastąpiło w B i D. Zespół E ma ważne zadanie w toku, ale brak scalenia nie dowodzi braku pracy. Liczba PR nie zastępuje oceny działania produktu.

