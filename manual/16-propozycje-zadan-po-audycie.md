# Co robić teraz

**Stan 23.12.2026:** dev `5efc5a9`, [CI PASS](https://github.com/zio-wi-pb-mc/pb-science-office/actions/runs/51199014727). [Studenckie /test/](https://nauka.pb.edu.pl/test/) uruchomiono 18.12 na syntetycznej bazie (zgłoszony SHA `d008a8e`, smoke PASS, [#266](https://github.com/zio-wi-pb-mc/pb-science-office/issues/266)); [PR #286](https://github.com/zio-wi-pb-mc/pb-science-office/pull/286) scalony 20.12. [Instancja prowadzącego /test/mc/](https://nauka.pb.edu.pl/test/mc/) pozostaje odrębna. Niezależny odbiór [#246](https://github.com/zio-wi-pb-mc/pb-science-office/issues/246) na /test/ i aktualnym SHA nadal otwarty.

## Co każdy robi teraz

!!! important "Nie czekamy na kolejne zajęcia"
    Studenckie Demo jest uruchomione. Dane do kont syntetycznych przekazuje zespół C prywatnie. Każdy student powinien mieć aktywne zadanie, niezależne review albo konkretny scenariusz testowy. Jeśli dotychczasowe zadanie stoi, wpisz w Issue przyczynę, następny krok i przewidywany termin. Jeżeli nie masz zadania — przejmij jedno z listy poniżej. Samo czekanie na inny zespół nie jest planem.

- [ ] **Mam aktywne Issue** — przypisany wykonawca i konkretny następny krok.
- [ ] **Kończę zaległą pracę** — aktualny dev, rozwiązane konflikty, testy, niezależne review i zielone CI.
- [ ] **Pomagam odblokować inny PR** — niezależne review albo test, bez duplikowania implementacji.
- [ ] **Sprawdzam po wdrożeniu** — na [studenckim /test/](https://nauka.pb.edu.pl/test/accounts/login/), podaję SHA, rolę, kroki i PASS/FAIL/BLOCKED. Nie publikuję haseł ani danych rzeczywistych.

### Zaległe PR-y i zadania blokujące dalszą pracę

| Obszar | Następny krok i odpowiedzialność |
|---|---|
| **D — importer** | [#259](https://github.com/zio-wi-pb-mc/pb-science-office/pull/259) @TS40 — APPROVE, ale konflikt z dev; zaktualizować i po review/CI scalić. Następnie @Orangunio [#283](https://github.com/zio-wi-pb-mc/pb-science-office/pull/283) — pełny retest importu, nie tylko lokalny snapshot. |
| **B — F02** | [#263](https://github.com/zio-wi-pb-mc/pb-science-office/pull/263) @Hackeristi + @Zapsiu (#245) — rozwiązać konflikt, powtórzyć testy, review, merge; uruchomić #298. |
| **A — finanse** | [#287](https://github.com/zio-wi-pb-mc/pb-science-office/pull/287) @Olinda-M — APPROVE, rozwiązać konflikt, CI i merge, potem retest na /test/. A/F przejąć #309 i #308. |
| **E — role** | [#311](https://github.com/zio-wi-pb-mc/pb-science-office/issues/311) @CzaroAmaro — PR z docelowym zakresem ról; E/F przejąć #313 i #310. |
| **C — odbiór** | [#246](https://github.com/zio-wi-pb-mc/pb-science-office/issues/246) @Grinnazar — niezależny odbiór serwera; [#293](https://github.com/zio-wi-pb-mc/pb-science-office/pull/293) i [#295](https://github.com/zio-wi-pb-mc/pb-science-office/pull/295) zaktualizować, rozwiązać konflikty i domknąć review. |
| **C/A — baza** | [#247](https://github.com/zio-wi-pb-mc/pb-science-office/pull/247) @Leucist + [#290](https://github.com/zio-wi-pb-mc/pb-science-office/pull/290) @dperkowski — test istniejącego wolumenu i restore z rolami, następnie #306. |
| **F/E — interfejs** | [#319](https://github.com/zio-wi-pb-mc/pb-science-office/pull/319) po APPROVE — domknąć; #320 przed #321, #323 po uzgodnieniu zakresu. B/finanse włączają swój layout do #302. |

Prowadzący przypomniał bezpośrednio w zaległych Issues/PR-ach. **Nie otwieramy kolejnych podobnych zadań, dopóki wcześniejsze nie zostaną odebrane albo nie ma ustalonego konkretnego powodu zmiany zakresu.** Priorytetem jest działający produkt do 31 stycznia.

## Zadania do przejęcia — bez wykonawcy (23.12)

**Nie masz aktywnego zadania? Wybierz jedno z poniższych zgłoszeń, przypisz się jako Assignee i zacznij pracę.** Można działać poza swoim zespołem; przy zmianach finansów, uprawnień i infrastruktury najpierw uzgodnij rozwiązanie z opiekunem modułu.

- [ ] **P0 · [#309 — drugi zapis planu pokazuje mylący sukces](https://github.com/zio-wi-pb-mc/pb-science-office/issues/309)** — A/F: odtworzyć w dwóch kartach; odróżnić konflikt od ponowienia identycznej operacji; test PostgreSQL.
- [ ] **Pilne · [#314 — strona główna /test/ wyświetla JSON](https://github.com/zio-wi-pb-mc/pb-science-office/issues/314)** — F/C: przekierowanie do logowania/dashboardu, zachować health i prefiks; mały samodzielny PR.
- [ ] **[#308 — wydatek z rezerwy do kategorii spoza planu](https://github.com/zio-wi-pb-mc/pb-science-office/issues/308)** — A/F: sprawdzić regułę, formularz, kwoty i saldo; test regresji.
- [ ] **[#313 — odtwarzalne uprawnienia grup](https://github.com/zio-wi-pb-mc/pb-science-office/issues/313)** — E/F: uzgodnić macierz z #311, test nowego konta i odebrania członkostwa.
- [ ] **[#310 — niezależne testy ról i przypisań](https://github.com/zio-wi-pb-mc/pb-science-office/issues/310)** — E lub inny zespół: testy HTML/JSON/CSV, odmowy i cofnięcia dostępu; zapisać rolę, SHA i wyniki.
- [ ] **[#300 — panel przypisań administratora](https://github.com/zio-wi-pb-mc/pb-science-office/issues/300)** — E/F: sprawdzić istniejący panel i prawa, dodawanie/cofanie przypisań bez nadawania superusera.

!!! note "Nie dubluj pracy"
    #304, #305, #307 i #312 są nadal otwarte, ale [PR #315](https://github.com/zio-wi-pb-mc/pb-science-office/pull/315) jest już scalony. Powtórz test po wdrożeniu i domknij zgłoszenia; nie otwieraj konkurencyjnych PR-ów.

**Jak przejąć zadanie:** sprawdź najnowsze komentarze i istniejące PR-y → przypisz się → napisz krótko plan i ewentualną blokadę → PR z testem → niezależne review, CI i retest. Za zakończone zadania i merytoryczne review przysługują punkty zgodnie z [zasadami leaderboardu](19-dashboard-projektu.md#zasady).

[Aktualna lista zgłoszeń bez wykonawcy](https://github.com/zio-wi-pb-mc/pb-science-office/issues?q=is%3Aissue+is%3Aopen+no%3Aassignee) — pomiń wpisy organizacyjne, profile i raporty postępów.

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
- **C:** #286 i #280 scalone, #266 i #279 zamknięte. Powtórzyć niezależny odbiór #246 na /test/ (nie tylko lokalne Demo); #230 formalnie otwarte.

## Najpierw retest i naprawy (wyniki 16 grudnia)

Na wspólnych zajęciach sprawdzaliśmy R1–R6 w dwóch mieszanych zespołach. Konfiguracja zmieniała się podczas prób; wyniki z różnych momentów nie są bezpośrednio porównywalne.

| Obszar | Stan / oczekiwany retest |
|---|---|
| R1/R2 — kierownicy | 10 projektów na konto w chwili kontroli; lista działa. Trzy raporty studentów potwierdzają izolację. Powtórzyć szczegóły, JSON, CSV, cudzy URL = 404. |
| R3 — dziekan | Tymczasowo 14 projektów jednego wydziału. GET lista/szczegóły 200, formularze zapisu 403. Sprawdzić dostęp spoza zakresu. |
| R4 — rektor | Tymczasowo 80 aktywnych projektów w chwili przypisania. GET lista/szczegóły 200, formularze zapisu 403. |
| R5 — admin/nauka | Jawne view/add/change, lista i formularz tworzenia 200. Potwierdzić POST, trwałość i edycję własnego projektu; cudzy nieprzypisany projekt = 404. |
| R6 — F01/raporty | F01 ma właściciela, nie relację z projektem. Zestawienie i CSV potwierdzone w dwóch raportach. Uzgodnić proces F01, oddzielnie testować zapis i izolację fiszek. |
| Nawigacja | Trzy niezależne raporty o niedziałającym menu na węższym ekranie; priorytet naprawy. |
| F02 | Scenariusze [#298](https://github.com/zio-wi-pb-mc/pb-science-office/issues/298) gotowe, widoki [PR #263](https://github.com/zio-wi-pb-mc/pb-science-office/pull/263) niescalone; testy stagingowe BLOCKED do wdrożenia. |

Źródła wyników: [#298](https://github.com/zio-wi-pb-mc/pb-science-office/issues/298), [#296](https://github.com/zio-wi-pb-mc/pb-science-office/issues/296), [#297](https://github.com/zio-wi-pb-mc/pb-science-office/issues/297), [#292](https://github.com/zio-wi-pb-mc/pb-science-office/issues/292). Część poprawek obsługi błędów weszła do dev w #286; docelowe role nadal wymagają #311/#313. To odbiór studencki, nie odbiór Działu Nauki.

## Nowe zgłoszenia po testach

- [#299 — menu i paginacja](https://github.com/zio-wi-pb-mc/pb-science-office/issues/299) · [#300 — panel przypisań](https://github.com/zio-wi-pb-mc/pb-science-office/issues/300) · [#301 — proces F01](https://github.com/zio-wi-pb-mc/pb-science-office/issues/301).
- #299: wspólna nawigacja B/F, test 390 px i desktop.
- #300: E/F sprawdza istniejący panel Django admin, jawne uprawnienia i dodanie/cofnięcie przypisania zamiast edycji w miejscu. Nie nadawać superuser.
- #301: B/E/F uzgadnia proces fiszki, właściciela i powiązanie z projektem przed implementacją.

## Nowe wyniki testów — 16.12, kolejna aktualizacja

- **P0** [#309](https://github.com/zio-wi-pb-mc/pb-science-office/issues/309): drugi zapis planu z inną kwotą daje mylący sukces. A/F: odróżnić konflikt od identycznego ponowienia, test dwóch kart i PostgreSQL; sprawdzić również klucze operacji.
- **P1** [#308](https://github.com/zio-wi-pb-mc/pb-science-office/issues/308): kategoria spoza planu przy finansowaniu z rezerwy — A/F sprawdzają zgodność formularza, usługi i reguły finansowej, test kwoty, narzutów, salda oraz storna.
- **P1** [#303](https://github.com/zio-wi-pb-mc/pb-science-office/issues/303): kolizja klucza po zmianie roku projektu; F/D, nie zmieniać istniejących kluczy bez kontroli powiązań.
- **P2** [#307](https://github.com/zio-wi-pb-mc/pb-science-office/issues/307): kolumna wydziału; [#304](https://github.com/zio-wi-pb-mc/pb-science-office/issues/304) (duplikat [#305](https://github.com/zio-wi-pb-mc/pb-science-office/issues/305)): automatyczne filtrowanie. Małe naprawy w ramach wspólnego UI [#302](https://github.com/zio-wi-pb-mc/pb-science-office/issues/302).
- [#120](https://github.com/zio-wi-pb-mc/pb-science-office/issues/120) zamknięte jako dokumentacja. Wdrożenie ról to nowe zadanie [#311](https://github.com/zio-wi-pb-mc/pb-science-office/issues/311), koordynuje E z F/A; niezależne testy [#310](https://github.com/zio-wi-pb-mc/pb-science-office/issues/310). Nie uznawać lokalnego odczytu /test/mc/ za implementację w dev.

## Wspólny interfejs — priorytet P0

[#302](https://github.com/zio-wi-pb-mc/pb-science-office/issues/302): F koordynuje z B jeden bazowy szablon Django, wspólne menu, CSS/JS, tabele, formularze i komunikaty; A dostosowuje finanse, E weryfikuje widoczność akcji, C zasoby i wdrożenie. Naprawa #299 w ramach tego samego rozwiązania. Bez nowego frameworka i sześciu osobnych projektów graficznych. Kryterium: wszystkie główne widoki spójne, działają przy 390/768/1440 px, brak martwych linków, niezależny retest na `/test/`.

## Zespół C — konkretne zadania (priorytet P0)

1. **Utrzymywać /test/ i wykonać odbiór #246** — #266/#286 zakończone. Zgłoszono smoke PASS na `d008a8e`; kolejny krok: aktualizacja na uzgodniony zielony SHA dev, test niezależny i GO/NO-GO. [Instrukcja utrzymania](18-srodowiska-mvp.md#zespol-c-uruchomienie-test-krok-po-kroku). Nie ingerować w /test/mc/.
2. **Przygotować docelową bazę produkcyjną** — [#306](https://github.com/zio-wi-pb-mc/pb-science-office/issues/306). C: PostgreSQL, role, migracje, backup/restore, odrębne środowisko. D: importer i uzgodnienie danych. A: sumy i historia finansowa. E: zakresy dostępu. Najpierw pusta baza, po zatwierdzeniu miejsca przez prowadzącego; żadnych rzeczywistych danych ani testowych kont w produkcji.
3. **Odbiór i utrzymanie** — [#246](https://github.com/zio-wi-pb-mc/pb-science-office/issues/246) / #293, #295, #280, #247, #290. Po każdej aktualizacji /test/ zapisać SHA, wynik smoke i ewentualne blokady. Niezależny retest przez inną grupę. @Leucist i @kolyasiquez koordynują wdrożenie, @Grinnazar odbiór, @wersosn i @Maciek-Sawicki backup/restore; role i migracje z D/A. 

## Zasada szybkiej naprawy błędów

Kto znajdzie prosty błąd, sprawdza czy istnieje Issue, zakłada je jeśli nie ma, przypisuje się i od razu naprawia (także w module innego zespołu). Nie trzeba czekać na autora modułu ani na kolejne zajęcia. Krótki opis: URL, rola, kroki, oczekiwany/rzeczywisty wynik. Mała poprawka w osobnej gałęzi, test regresji lub dowód odtworzenia przed/po, PR powiązany z Issue, niezależne review, zielone CI, merge przez studenta i retest po wdrożeniu. Nie otwieramy kilku PR-ów do tego samego błędu. Większe zmiany, uprawnienia, finanse, migracje i decyzje biznesowe uzgadniamy z właścicielami obszarów. Nie naprawiamy błędów przez obchodzenie autoryzacji lub edycję wspólnej bazy.

## Zadania A–F na najbliższe dni

| Zespół | Priorytet i zadanie | Kryterium odbioru |
|---|---|---|
| A | [#264](https://github.com/zio-wi-pb-mc/pb-science-office/issues/264) / [PR #287](https://github.com/zio-wi-pb-mc/pb-science-office/pull/287), [#214](https://github.com/zio-wi-pb-mc/pb-science-office/issues/214), [PR #290](https://github.com/zio-wi-pb-mc/pb-science-office/pull/290) — finanse; [#204](https://github.com/zio-wi-pb-mc/pb-science-office/issues/204) zamknięte po lokalnej próbie. | Plan, rezerwacja, wydatek, storno, saldo i raport na danych syntetycznych; oczekiwane kwoty przed testem. B/F powtarzają. |
| B | [PR #263](https://github.com/zio-wi-pb-mc/pb-science-office/pull/263) i [#245](https://github.com/zio-wi-pb-mc/pb-science-office/issues/245) — F02; [#298](https://github.com/zio-wi-pb-mc/pb-science-office/issues/298) — 10 scenariuszy; [#253](https://github.com/zio-wi-pb-mc/pb-science-office/issues/253) — niestabilny test F01. Wspólnie z F naprawa nawigacji. | Review, zielone CI, merge autora, test F01/F02 po wdrożeniu; poprawne menu na wąskim ekranie. |
| C | [#266](https://github.com/zio-wi-pb-mc/pb-science-office/issues/266) / [PR #286](https://github.com/zio-wi-pb-mc/pb-science-office/pull/286), [#246](https://github.com/zio-wi-pb-mc/pb-science-office/issues/246) / [PR #293](https://github.com/zio-wi-pb-mc/pb-science-office/pull/293), [#294](https://github.com/zio-wi-pb-mc/pb-science-office/issues/294) / [PR #295](https://github.com/zio-wi-pb-mc/pb-science-office/pull/295), [#296](https://github.com/zio-wi-pb-mc/pb-science-office/issues/296). | Wdrożenie #266 zakończone; niezależnie powtórzyć #246, health, proxy, sesje, CSRF, retest 403/404/500. Odbiór backup/restore scalony ([PR #280](https://github.com/zio-wi-pb-mc/pb-science-office/pull/280)). |
| D | [PR #259](https://github.com/zio-wi-pb-mc/pb-science-office/pull/259) po poprawce i APPROVE F, [PR #283](https://github.com/zio-wi-pb-mc/pb-science-office/pull/283) / [#265](https://github.com/zio-wi-pb-mc/pb-science-office/issues/265), [#297](https://github.com/zio-wi-pb-mc/pb-science-office/issues/297). | Drugi import bez duplikatów, zgodność kluczy przypisań i sekwencji PostgreSQL, jawne odrzucenia; nie dotykać wspólnej bazy. |
| E | [#311](https://github.com/zio-wi-pb-mc/pb-science-office/issues/311), [#310](https://github.com/zio-wi-pb-mc/pb-science-office/issues/310), [#181](https://github.com/zio-wi-pb-mc/pb-science-office/issues/181), [#249](https://github.com/zio-wi-pb-mc/pb-science-office/issues/249) — docelowe role, izolacja, uzgodnienie F01. | Dziekan: właściwy wydział; rektor: zakres uzgodniony; bez nadawania roli admin/kierownik. Testy HTML/JSON/CSV/raportów, zmiana wydziału, cofnięcie dostępu i blokada zapisu. |
| F | [#292](https://github.com/zio-wi-pb-mc/pb-science-office/issues/292), [#213](https://github.com/zio-wi-pb-mc/pb-science-office/issues/213), [#275](https://github.com/zio-wi-pb-mc/pb-science-office/issues/275), [#296](https://github.com/zio-wi-pb-mc/pb-science-office/issues/296) — integracja, nawigacja, projekty. [PR #284](https://github.com/zio-wi-pb-mc/pb-science-office/pull/284) i [PR #291](https://github.com/zio-wi-pb-mc/pb-science-office/pull/291) na dev. | Trwałość tworzenia i edycji, zgodność filtrów i eksportu, testy A/E. Archiwizacja/przywracanie do decyzji z Działem Nauki, nie twarde kasowanie. |

### Koordynacja

- A: @dperkowski, @Olinda-M, @mielonxd — odbiór finansów i raportów.
- B: @Hackeristi — domknięcie #263; @Zapsiu — odbiór #245; @patrycjachocko — scenariusze #298; @karichil i @Camed — F01/F02, walidacja i UX.
- C: @Leucist i @kolyasiquez — utrzymanie /test/; @Grinnazar — #293/#295; @wersosn i @Maciek-Sawicki — #280 i odtwarzanie.
- D: @TS40 — #259; @Orangunio — #283/#297, kontrola danych.
- E: @CzaroAmaro, @Emili-d, @michalborawski — wdrożenie ról #311, testy #310 i odbiór z F; SAML2 #249 osobno.
- F: @Pawelkoz201 — #296/#292, koordynacja; @lukaszbondar1, @Patryk-Bura, @NacomiTagiera — wspólna weryfikacja filtrów, edycji, przypisań i regresji.

Liderzy uzgadniają wykonawcę konkretnej naprawy w Issue; nie otwieramy konkurencyjnych PR-ów. Praca samodzielna do następnego odbioru: najpierw podział i blokady w Issues, następnie małe PR-y, niezależny review, wdrożenie i retest. C utrzymuje /test/; /test/mc/ pozostaje do odbioru przez prowadzącego.

## Scenariusze i zasady zgłoszeń

| Grupa | Materiał |
|---|---|
| A | [#204](https://github.com/zio-wi-pb-mc/pb-science-office/issues/204), [PR #287](https://github.com/zio-wi-pb-mc/pb-science-office/pull/287) — finanse |
| B | [#298](https://github.com/zio-wi-pb-mc/pb-science-office/issues/298) — 10 prób F02 i raporty R1–R6 |
| C | [#294](https://github.com/zio-wi-pb-mc/pb-science-office/issues/294), [PR #295](https://github.com/zio-wi-pb-mc/pb-science-office/pull/295) — 10 prób infrastruktury i integracji |
| D | [#297](https://github.com/zio-wi-pb-mc/pb-science-office/issues/297) — 5 prób projektów i uprawnień |
| E | [PR #270](https://github.com/zio-wi-pb-mc/pb-science-office/pull/270), [#310](https://github.com/zio-wi-pb-mc/pb-science-office/issues/310) — kontrola dostępu |
| F | [#292](https://github.com/zio-wi-pb-mc/pb-science-office/issues/292) — 3 próby F3/F4 |

Każdy student powtarza próbę własnego i cudzego modułu. Zapisuje PASS / FAIL / BLOCKED, czas, wersję, URL, rolę, kroki i wynik oczekiwany/rzeczywisty. Jeden błąd = jedno zgłoszenie; kolejne reprodukcje dopisujemy w komentarzach. Nie publikujemy haseł, danych osobowych ani dumpów. Nie wykonujemy resetu, restore ani testów obciążeniowych wspólnej instancji. Zapis tylko na syntetycznych projektach testowych, oznaczonych jednoznacznie.

Po review i zielonym CI autorzy scalają własne PR-y. Punkty zgodnie z [#86](https://github.com/zio-wi-pb-mc/pb-science-office/issues/86); wyniki testów i błędy wymagają udokumentowanego odbioru.

[Start](index.md) · [Dashboard](19-dashboard-projektu.md) · [Plan do 31 stycznia](23-plan-do-31-stycznia.md)
