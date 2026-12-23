# Środowiska i odbiór aplikacji

**Cel ZIO:** do **31 stycznia 2027 r.** aplikacja ma być **wdrożona, przetestowana i odebrana przez Dział Nauki**. Aktualne przydziały i zakresy: [Co robić teraz](16-propozycje-zadan-po-audycie.md).

**Stan 23.12.2026:** dev `5efc5a9`, [CI PASS](https://github.com/zio-wi-pb-mc/pb-science-office/actions/runs/51199014727). [Studenckie /test/](https://nauka.pb.edu.pl/test/) uruchomiono 18.12 na syntetycznej bazie (zgłoszony SHA `d008a8e`, smoke PASS, [#266](https://github.com/zio-wi-pb-mc/pb-science-office/issues/266)); [PR #286](https://github.com/zio-wi-pb-mc/pb-science-office/pull/286) scalony 20.12. [Instancja prowadzącego /test/mc/](https://nauka.pb.edu.pl/test/mc/) pozostaje odrębna. Niezależny odbiór [#246](https://github.com/zio-wi-pb-mc/pb-science-office/issues/246) na /test/ i aktualnym SHA nadal otwarty.

## Co istnieje

| Środowisko | Sposób pracy | Aktualny status |
|---|---|---|
| **Local Dev** | Docker Compose, Django, PostgreSQL, lokalny kod | CI i testy aplikacji przechodzą |
| **Local Demo** | `compose.demo.yaml`, Gunicorn, `DEBUG=False`, migracje przy starcie | Lokalny odbiór #293 na 46282d1: GO; aktualny dev 5efc5a9, CI PASS |
| **Shared Staging** | Procedura w `docs/shared-staging.md` | /test/ wdrożony według raportu #266; niezależny odbiór #246 otwarty; /test/mc/ odrębne |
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

Niezależny lokalny raport [#293](https://github.com/zio-wi-pb-mc/pb-science-office/pull/293): 27/27 prób HTTP, 6 referencyjnych przypadków budżetu, zapis planu i wydatku, F01, 4 sesje/120 żądań bez mieszania i backup/restore. Raport dotyczy `46282d1`; nie zastępuje testu na serwerze. F02 nadal czeka na #263. Odbiór [#246](https://github.com/zio-wi-pb-mc/pb-science-office/issues/246), koordynacja [#217](https://github.com/zio-wi-pb-mc/pb-science-office/issues/217).

## Shared Staging — serwer testowy uczelni

16.12 testy prowadzono na /test/mc/. 18.12 C uruchomił odrębny /test/ (zgłoszony SHA `d008a8e`, lokalne i publiczne readiness/version, statyka, logowanie i izolacja A/B PASS w raporcie #266/#286). Odbiór #246 na serwerze pozostaje otwarty; nie jest to potwierdzenie bieżącej dostępności ani odbiór produkcyjny.

| Parametr | Wartość |
|---|---|
| Adres WWW | [https://nauka.pb.edu.pl/test/](https://nauka.pb.edu.pl/test/) |
| Host SSH | `nauka.pb.edu.pl` |
| Port SSH | `2` |
| System | Ubuntu 26.04.1 LTS |
| RAM / swap | 3,3 GiB / 2 GiB |
| Dysk | ok. 48 GB wolnego miejsca w momencie przygotowania |
| Katalog projektu | `/opt/pb-science-office` |
| Docker | Rootless Docker uruchomiony wg raportu C |

Hasło otrzymali przede wszystkim liderzy zespołów A–F i wyznaczeni wykonawcy. Login i hasło przekazuje prowadzący prywatnie (USOS). Szczegóły połączenia dla członków projektu: [#217](https://github.com/zio-wi-pb-mc/pb-science-office/issues/217). Nie publikujcie haseł ani nie przekazujcie ich innym bez uzgodnienia z prowadzącym. Nie zmieniajcie samodzielnie hasła wspólnego konta. Prowadzący ma sudo; jeżeli potrzebne są dodatkowe pakiety lub zmiany systemowe, zgłoście je.

### Pierwsze uruchomienie Rootless Docker

Po zalogowaniu na konto wdrożeniowe (bez sudo):

```bash
/usr/share/docker.io/contrib/dockerd-rootless-setuptool.sh install
systemctl --user status docker --no-pager
docker info
docker compose version
cd /opt/pb-science-office
```

Użyjcie ustawień kontekstu i zmiennych podanych przez instalator. W `docker info` potwierdźcie tryb rootless. Jeśli polecenie lub usługa nie działa, przekażcie konkretny błąd prowadzącemu; nie przełączajcie się na systemowego Dockera i nie zmieniajcie zabezpieczeń systemowych.

### Dwie niezależne instancje

`/test/` — środowisko studenckie, wdrożenia przez C po uzgodnieniu z F; `/test/mc/` — środowisko odbioru prowadzącego. Obie instancje mogą działać jednocześnie, ale potrzebują osobnych backendów, projektów Compose, wolumenów, baz, sekretów, nazw i ścieżek cookies. Routing na 18081 jest już przygotowany; C raportował lokalny i publiczny health/version w #266; kolejne wdrożenia raportować w #246. Testujemy oba adresy, odrębne sesje, CSRF, statykę i brak ingerencji między instancjami. Wspólny origin nie stanowi granicy bezpieczeństwa: tylko dane syntetyczne, bez kont produkcyjnych.

## Zespol C — uruchomienie /test/ krok po kroku

**Aktualizacja 21.12:** #286 scalony, #266 zamknięte. Poniższe kroki są instrukcją odtworzenia/utrzymania działającego środowiska; nie wykonuj ponownie pierwszej instalacji ani seed na istniejącej bazie.

**Wykonawcy:** @Leucist i @kolyasiquez — wdrożenie; @Grinnazar — niezależny odbiór; @wersosn i @Maciek-Sawicki — backup/restore. Koordynacja w [#266](https://github.com/zio-wi-pb-mc/pb-science-office/issues/266), odbiór [#246](https://github.com/zio-wi-pb-mc/pb-science-office/issues/246).

### 1. Przygotowanie

- Zalogować się na przekazane konto wdrożeniowe, nie na konto prowadzącego. Repo: `/opt/pb-science-office`. Potwierdzić Rootless Docker; instrukcja wyżej. Sprawdzić dostępne RAM/dysk oraz zajęte porty (`free -h`, `df -h`, `ss -ltn`). VM jest współdzielona; nie zatrzymywać innych usług.
- Port **18081**, bind `127.0.0.1` — routing przygotowany przez prowadzącego; sprawdzić dostępność przed startem. **18082 należy do /test/mc/**. Nie zmieniać reverse proxy samodzielnie.
- Zatwierdzony SHA z zielonym CI. #286 dostarcza `compose.staging.yaml`; PR jest scalony do dev; wybierz uzgodniony SHA po zielonym CI. Nie wdrażać nieokreślonej mieszanki zmian.

```bash
cd /opt/pb-science-office
git status --short
git fetch origin
git rev-parse HEAD
docker info
docker compose version
ss -ltn
```

Na czystej gałęzi dev po merge #286: `git switch dev && git pull --ff-only`. Jeśli katalog zawiera lokalne zmiany, uzgodnić aktualizację, nie robić reset --hard.

### 2. Konfiguracja Demo

Utworzyć `.env` tylko przy pierwszym wdrożeniu (np. `install -m 600 .env.example .env`); istniejący plik zachować. Ustawić wartości:

| Parametr | Wartość |
|---|---|
| DEMO_HOST_PORT | 18081 |
| DEMO_BIND_IP | 127.0.0.1 |
| DEMO_PUBLIC_HOST | nauka.pb.edu.pl |
| DEMO_DB_NAME | pb_science_office_demo (własna baza) |
| DEMO_DB_USER | pb_demo |
| DEMO_DB_PASSWORD i DEMO_SECRET_KEY | osobne losowe sekrety, np. openssl rand -hex 32 |
| APP_VERSION | student-demo |

Compose #286 ustawia `APP_ENV=demo`, `DEBUG=False`, `DEMO_URL_PREFIX=/test` oraz flagi demo. Nie zmieniać na APP_ENV=staging bez dostosowania gate/seed. Osobny projekt Compose `pb-science-office-staging`, osobny wolumen i cookies `pb_science_demo_session` / `pb_science_demo_csrf` ze ścieżką /test/. DB nie publikuje portu hosta. Nie pokazywać pliku .env.

### 3. Budowa, migracje i start

Na zaakceptowanym commicie z compose.staging.yaml:

```bash
cd /opt/pb-science-office
export COMPOSE_FILE=compose.staging.yaml
export GIT_SHA=$(git rev-parse HEAD)
(
  set -e
  docker compose config --quiet
  docker compose build django
  docker compose up -d --wait --wait-timeout 120 db
  docker compose run --rm --no-deps django python manage.py check
  docker compose run --rm --no-deps django python manage.py migrate --noinput
)
```

**Tylko nowa syntetyczna baza:** zasiej projekty i konta; nie ponawiaj seed na istniejącej bazie bez uzgodnienia, ponieważ zmienia hasła/przypisania.

```bash
(
  set -e
  docker compose run --rm --no-deps django python manage.py seed_demo_projects
  read -rsp 'Silne haslo kont demo: ' TEST_USER_PASSWORD
  printf '\n'
  export TEST_USER_PASSWORD
  docker compose run --rm --no-deps -e TEST_USER_PASSWORD django \
    python manage.py seed_test_users --project-assignments --project-operators
)
```

```bash
docker compose up -d --no-deps --wait --wait-timeout 120 django
docker compose ps
docker compose exec -T django python manage.py migrate --check
curl -fsS -H 'Host: nauka.pb.edu.pl' http://127.0.0.1:18081/health/ready/
curl -fsS -H 'Host: nauka.pb.edu.pl' http://127.0.0.1:18081/version/
```

Jeśli uzgodniono inny port, zmienić go w poleceniach. Konta dodatkowe i zakresy uprawnień E/F przygotowują z C; seed nie gwarantuje docelowych praw dziekana/rektora. Hasła prywatnie, nie na GitHubie.

### 4. Odbiór przez gotowe proxy

Po lokalnym PASS zgłosić w #266: SHA, port, status usług, health/version. Routing Nginx na port 18081 został już przygotowany (test konfiguracji i reload OK). Apache usuwa /test/ przed przekazaniem; /mc/ pozostaje na 18082. Nie trzeba czekać na prowadzącego. Dopóki backend studencki nie działa, /test/ może zwracać 502. Po uruchomieniu potwierdzić publiczny dostęp.

```bash
curl -fsS https://nauka.pb.edu.pl/test/health/ready/
curl -fsS https://nauka.pb.edu.pl/test/version/
curl -fsS https://nauka.pb.edu.pl/test/mc/health/ready/
curl -fsS https://nauka.pb.edu.pl/test/mc/version/
```

W przeglądarce: logowanie/wylogowanie, lista i szczegóły, odmowa dostępu, formularz POST/CSRF, statyka, menu, osobne sesje na obu adresach. Potwierdzić, że /test/mc/ nie zmieniło wersji ani danych. C zgłasza PASS/FAIL/BLOCKED, F lub inna grupa niezależnie powtarza #246. Przy aktualizacji zachować backup, poprzedni obraz i SHA; nie używać down -v. Nie wykonywać nieuzgodnionych testów obciążeniowych.

## Docelowa baza PostgreSQL — zadanie C/D

[#306](https://github.com/zio-wi-pb-mc/pb-science-office/issues/306): odrębna baza docelowa (proponowana nazwa `pb_science_office_prod`), osobny wolumen/instancja, lokalizacja i zasoby uzgodnione z prowadzącym. Nie podłączamy jej do żadnego /test/. C przygotowuje odtwarzalne uruchomienie pustej bazy, migracje, oddzielną rolę migracyjną i ograniczoną rolę aplikacji (#247/#290), brak publicznego portu, sekrety poza repo. D na osobnej bazie próbnej sprawdza import/reimport, spójność kluczy i sekwencji, odrzucenia; A uzgadnia sumy finansowe, E role. C potwierdza backup/restore i rollback (#230/#280). Po akceptacji miejsca i konfiguracji zakładamy pustą bazę docelową. Rzeczywiste dane, konta uczelniane i podłączenie produkcji dopiero po odrębnej zgodzie prowadzącego i administratora. Nie używać seed_demo_projects ani seed_test_users na bazie produkcyjnej.

### Wdrożenie i odbiór

1. @Leucist i @kolyasiquez koordynują wspólną instalację w #217/#266. Nie uruchamiajcie konkurencyjnych instancji bez uzgodnienia. Sklonujcie prywatne repo z bezpiecznym dostępem (nie zapisujcie osobistych tokenów ani kluczy w miejscu współdzielonym).
2. Użyjcie uzgodnionego portu 18081 i prefiksu /test/; routing jest już gotowy. Port SSH nie jest portem aplikacji. Wdrożenie na znanym SHA dev, zgodnie z docs/shared-staging.md, DEBUG=False, odrębna baza, syntetyczny seed. Bez publikowania portu PostgreSQL na zewnątrz.
3. Sprawdźcie HTTPS, static, formularze i CSRF, odrębne nazwy cookies, przekierowania, health i wersję. Nie zmieniajcie starej aplikacji ani uczelnianego proxy bez uzgodnienia.
4. #246: niezależny odbiór na serwerze, zapis SHA i PASS/FAIL, GO/NO-GO do pokazu. Backup/restore i rollback.

### Retest po 16.12

- /test/mc/: konto testowe, syntetyczny projekt, czas i wersja, PASS/FAIL/BLOCKED. Sprawdź listę, szczegóły, zapis i odmowę cudzych zasobów. Retest #296 i #299.
- /test/: powtórzyć niezależnie health/readiness, SHA, static, formularz POST/CSRF i przekierowania. Zapis wyniku w #246.
- Nie resetować danych wspólnego środowiska; backup/restore i import na osobnej bazie. Bez haseł, tokenów i całych plików .env. Bez ingerencji w instancję drugiego zespołu.

### Dane testowe

Pierwszy pokaz na danych syntetycznych. Zespół D może wykorzystać udostępnioną zanonimizowaną kopię danych historycznych do prób migracji w odrębnej, niepublicznej bazie po sprawdzeniu anonimowości i uzgodnieniu z prowadzącym. Nie publikować dumpa ani pojedynczych rekordów na GitHubie. Podścieżka /test/ nie zapewnia izolacji originów przeglądarki; przed użyciem kont uczelnianych lub innych danych wymagany jest odbiór bezpieczeństwa i uzgodnienie z administratorem.

## Backup/restore i role bazy

#280/#279: raport scalony 21.12 (PASS z uwagami, odtworzono 24 rekordy aplikacji po usunięciu 4 w źródle; sprawdzono odmowę restore przy złej sumie SHA-256). Nie testowano realnego nadpisania głównej bazy. #230 formalnie otwarte. #247/#290 nadal otwarte. Wspólne Demo używa APP_ENV=demo — nie stosować `--force-main` na wspólnej bazie. Nie kasować bazy w celu rozwiązania problemu inicjalizacji ról.

## Logowanie uczelniane

[#249](https://github.com/zio-wi-pb-mc/pb-science-office/issues/249): SAML2 z `login.pb.edu.pl`, metadane SP/IdP do uzgodnienia. Lokalne konta testowe na pierwsze Demo; role i przypisania pozostają w aplikacji. Nie udostępniamy studentom LDAP ani sekretów.

## Do wdrożenia i przekazania

**23.12:** C potwierdził gotowość do retestu w #59, ale #246 nadal otwarte. #314 — strona główna /test/ do poprawy, #247/#290 blokują docelową bazę #306 do czasu testu aktualizacji wolumenu i restore z uprawnieniami. #296 na /test/mc/: lista działa po retestach 22.12; odmowa 403 jeszcze niepotwierdzona (potrzebne działające konto testowe bez uprawnień).

Do **15 stycznia** aplikacja ma działać w uzgodnionym środowisku; **16–25 stycznia** pracownicy Działu Nauki testują procesy. Potrzebne są instrukcja instalacji od czystego klona, dostępne migracje, test backup/restore, bezpieczne konta i ścieżka rollbacku. [PR #228](https://github.com/zio-wi-pb-mc/pb-science-office/pull/228) wymienia wymagania C — teraz potrzebne są wykonanie i testy, nie drugi raport.

[Roadmapa](21-roadmap-3-tygodnie.md) · [Plan do 31 stycznia](23-plan-do-31-stycznia.md)
