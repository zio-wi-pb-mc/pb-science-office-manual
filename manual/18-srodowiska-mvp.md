# Środowiska i odbiór aplikacji

**Cel ZIO:** do **31 stycznia 2027 r.** aplikacja ma być **wdrożona, przetestowana i odebrana przez Dział Nauki**. Aktualne przydziały i zakresy: [Co robić teraz](16-propozycje-zadan-po-audycie.md).

**Stan zweryfikowany: 02.12.2026.** [PR #193](https://github.com/zio-wi-pb-mc/pb-science-office/pull/193) (Docker Demo), [PR #188](https://github.com/zio-wi-pb-mc/pb-science-office/pull/188) (procedura Shared Staging) i [PR #207](https://github.com/zio-wi-pb-mc/pb-science-office/pull/207) (bezpieczny seed kont) są scalone do `dev`.

## Co istnieje

| Środowisko | Sposób pracy | Aktualny status |
|---|---|---|
| **Local Dev** | Docker Compose, Django, PostgreSQL, lokalny kod | CI i testy aplikacji przechodzą |
| **Local Demo** | `compose.demo.yaml`, Gunicorn, `DEBUG=False`, migracje przy starcie | Dostęp F3/F4, CRUD, wyszukiwanie i podstawy finansów na dev cbb89a82; niezależny test #246 jeszcze nie zakończony |
| **Shared Staging** | Procedura w `docs/shared-staging.md` | Dokumentacja jest; brak potwierdzonego wdrożenia i odbioru na serwerze uczelni |
| **Docelowe wdrożenie** | Uzgodniona infrastruktura, użytkownicy, backup/restore | Wymaga ustalenia hostingu i dostępów przed styczniem |

## Local Dev

```bash
git clone https://github.com/zio-wi-pb-mc/pb-science-office.git
cd pb-science-office
git switch dev
cp .env.example .env
docker compose up --build
```

**Nie zostawiaj przykładowych haseł i kluczy w rzeczywistym wdrożeniu.** Ustaw bezpieczny `SECRET_KEY`, hasło PostgreSQL i zgodną konfigurację hostów.

## Docker Demo

```bash
GIT_SHA=$(git rev-parse --short HEAD) docker compose -f compose.yaml -f compose.demo.yaml up -d --build --wait
```

Używaj konfiguracji `APP_ENV=demo`, `DEBUG=False`. Seed kont działa wyłącznie w dozwolonym środowisku i wymaga `TEST_USER_PASSWORD` ustawionego poza repozytorium.

#269 jest na dev. W Demo wykonaj `seed_demo_projects`, następnie seed kont i przypisań według DOCKER.md. Odbiór #246 wykonaj teraz na aktualnym dev.

**Sprawdzaj pełny scenariusz:**

1. Health, readiness, wersja i migracje PostgreSQL.
2. Logowanie testowym użytkownikiem A.
3. Wykaz projektów → szczegóły → budżet i JSON.
4. Dostęp użytkownika B do projektu A przez bezpośrednie URL — odpowiedź odmowna.
5. Wylogowanie i powtórna próba wejścia.
6. F01: nowa fiszka, zapis do bazy, ponowny odczyt, odmowa cudzej fiszki.

Niezależna próba #269 potwierdziła jawny seed i rozłączne konta A/B. Nie zastępuje pełnego odbioru CRUD/F01 w #246. Obecne testy w [CI](https://github.com/zio-wi-pb-mc/pb-science-office/actions/runs/46867241625) potwierdzają budowę obrazu i podstawową dostępność, nie zastępują niezależnego odbioru punktów 3–6. Odbiór użytkowy: [#246](https://github.com/zio-wi-pb-mc/pb-science-office/issues/246), koordynacja [#217](https://github.com/zio-wi-pb-mc/pb-science-office/issues/217).

## Przygotowanie Shared Staging

C przygotowuje konfigurację w ramach #217 na podstawie `docs/shared-staging.md`. Administrator zaproponował VM z Ubuntu i reverse proxy. Preferujemy odrębny host testowy (np. nauka-test.pb.edu.pl); ostateczny adres, wersja systemu i dostęp do potwierdzenia. Podścieżka /test/ na produkcyjnym hoście nie izoluje originów. Sprawdzić TLS, static, cookies i przekierowania. Izolowana baza, dane syntetyczne, sekrety poza repozytorium, ograniczony SSH, backup i rollback. Przed udostępnieniem sprawdzić działanie widoków i uprawnień przy `DEBUG=False`; konfiguracja `APP_ENV=staging` wymaga osobnej weryfikacji. Lokalny test #246 na zintegrowanym dev przeprowadzić niezależnie od VM.

## Lokalna próba reverse proxy

[#266](https://github.com/zio-wi-pb-mc/pb-science-office/issues/266) — @kolyasiquez: sprawdzić reverse proxy i HTTPS na oddzielnym hoście, static, logowanie, przekierowania, cookies i CSRF. Nie czekać na VM; prace nad prefiksem /test/ wstrzymać do decyzji o adresie. Uzgodnić adresy ACS z #249; docelowa konfiguracja HTTPS z administratorem.

## Logowanie uczelniane

[#249](https://github.com/zio-wi-pb-mc/pb-science-office/issues/249): SAML2 z `login.pb.edu.pl`, metadane SP/IdP do uzgodnienia. Lokalne konta testowe na pierwsze Demo; role i przypisania pozostają w aplikacji. Nie udostępniamy studentom LDAP ani sekretów.

## Do wdrożenia i przekazania

Do **15 stycznia** aplikacja ma działać w uzgodnionym środowisku; **16–25 stycznia** pracownicy Działu Nauki testują procesy. Potrzebne są instrukcja instalacji od czystego klona, dostępne migracje, test backup/restore, bezpieczne konta i ścieżka rollbacku. [PR #228](https://github.com/zio-wi-pb-mc/pb-science-office/pull/228) wymienia wymagania C — teraz potrzebne są wykonanie i testy, nie drugi raport.

[Roadmapa](21-roadmap-3-tygodnie.md) · [Plan do 31 stycznia](23-plan-do-31-stycznia.md)
