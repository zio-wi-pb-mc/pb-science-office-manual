# Co robić teraz — 9 grudnia

**Stan 09.12.2026:** `dev` = `14af05c`, [CI PASS](https://github.com/zio-wi-pb-mc/pb-science-office/actions/runs/48176536586). #282 (filtr wydziału) na dev; #242/#244 zamknięte, #263 bez konfliktu i CI PASS. #280 poprawiony, CI PASS, bez konfliktu; nowy #284 (współbieżność edycji i planu), CI PASS. D: #259 po niezależnej próbie, #283 w review. F potwierdził lokalne Docker Demo 08.12. Kontrola VM 08.12: pusty katalog i brak rootless; nadal brak zgłoszenia uruchomienia stagingu.

## Środa 16 grudnia, godz. 12:00 — wspólne testy A–F

Wszystkie zespoły spotykają się na wspólnych testach aplikacji na [serwerze testowym](https://nauka.pb.edu.pl/test/). To odbiór integracyjny studentów, nie pierwsze uruchomienie ani formalny odbiór Działu Nauki. Każdy student wcześniej testuje aplikację przez przeglądarkę.

| Termin | Oczekiwany rezultat |
|---|---|
| Do piątku 11.12 | C z F uruchamia jedną wersję na VM, potwierdza SHA i sprawność, przygotowuje odrębne konta testowe i przypisania. Dostęp przekazuje prywatnie. |
| 11–15.12 | Wszystkie grupy testują własne i co najmniej jedno cudze rozwiązanie na wspólnej wersji, zgłaszają błędy na bieżąco i powtarzają próby po poprawkach. |
| Wtorek 15.12 | C/F uzgadniają końcowe SHA, wykonują smoke i kopię zapasową, zapisują wyniki. Od tego momentu zmiany wersji tylko w uzgodnieniu z C/F, z ponownym smoke. |
| Środa 16.12, 12:00 | Wspólny test A–F na serwerze, potwierdzenie scenariuszy, lista błędów blokujących i decyzja o gotowości do pierwszego pokazu. |

Terminy przygotowawcze są celami roboczymi. Jeśli wdrożenie jest zablokowane, zgłoś konkretny błąd natychmiast w #266 i testuj lokalnie do usunięcia blokady. Lokalny PASS nie zastępuje testu na serwerze.

## Bieżące prace do 16.12

| Zespół | Najbliższe zadania | Kolejny krok |
|---|---|---|
| A | Finanse #248–252 scalone. #264 niezależny odbiór na dev, #214 domknięcie kryteriów. | #215 raporty kwot; CSV listy projektów #274 na dev. |
| B | #242/#244 zamknięte; #263 bez konfliktu, CI PASS, końcowy odbiór #245. | #253, odbiór obu formularzy, pomoc w UI i testach finansów po domknięciu F02. |
| C | **P0: działające Demo na VM do 11.12**, #217/#266, #246 odbiór. Instrukcja: [Środowiska](18-srodowiska-mvp.md). | #280 poprawiony, końcowe review Macieja; #247 CI PASS — konflikt i próba aktualizacji istniejącej bazy. |
| D | #259 poprawiona reguła roku, CI PASS; #265 niezależny odbiór, zweryfikować źródłowe mapowanie wydziałów. | Próbna migracja na osobnej bazie; uzgodnić z A trwały import finansów. |
| E | #270/#281 scalone; zamknąć #181 po odbiorze. #120 macierz ról. | #249 lokalny SAML2 i metadane; testy uprawnień na dev. |
| F | #282 scalony po poprawce BigAutoField i peer review; zamknąć #276. Paweł: lokalne Demo PASS; #284 nowe, CI PASS, review A. #275 do decyzji biznesowej. | Koordynacja integracji A/D/E, #213 i odbiór #246. |

Studenci samodzielnie scalają PR-y do dev po review i zielonym CI. Najpierw domykamy bieżące prace. Liderzy uzgadniają zależności i recenzentów w istniejących Issues; nowe zadania tylko w razie potrzeby.

## Scenariusze testowe na wspólnej VM

| Zespół | Co sprawdza przed spotkaniem | Kto powtarza niezależnie |
|---|---|---|
| A | #264/#214: plan, rezerwacja, wydatek/rozliczenie, storno, saldo i narzuty; oczekiwane kwoty zapisane przed próbą | B oraz F |
| B | #245/#253: F01 i F02 (po scaleniu #263), poprawny/błędny POST, ponowny odczyt, CSRF, odmowa cudzych wniosków | E |
| C | #266/#246: HTTPS, static, readiness, wersja, konta i przypisania; backup/restore na osobnej bazie, smoke wszystkich modułów | F oraz Nazar niezależnie od wdrażających |
| D | #259/#283/#265: syntetyczny przykład importu na osobnej uzgodnionej bazie, zgodność liczników, drugi import bez duplikatów, jawne odrzucenia | F; A weryfikuje sumy i znaczenie finansowe |
| E | #120/#267/#281: dwa konta, role, cofnięcie przypisania w tej samej sesji, odmowa HTML/JSON/CSV/finansów i formularzy | B oraz F |
| F | #213/#276/#277: CRUD, filtr wydziału, paginacja, CSV; współbieżność edycji i planu po integracji #284; koordynacja smoke | A i D |

**Każdy student:** co najmniej jedna próba w swoim obszarze i jedna w innym, na odrębnych syntetycznych kontach/projektach uzgodnionych z C. Nie zmieniajcie wspólnych przypisań ani danych innych zespołów, chyba że jest to uzgodniony scenariusz bezpieczeństwa. Testy backup/restore, migracji i współbieżności wymagające ingerencji w bazę prowadźcie na odrębnej instancji/bazie; zwykła równoległa praca użytkowników na stagingu jest oczekiwana. Nie wykonujcie testów obciążeniowych ani niszczących bez uzgodnienia z C.

Wyniki zapisujcie krótko w istniejących Issues (koordynacja [#217](https://github.com/zio-wi-pb-mc/pb-science-office/issues/217), odbiór [#246](https://github.com/zio-wi-pb-mc/pb-science-office/issues/246)). Zgłoszenie błędu: SHA, scenariusz i rola testowa, kroki, oczekiwany wynik, rzeczywisty wynik, PASS/FAIL i ewentualny link do naprawy. Bez haseł, tokenów i danych rzeczywistych. Priorytet mają błędy bezpieczeństwa, utrata/spójność danych i blokady głównych procesów. Na spotkaniu sprawdzimy również przejście między modułami, a nie sześć odrębnych prezentacji.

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
| C — @wersosn | #279 / PR #280, #246/#265 | Raport #280 poprawiony, CI PASS, bez konfliktu; końcowe review, potem niezależny odbiór stagingu i wsparcie D |
| C — @Maciek-Sawicki | [#230](https://github.com/zio-wi-pb-mc/pb-science-office/issues/230) | Końcowe review #280 i odbiór #230; po zmianach #247 ponowić próbę na osobnej bazie |
| C — @kolyasiquez | [#266](https://github.com/zio-wi-pb-mc/pb-science-office/issues/266) | Rootless Docker na VM, wspólne uruchomienie z Vladislavem, prefiks /test/, HTTPS, cookies, static i CSRF; wynik w #266 |
| C — @Leucist | [#217](https://github.com/zio-wi-pb-mc/pb-science-office/issues/217), [#233](https://github.com/zio-wi-pb-mc/pb-science-office/issues/233) | Priorytet: działające Demo na VM do 11.12, konta i plan wspólnej próby, koordynacja #266/#246; #247 ma już CI PASS; rozwiązać konflikt i sprawdzić przejście ze starej bazy |
| D — @TS40 | [#216](https://github.com/zio-wi-pb-mc/pb-science-office/issues/216), [PR #259](https://github.com/zio-wi-pb-mc/pb-science-office/pull/259) | #259: test F potwierdza idempotencję, rollback i sumy; poprawić etykietę licznika i test, następnie peer review i merge |
| D — @Orangunio | [#265](https://github.com/zio-wi-pb-mc/pb-science-office/issues/265) | #283: raport próbnego importu; po #259 ponowić próbę, dopiąć izolację bazy i kontrolę parsera |
| E — @CzaroAmaro | [#120](https://github.com/zio-wi-pb-mc/pb-science-office/issues/120), testy #271 | #173 zakończone, #281 na dev; szersze role, odbiór #181 i przypisań |
| E — @Emili-d | [#181](https://github.com/zio-wi-pb-mc/pb-science-office/issues/181), [#120](https://github.com/zio-wi-pb-mc/pb-science-office/issues/120) | #270 scalony; podlinkować końcowy odbiór i zamknąć #181, wesprzeć #120 |
| E — @michalborawski | [#249](https://github.com/zio-wi-pb-mc/pb-science-office/issues/249), [#120](https://github.com/zio-wi-pb-mc/pb-science-office/issues/120) | SAML2 lokalnie, metadane i kontrakt uprawnień |
| F — @Pawelkoz201 | [#213](https://github.com/zio-wi-pb-mc/pb-science-office/issues/213), wsparcie #246 | #254 zakończone; lokalne Demo PASS zgłoszone w #217; #275 archiwizacja do uzgodnienia z DN, wsparcie #259 |
| F — @lukaszbondar1 | #276 / PR #282, #215 | #282 scalony po peer review; zamknąć #276 (M zatwierdzone), wesprzeć raporty #215 |
| F — @Patryk-Bura | [#277](https://github.com/zio-wi-pb-mc/pb-science-office/issues/277), [PR #284](https://github.com/zio-wi-pb-mc/pb-science-office/pull/284) | #284/#277: współbieżność, CI PASS, review Daniela, merge przez autora; wsparcie #264/#259 |
| F — @NacomiTagiera | [#267](https://github.com/zio-wi-pb-mc/pb-science-office/issues/267) | #271 scalony; wesprzeć #246/#120 w odbiorze przypisań i odmów |

Po zakończeniu bieżącego zadania zgłoś liderowi gotowość do review lub pomocy przy następnym. Nie otwieraj konkurencyjnego rozwiązania. Rozmiary zadań i punkty zgodnie z [#86](https://github.com/zio-wi-pb-mc/pb-science-office/issues/86).

## Wsparcie i zaległe odbiory

- C z F w pierwszej kolejności uruchamia VM do 11.12; koordynuje konta, smoke i wspólne testy (#217/#266/#246); wspiera D i E.
- Po F02 B pomaga A w testach i UX bez przepisywania działającego UI.
- Recenzje zaległych prac: #224, #229, #228, #185, #225, #226. #272 rozliczone. Konkretni recenzenci wskazani w wątkach PR.
- Odbiór #230: #280 poprawiony, końcowe review; #204: podlinkować rzeczywiste wyniki. Zasady rozliczenia w #86.

[Start](index.md) · [Bieżące zadania](16-propozycje-zadan-po-audycie.md) · [Dashboard](19-dashboard-projektu.md) · [Plan do 31 stycznia](23-plan-do-31-stycznia.md)
