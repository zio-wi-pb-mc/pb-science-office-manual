# ZIO — co robić teraz

**Cel: działający, odebrany system dla Działu Nauki do 31 stycznia 2027.**

**Stan 08.12.2026:** `dev` = `a039c8d`, [CI PASS](https://github.com/zio-wi-pb-mc/pb-science-office/actions/runs/48128729294). Na dev: finanse #248–252, wydziały #273, przypisania #271, CSV #274, formularz i testy F02 #262/#268 oraz scenariusze i test cofnięcia dostępu #270/#281. VM, Docker i katalog projektu gotowe; wdrożenie i odbiór #217/#246 nadal niepotwierdzone.

## Teraz najważniejsze

- C: uruchomić VM (#217/#266), [instrukcja serwera](18-srodowiska-mvp.md). Nazar: pierwszy wynik #246 lokalnie, potem staging. #247 CI PASS, konflikt; #280 raport restore do uzupełnienia. Pierwsze Demo na danych syntetycznych.
- A: odebrać zintegrowane finanse (#264/#214), sprawdzić kwoty i raporty. CSV listy projektów jest na dev (#274).
- B: #262/#268 na dev; #263 rozwiązać konflikt, odbiór widoków #245. Zamknąć #242/#244 po potwierdzeniu. D: #259 CI PASS, niezależna próba #265 na odrębnej bazie.
- E/F: #270/#281 na dev; role #120 i SAML2 #249. F: filtr wydziału #282/#276 — peer review i merge przez autora.

**[Sprawdź swoje zadanie i plan pracy →](16-propozycje-zadan-po-audycie.md)**

[Dashboard i leaderboard](19-dashboard-projektu.md) · [Roadmapa](21-roadmap-3-tygodnie.md) · [Środowiska](18-srodowiska-mvp.md) · [Plan odbioru](23-plan-do-31-stycznia.md)

Po review i CI studenci scalają własne PR-y do dev. Nie czekajcie na cały moduł z rozpoczęciem testów i review.
