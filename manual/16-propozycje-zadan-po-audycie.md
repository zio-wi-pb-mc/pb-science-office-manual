# Co robić teraz — 30 listopada

**Stan 30.11.2026:** `dev` = `aa93c8f8`, [CI PASS](https://github.com/zio-wi-pb-mc/pb-science-office/actions/runs/45660791018). Studenci zintegrowali [#235](https://github.com/zio-wi-pb-mc/pb-science-office/pull/235), [#237](https://github.com/zio-wi-pb-mc/pb-science-office/pull/237) i [#236](https://github.com/zio-wi-pb-mc/pb-science-office/pull/236). Niezależny odbiór Demo [#246](https://github.com/zio-wi-pb-mc/pb-science-office/issues/246) jeszcze trwa (brak raportu końcowego).

## Najbliższe dni i kolejny tydzień

| Zespół | Najbliższe dni | Następny etap |
|---|---|---|
| A | [#248](https://github.com/zio-wi-pb-mc/pb-science-office/pull/248) sprawdzić integrację z dev i peer review; następnie [#250](https://github.com/zio-wi-pb-mc/pb-science-office/pull/250) → [#251](https://github.com/zio-wi-pb-mc/pb-science-office/pull/251) → [#252](https://github.com/zio-wi-pb-mc/pb-science-office/pull/252) | Odbiór finansów i saldo, raporty [#215](https://github.com/zio-wi-pb-mc/pb-science-office/issues/215) |
| B | F02: [#261](https://github.com/zio-wi-pb-mc/pb-science-office/pull/261) → [#262](https://github.com/zio-wi-pb-mc/pb-science-office/pull/262) → [#263](https://github.com/zio-wi-pb-mc/pb-science-office/pull/263); #263 przenieść z main, ograniczyć diff | Testy #244/#245, odbiór obu formularzy |
| C | [#246](https://github.com/zio-wi-pb-mc/pb-science-office/issues/246) odbiór na dev; [#239](https://github.com/zio-wi-pb-mc/pb-science-office/pull/239) raport F01; [#230](https://github.com/zio-wi-pb-mc/pb-science-office/issues/230) niezależny backup/restore | Staging #217 po udostępnieniu VM; naprawa [#247](https://github.com/zio-wi-pb-mc/pb-science-office/pull/247) i wsparcie SAML2 |
| D | [#259](https://github.com/zio-wi-pb-mc/pb-science-office/pull/259) review adaptera, uzgodnić tożsamość w różnych latach | Próbny import zanonimizowanego dumpa poza repo; finanse po #248–252 |
| E | #240 ograniczyć do brakujących poprawek na dev; #120/#181 kontrakt ról | [#249](https://github.com/zio-wi-pb-mc/pb-science-office/issues/249) lokalny test SAML2 i metadane; uprawnienia operatora i finansów |
| F | #254 usunięcie fallbacku, [#257](https://github.com/zio-wi-pb-mc/pb-science-office/pull/257) konflikt/CI, #256 wydziały | Odbiór #221, wsparcie integracji A/D, poprawki po #246 |

Prace zależne przygotowujemy równolegle. Studenci scalają własne PR-y po review i zielonym CI. Wydanie do main wykonuje prowadzący.

## Pokaz i serwer testowy

Najpierw #246 na zintegrowanym dev: dwa konta, CRUD, F01 i kontrola dostępu. Staging i SAML2 rozwijamy równolegle. Proponowany adres `nauka.pb.edu.pl/test/`, dostępność VM do potwierdzenia. Pokaz na danych syntetycznych; dump legacy wyłącznie w izolowanym środowisku po sprawdzeniu anonimizacji.

## Wykonawcy i szczegóły

- A: @dperkowski #214, @mielonxd #215.
- B: @Camed #241, @karichil #242, @Hackeristi #243, @patrycjachocko #244, @Zapsiu #245.
- C: @Grinnazar #246, @wersosn #238, @Maciek-Sawicki #230, @Leucist #217/#233. #196 doctor odebrano i zamknięto.
- D: @TS40 #216/#259.
- E: @CzaroAmaro #173, @Emili-d #181, @michalborawski #249; wspólna macierz #120.
- F: @Pawelkoz201 #254, @lukaszbondar1 #255, @Patryk-Bura #221/#256.

Niestabilny test timestampów F01: #253. Kto może, niech podejmie poprawkę po uzgodnieniu z B.

[Start](index.md) · [Aktualne zadania](16-propozycje-zadan-po-audycie.md) · [Dashboard i leaderboard](19-dashboard-projektu.md) · [Roadmapa](21-roadmap-3-tygodnie.md) · [Środowiska](18-srodowiska-mvp.md) · [Plan do 31 stycznia](23-plan-do-31-stycznia.md)
