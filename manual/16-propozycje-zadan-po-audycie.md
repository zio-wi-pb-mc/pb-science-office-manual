# Co robić teraz — 9 grudnia

**Stan 09.12.2026:** `dev` = `14af05c`, [CI PASS](https://github.com/zio-wi-pb-mc/pb-science-office/actions/runs/48176536586). #282 (filtr wydziału HTML/JSON/CSV) już na dev; #242/#244 zamknięte, #263 bez konfliktu i CI PASS. D: #259 po niezależnej próbie, nowy #283 z raportem uzgodnienia importu. F potwierdził lokalne Docker Demo (08.12, `a039c8d`, DEBUG=False). Kontrola VM 08.12 wieczorem: pusty katalog i brak rootless; do 09.12 nie zgłoszono uruchomienia stagingu. Priorytet #217/#266 i niezależny odbiór #246.

## Najbliższe zajęcia i kolejny tydzień

| Zespół | Najbliższe zadania | Kolejny krok |
|---|---|---|
| A | Finanse #248–252 scalone. #264 niezależny odbiór na dev, #214 domknięcie kryteriów. | #215 raporty kwot; CSV listy projektów #274 na dev. |
| B | #242/#244 zamknięte; #263 bez konfliktu, CI PASS, końcowy odbiór #245. | #253, odbiór obu formularzy, pomoc w UI i testach finansów po domknięciu F02. |
| C | **P0: działające Demo na VM na najbliższe zajęcia**, #217/#266, #246 odbiór. Instrukcja: [Środowiska](18-srodowiska-mvp.md). | #280 raport restore (#279/#230), #247 CI PASS — konflikt i próba aktualizacji istniejącej bazy. |
| D | #259 poprawiona reguła roku, CI PASS; #265 niezależny odbiór, zweryfikować źródłowe mapowanie wydziałów. | Próbna migracja na osobnej bazie; uzgodnić z A trwały import finansów. |
| E | #270/#281 scalone; zamknąć #181 po odbiorze. #120 macierz ról. | #249 lokalny SAML2 i metadane; testy uprawnień na dev. |
| F | #282 scalony po poprawce BigAutoField i peer review; zamknąć #276. Paweł: lokalne Demo PASS. #275 do decyzji biznesowej. | Koordynacja integracji A/D/E, #213 i odbiór #246. |

Studenci samodzielnie scalają PR-y do dev po review i zielonym CI. Najpierw domykamy bieżące prace. Liderzy uzgadniają zależności i recenzentów w istniejących Issues; nowe zadania tylko w razie potrzeby.

## Na najbliższe zajęcia — przygotowanie pokazu

- **C — Vladislav i Mykola:** jedno wspólne wdrożenie #266, rootless Docker, aktualny dev, osobna baza, migracje, jawny seed, uruchomienie lokalne i przez /test/. W #266 podać SHA, potwierdzenie rootless, stan usług oraz wyniki health/readiness, logowania, static i CSRF. Gdy coś nie działa, zgłosić konkretny błąd i potrzebną zmianę od razu.
- **C — Nazar:** niezależnie wykonać #246 najpierw lokalnie, następnie na VM; zapisać SHA i PASS/FAIL dla pełnych scenariuszy. Nie czekać na wdrożenie z próbą lokalną.
- **A/B/E/F:** przygotować krótkie, powtarzalne scenariusze na syntetycznych danych: A — budżet i operacja finansowa; B — F01 zapis i ponowny odczyt (F02 tylko po integracji i odbiorze); E — dwa konta i odmowa dostępu; F — lista, szczegóły, CRUD i CSV. F koordynuje kolejność pokazu z C. Wyniki w istniejących Issues, nie w nowym obszernym dokumencie.
- **D:** kontynuować #259/#265 na odrębnej bazie, przygotować krótkie zestawienie liczby zaimportowanych, odrzuconych i wstrzymanych rekordów. Nie blokować pierwszego pokazu przez importer.

Na zajęciach pokazujemy działające fragmenty, a jeśli staging jest zablokowany — lokalne Demo i konkretną listę blokad. Nie używamy rzeczywistych danych ani kont uczelnianych.

### Stan przygotowania na 09.12

F: Paweł zgłosił lokalny PASS (CRUD, ponowny odczyt i odmowa 404). D: w #283 zgłoszono uzgodnienie 4 059 prac MVP i 210 284 zapisów rozliczeniowych, w tym 95 prac wstrzymanych i 1 679 związanych zapisów; to wynik raportu autora, nie trwały import finansów. A/B/E/C: pokazać działające scenariusze i wyniki odbiorów w istniejących Issues. #275: zasady archiwizacji są propozycją A/E/F do decyzji Działu Nauki, nie rozszerzają automatycznie MVP.

## Zadania i wykonawcy

| Kto | Zadanie | Oczekiwany wynik |
|---|---|---|
| A — @dperkowski | [#214](https://github.com/zio-wi-pb-mc/pb-science-office/issues/214), PR #248–252 scalone | Domknąć odbiór #214, wesprzeć #264 i #215 |
| A — @Olinda-M | [#264](https://github.com/zio-wi-pb-mc/pb-science-office/issues/264) | Niezależny odbiór finansów, kwoty i uprawnienia na aktualnym dev |
| A — @mielonxd | [#215](https://github.com/zio-wi-pb-mc/pb-science-office/issues/215) | CSV #274 i filtr #282 na dev; dalsze raporty kwot |
| B — @Camed | [#253](https://github.com/zio-wi-pb-mc/pb-science-office/issues/253) | Model F02 #241 zakończony; teraz poprawka testu F01 #253 |
| B — @karichil | [#242](https://github.com/zio-wi-pb-mc/pb-science-office/issues/242) | #242 zamknięte, migracja odebrana; wesprzeć #263 i pokazać F02 |
| B — @Hackeristi | [#243](https://github.com/zio-wi-pb-mc/pb-science-office/issues/243) | #263 bez konfliktu, CI PASS; końcowe potwierdzenie Bartłomieja i merge |
| B — @patrycjachocko | [#244](https://github.com/zio-wi-pb-mc/pb-science-office/issues/244) | #244 zamknięte, 36/36 F02 i 625 PASS/2 SKIP w raporcie; wesprzeć odbiór #263 |
| B — @Zapsiu | [#245](https://github.com/zio-wi-pb-mc/pb-science-office/issues/245) | Niezależny odbiór widoków #263: POST, zapis, ponowny odczyt, CSRF i odmowy; bez dublowania testów |
| C — @Grinnazar | [#246](https://github.com/zio-wi-pb-mc/pb-science-office/issues/246) | Odbiór lokalny i staging: dwa konta, CRUD, F01 i smoke finansów; PASS/FAIL |
| C — @wersosn | #279 / PR #280, #246/#265 | Uzupełnić raport backup/restore, konflikt z dev; następnie niezależny odbiór stagingu i wsparcie D |
| C — @Maciek-Sawicki | [#230](https://github.com/zio-wi-pb-mc/pb-science-office/issues/230) | Review #280, odbiór #230 po uzupełnieniu raportu |
| C — @kolyasiquez | [#266](https://github.com/zio-wi-pb-mc/pb-science-office/issues/266) | Rootless Docker na VM, wspólne uruchomienie z Vladislavem, prefiks /test/, HTTPS, cookies, static i CSRF; wynik w #266 |
| C — @Leucist | [#217](https://github.com/zio-wi-pb-mc/pb-science-office/issues/217), [#233](https://github.com/zio-wi-pb-mc/pb-science-office/issues/233) | Priorytet: działające Demo na VM na najbliższe zajęcia, koordynacja #266/#246; #247 ma już CI PASS; rozwiązać konflikt i sprawdzić przejście ze starej bazy |
| D — @TS40 | [#216](https://github.com/zio-wi-pb-mc/pb-science-office/issues/216), [PR #259](https://github.com/zio-wi-pb-mc/pb-science-office/pull/259) | #259: test F potwierdza idempotencję, rollback i sumy; poprawić etykietę licznika i test, następnie peer review i merge |
| D — @Orangunio | [#265](https://github.com/zio-wi-pb-mc/pb-science-office/issues/265) | #283: raport próbnego importu; po #259 ponowić próbę, dopiąć izolację bazy i kontrolę parsera |
| E — @CzaroAmaro | [#120](https://github.com/zio-wi-pb-mc/pb-science-office/issues/120), testy #271 | #173 zakończone, #281 na dev; szersze role, odbiór #181 i przypisań |
| E — @Emili-d | [#181](https://github.com/zio-wi-pb-mc/pb-science-office/issues/181), [#120](https://github.com/zio-wi-pb-mc/pb-science-office/issues/120) | #270 scalony; podlinkować końcowy odbiór i zamknąć #181, wesprzeć #120 |
| E — @michalborawski | [#249](https://github.com/zio-wi-pb-mc/pb-science-office/issues/249), [#120](https://github.com/zio-wi-pb-mc/pb-science-office/issues/120) | SAML2 lokalnie, metadane i kontrakt uprawnień |
| F — @Pawelkoz201 | [#213](https://github.com/zio-wi-pb-mc/pb-science-office/issues/213), wsparcie #246 | #254 zakończone; lokalne Demo PASS zgłoszone w #217; #275 archiwizacja do uzgodnienia z DN, wsparcie #259 |
| F — @lukaszbondar1 | #276 / PR #282, #215 | #282 scalony po peer review; zamknąć #276 (M zatwierdzone), wesprzeć raporty #215 |
| F — @Patryk-Bura | [#221](https://github.com/zio-wi-pb-mc/pb-science-office/issues/221), [#256](https://github.com/zio-wi-pb-mc/pb-science-office/issues/256) |  #273 scalony; wsparcie #264/#259, sprawdzić kontrakt wydziałów w finansach i migracji |
| F — @NacomiTagiera | [#267](https://github.com/zio-wi-pb-mc/pb-science-office/issues/267) | #271 scalony; wesprzeć #246/#120 w odbiorze przypisań i odmów |

Po zakończeniu bieżącego zadania zgłoś liderowi gotowość do review lub pomocy przy następnym. Nie otwieraj konkurencyjnego rozwiązania. Rozmiary zadań i punkty zgodnie z [#86](https://github.com/zio-wi-pb-mc/pb-science-office/issues/86).

## Wsparcie i zaległe odbiory

- C w pierwszej kolejności uruchamia VM i odbiera staging (#217/#266/#246); wspiera D i E po uruchomieniu.
- Po F02 B pomaga A w testach i UX bez przepisywania działającego UI.
- Recenzje zaległych prac: #224, #229, #228, #185, #225, #226. #272 rozliczone. Konkretni recenzenci wskazani w wątkach PR.
- Odbiór #230: #280 do uzupełnienia; #204: podlinkować rzeczywiste wyniki. Zasady rozliczenia w #86.

[Start](index.md) · [Bieżące zadania](16-propozycje-zadan-po-audycie.md) · [Dashboard](19-dashboard-projektu.md) · [Plan do 31 stycznia](23-plan-do-31-stycznia.md)
