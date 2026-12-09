# ZIO — co robić teraz

**Cel: działający, odebrany system dla Działu Nauki do 31 stycznia 2027.**

**Stan 09.12.2026:** `dev` = `14af05c`, [CI PASS](https://github.com/zio-wi-pb-mc/pb-science-office/actions/runs/48176536586). #282 (filtr wydziału) na dev; #242/#244 zamknięte, #263 bez konfliktu i CI PASS. #280 poprawiony, CI PASS, bez konfliktu; nowy #284 (współbieżność edycji i planu), CI PASS. D: #259 po niezależnej próbie, #283 w review. F potwierdził lokalne Docker Demo 08.12. Kontrola VM 08.12: pusty katalog i brak rootless; nadal brak zgłoszenia uruchomienia stagingu.

## Wspólne testy — 16.12, środa, 12:00

**Wszystkie zespoły A–F razem na [serwerze testowym](https://nauka.pb.edu.pl/test/).** Do piątku 11.12 uruchomienie VM, następnie testy wszystkich grup do wtorku 15.12. Nie zaczynamy testowania dopiero na spotkaniu. [Plan testów i obowiązki zespołów](16-propozycje-zadan-po-audycie.md).

## Teraz najważniejsze

- C: **do 11.12 przygotować działające Demo na VM** (#217/#266), [instrukcja serwera](18-srodowiska-mvp.md). Vladislav i Mykola: uruchomienie Rootless Docker, repo i aplikacji; Nazar: niezależny odbiór #246 lokalnie, potem staging. W razie blokady od razu zgłosić konkretny błąd w #266. Pierwszy pokaz na danych syntetycznych, bez czekania na #247 i SAML2.
- A: odebrać zintegrowane finanse (#264/#214), sprawdzić kwoty i raporty. CSV listy projektów jest na dev (#274).
- B: #242/#244 zamknięte, 36/36 testów F02; #263 bez konfliktu, CI PASS, końcowy odbiór #245 i merge przez autorkę. D: #259 — drobna poprawka raportu po review F; #283 niezależna próba importu, integracja po #259.
- E/F: #270/#281 na dev; domknąć #181, role #120 i SAML2 #249. F: #282 na dev, zamknąć #276; Paweł ma gotowy lokalny scenariusz CRUD/odmowy. #284 — współbieżność, review A; #275 — archiwizacja do decyzji Działu Nauki.

F zgłosił gotowy scenariusz; A/B/E przygotowują własne krótkie próby. D przedstawia wyniki migracji i otwarte decyzje. [Zakres i sposób odbioru](16-propozycje-zadan-po-audycie.md).

**[Sprawdź swoje zadanie i plan pracy →](16-propozycje-zadan-po-audycie.md)**

[Dashboard i leaderboard](19-dashboard-projektu.md) · [Roadmapa](21-roadmap-3-tygodnie.md) · [Środowiska](18-srodowiska-mvp.md) · [Plan odbioru](23-plan-do-31-stycznia.md)

Po review i CI studenci scalają własne PR-y do dev. Nie czekajcie na cały moduł z rozpoczęciem testów i review.
