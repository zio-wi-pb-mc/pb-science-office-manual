# ZIO — co robić teraz

**Cel: działający, odebrany system dla Działu Nauki do 31 stycznia 2027.**

**Stan 07.12.2026:** `dev` = `9338bed8`, [CI PASS](https://github.com/zio-wi-pb-mc/pb-science-office/actions/runs/47677698559). Finanse #248–252, wydziały #273, panel przypisań #271 i CSV listy projektów #274 są zintegrowane. VM testowa, Docker i katalog projektu są przygotowane; aplikację trzeba jeszcze wdrożyć i odebrać (#217/#246).

## Teraz najważniejsze

- C: uruchomić aplikację na VM (#217/#266), [instrukcja serwera](18-srodowiska-mvp.md). Hasło mają przede wszystkim liderzy i osoby wyznaczone do wdrożenia. Nazar: niezależny odbiór #246, lokalnie i na serwerze. Pierwsze Demo na danych syntetycznych.
- A: odebrać zintegrowane finanse (#264/#214), sprawdzić kwoty i raporty. CSV listy projektów jest na dev (#274).
- B: #262 ma już spójną migrację i CI PASS; końcowe peer review, następnie #263/#268 i testy #245. D: #259 poprawiony, CI PASS; niezależna próba #265 na odrębnej bazie.
- E/F: scenariusze #270, role #120 i SAML2 #249. Panel przypisań #271 jest na dev; integrację uczelnianego logowania uzgodnić przed użyciem kont rzeczywistych.

**[Sprawdź swoje zadanie i plan pracy →](16-propozycje-zadan-po-audycie.md)**

[Dashboard i leaderboard](19-dashboard-projektu.md) · [Roadmapa](21-roadmap-3-tygodnie.md) · [Środowiska](18-srodowiska-mvp.md) · [Plan odbioru](23-plan-do-31-stycznia.md)

Po review i CI studenci scalają własne PR-y do dev. Nie czekajcie na cały moduł z rozpoczęciem testów i review.
