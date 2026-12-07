# Środowiska i odbiór aplikacji

**Cel ZIO:** do **31 stycznia 2027 r.** aplikacja ma być **wdrożona, przetestowana i odebrana przez Dział Nauki**. Aktualne przydziały i zakresy: [Co robić teraz](16-propozycje-zadan-po-audycie.md).

**Stan zweryfikowany: 07.12.2026.** [PR #193](https://github.com/zio-wi-pb-mc/pb-science-office/pull/193) (Docker Demo), [PR #188](https://github.com/zio-wi-pb-mc/pb-science-office/pull/188) (procedura Shared Staging) i [PR #207](https://github.com/zio-wi-pb-mc/pb-science-office/pull/207) (bezpieczny seed kont) są scalone do `dev`.

## Co istnieje

| Środowisko | Sposób pracy | Aktualny status |
|---|---|---|
| **Local Dev** | Docker Compose, Django, PostgreSQL, lokalny kod | CI i testy aplikacji przechodzą |
| **Local Demo** | `compose.demo.yaml`, Gunicorn, `DEBUG=False`, migracje przy starcie | Projekty, CRUD, wyszukiwanie, finanse i CSV na dev 9338bed8; #246 do odbioru |
| **Shared Staging** | Procedura w `docs/shared-staging.md` | VM i HTTPS udostępnione; instalacja aplikacji i odbiór przed nami |
| **Docelowe wdrożenie** | Uzgodniona infrastruktura, użytkownicy, backup/restore | Wymaga odbioru bezpieczeństwa i uzgodnienia dostępu produkcyjnego |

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

Niezależna próba #269 potwierdziła jawny seed i rozłączne konta A/B. Nie zastępuje pełnego odbioru CRUD/F01 w #246. Obecne testy w [CI](https://github.com/zio-wi-pb-mc/pb-science-office/actions/runs/47677698559) potwierdzają budowę obrazu i podstawową dostępność, nie zastępują niezależnego odbioru punktów 3–6. Odbiór użytkowy: [#246](https://github.com/zio-wi-pb-mc/pb-science-office/issues/246), koordynacja [#217](https://github.com/zio-wi-pb-mc/pb-science-office/issues/217).

## Shared Staging — VM udostępniona 07.12

Zespół C: #217/#266. Prowadzący przekazuje dostęp osobom wdrażającym. Pozostali testują przez przeglądarkę. Nie publikujemy danych logowania.

1. Sprawdzić VM, Docker/Compose i uzgodnić port backendu oraz obsługę prefiksu /test/ z administratorem.
2. Wdrożyć znany SHA dev według docs/shared-staging.md, DEBUG=False, odrębna baza i wyłącznie dane syntetyczne. Sekrety poza GitHubem, bez publicznych portów bazy/backendu.
3. Sprawdzić HTTPS, prefiks, static, cookies, CSRF, przekierowania i health; nie zmieniać starej aplikacji ani uczelnianego proxy bez uzgodnienia.
4. #246: niezależny odbiór na stagingu i GO/NO-GO do pokazu. Zabezpieczyć backup/restore i rollback.

Podścieżka /test/ nie zapewnia izolacji originów przeglądarki. Do czasu odbioru bezpieczeństwa i uzgodnienia izolacji z administratorem tylko konta testowe, bez logowania uczelnianego i danych rzeczywistych.

## Logowanie uczelniane

[#249](https://github.com/zio-wi-pb-mc/pb-science-office/issues/249): SAML2 z `login.pb.edu.pl`, metadane SP/IdP do uzgodnienia. Lokalne konta testowe na pierwsze Demo; role i przypisania pozostają w aplikacji. Nie udostępniamy studentom LDAP ani sekretów.

## Do wdrożenia i przekazania

Do **15 stycznia** aplikacja ma działać w uzgodnionym środowisku; **16–25 stycznia** pracownicy Działu Nauki testują procesy. Potrzebne są instrukcja instalacji od czystego klona, dostępne migracje, test backup/restore, bezpieczne konta i ścieżka rollbacku. [PR #228](https://github.com/zio-wi-pb-mc/pb-science-office/pull/228) wymienia wymagania C — teraz potrzebne są wykonanie i testy, nie drugi raport.

[Roadmapa](21-roadmap-3-tygodnie.md) · [Plan do 31 stycznia](23-plan-do-31-stycznia.md)
