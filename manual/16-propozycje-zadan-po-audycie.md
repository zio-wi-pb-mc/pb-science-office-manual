# Co robić teraz — 7 grudnia

**Stan 07.12.2026:** `dev` = `9338bed8`, [CI PASS](https://github.com/zio-wi-pb-mc/pb-science-office/actions/runs/47677698559). Finanse #248–252, wydziały #273, panel przypisań #271 i CSV listy projektów #274 są zintegrowane. VM testowa jest udostępniona; aplikację trzeba jeszcze wdrożyć i odebrać (#217/#246).

## Najbliższe zajęcia i kolejny tydzień

| Zespół | Najbliższe zadania | Kolejny krok |
|---|---|---|
| A | Finanse #248–252 scalone. #264 niezależny odbiór na dev, #214 domknięcie kryteriów. | #215 raporty kwot; CSV listy projektów #274 na dev. |
| B | #261 scalony; [#262](https://github.com/zio-wi-pb-mc/pb-science-office/pull/262) poprawić model/migrację → [#268](https://github.com/zio-wi-pb-mc/pb-science-office/pull/268) oraz [#263](https://github.com/zio-wi-pb-mc/pb-science-office/pull/263) po modelu i formularzu. Testy [#245](https://github.com/zio-wi-pb-mc/pb-science-office/issues/245). | #253, odbiór obu formularzy, pomoc w UI i testach finansów po domknięciu F02. |
| C | VM dostępna: #217/#266 wdrożenie, #246 odbiór. #230 restore. | #233/#247 role DB; staging, wsparcie E/D. |
| D | [#259](https://github.com/zio-wi-pb-mc/pb-science-office/pull/259) i [#265](https://github.com/zio-wi-pb-mc/pb-science-office/issues/265) — zweryfikować rekordy wieloletnie; potwierdzenie mapowania wydziałów #273 na danych źródłowych. | Próbna migracja, raport zgodności, uzgodnić z A zakres finansów. |
| E | #173 zakończone; [#270](https://github.com/zio-wi-pb-mc/pb-science-office/pull/270) scenariusze, [#120](https://github.com/zio-wi-pb-mc/pb-science-office/issues/120) macierz ról. | [#249](https://github.com/zio-wi-pb-mc/pb-science-office/issues/249) lokalny SAML2 i metadane; weryfikacja uprawnień na dev. |
| F | #273 i #271 scalone. Wsparcie odbioru finansów, importer i uprawnienia. | Koordynacja integracji A/D/E, #213 i odbiór #246. |

Studenci samodzielnie scalają PR-y do dev po review i zielonym CI. Najpierw domykamy bieżące prace. Liderzy uzgadniają zależności i recenzentów w istniejących Issues; nowe zadania tylko w razie potrzeby.

## Zadania i wykonawcy

| Kto | Zadanie | Oczekiwany wynik |
|---|---|---|
| A — @dperkowski | [#214](https://github.com/zio-wi-pb-mc/pb-science-office/issues/214), PR #248–252 scalone | Domknąć odbiór #214, wesprzeć #264 i #215 |
| A — @Olinda-M | [#264](https://github.com/zio-wi-pb-mc/pb-science-office/issues/264) | Niezależny odbiór finansów, kwoty i uprawnienia na aktualnym dev |
| A — @mielonxd | [#215](https://github.com/zio-wi-pb-mc/pb-science-office/issues/215) | CSV listy projektów #274 scalony; raporty kwot na dev |
| B — @Camed | [#253](https://github.com/zio-wi-pb-mc/pb-science-office/issues/253) | Model F02 #241 zakończony; teraz poprawka testu F01 #253 |
| B — @karichil | [#242](https://github.com/zio-wi-pb-mc/pb-science-office/issues/242) | Formularz F02: usunąć rozbieżność due_date model/migracja 0002 |
| B — @Hackeristi | [#243](https://github.com/zio-wi-pb-mc/pb-science-office/issues/243) | Po #261/#262 pozostawić tylko widoki i szablony; zachować migrację 0002 |
| B — @patrycjachocko | [#244](https://github.com/zio-wi-pb-mc/pb-science-office/issues/244) | PR #268: testy po ujednoliceniu modelu i migracji #262, CI |
| B — @Zapsiu | [#245](https://github.com/zio-wi-pb-mc/pb-science-office/issues/245) | Testy widoków, CSRF, odmowy dostępu na gałęzi F02 |
| C — @Grinnazar | [#246](https://github.com/zio-wi-pb-mc/pb-science-office/issues/246) | Odbiór lokalny i staging: dwa konta, CRUD, F01 i smoke finansów; PASS/FAIL |
| C — @wersosn | #246 (review), #230/#265 | #239 scalony; wesprzeć niezależny odbiór stagingu i restore |
| C — @Maciek-Sawicki | [#230](https://github.com/zio-wi-pb-mc/pb-science-office/issues/230) | Niezależne potwierdzenie backup/restore na osobnej bazie |
| C — @kolyasiquez | [#266](https://github.com/zio-wi-pb-mc/pb-science-office/issues/266) | Uruchomienie na udostępnionej VM: prefiks /test/, HTTPS, cookies, static i CSRF |
| C — @Leucist | [#217](https://github.com/zio-wi-pb-mc/pb-science-office/issues/217), [#233](https://github.com/zio-wi-pb-mc/pb-science-office/issues/233) | Priorytet: wdrożenie na VM, koordynacja dostępu i #246; naprawa #247 równolegle |
| D — @TS40 | [#216](https://github.com/zio-wi-pb-mc/pb-science-office/issues/216), [PR #259](https://github.com/zio-wi-pb-mc/pb-science-office/pull/259) | Adapter ORM #259; klucz z rokiem potwierdzony przez F; sprawdzić przypadki źródłowe i wydzial.id_w (#256) |
| D — @Orangunio | [#265](https://github.com/zio-wi-pb-mc/pb-science-office/issues/265) | Niezależna kontrola migracji: liczby, lata, odrzucenia, sumy |
| E — @CzaroAmaro | [#120](https://github.com/zio-wi-pb-mc/pb-science-office/issues/120), testy #271 | #173 zakończone; szersze role i sprawdzenie nadania/odebrania dostępu na dev |
| E — @Emili-d | [#181](https://github.com/zio-wi-pb-mc/pb-science-office/issues/181), [#120](https://github.com/zio-wi-pb-mc/pb-science-office/issues/120) | PR #270: aktualizacja scenariuszy; z A uzgodnić testy odmów finansów |
| E — @michalborawski | [#249](https://github.com/zio-wi-pb-mc/pb-science-office/issues/249), [#120](https://github.com/zio-wi-pb-mc/pb-science-office/issues/120) | SAML2 lokalnie, metadane i kontrakt uprawnień |
| F — @Pawelkoz201 | [#213](https://github.com/zio-wi-pb-mc/pb-science-office/issues/213), wsparcie #246 | #254 zakończone; koordynacja integracji i kontraktów A/D/E |
| F — @lukaszbondar1 | #215, #214 (review) | #255 zakończone; wsparcie eksportu, review #250 i integracji finansów |
| F — @Patryk-Bura | [#221](https://github.com/zio-wi-pb-mc/pb-science-office/issues/221), [#256](https://github.com/zio-wi-pb-mc/pb-science-office/issues/256) |  #273 scalony; wsparcie #264/#259, sprawdzić kontrakt wydziałów w finansach i migracji |
| F — @NacomiTagiera | [#267](https://github.com/zio-wi-pb-mc/pb-science-office/issues/267) | #271 scalony; wesprzeć #246/#120 w odbiorze przypisań i odmów |

Po zakończeniu bieżącego zadania zgłoś liderowi gotowość do review lub pomocy przy następnym. Nie otwieraj konkurencyjnego rozwiązania. Rozmiary zadań i punkty zgodnie z [#86](https://github.com/zio-wi-pb-mc/pb-science-office/issues/86).

## Wsparcie i zaległe odbiory

- C w pierwszej kolejności uruchamia VM i odbiera staging (#217/#266/#246); wspiera D i E po uruchomieniu.
- Po F02 B pomaga A w testach i UX bez przepisywania działającego UI.
- Recenzje zaległych prac: #224, #229, #228, #185, #225, #226. #272 rozliczone. Konkretni recenzenci wskazani w wątkach PR.
- Odbiór #230 i #204: podlinkować rzeczywiste wyniki. Zasady rozliczenia w #86.

[Start](index.md) · [Bieżące zadania](16-propozycje-zadan-po-audycie.md) · [Dashboard](19-dashboard-projektu.md) · [Plan do 31 stycznia](23-plan-do-31-stycznia.md)
