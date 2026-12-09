# Środowiska i odbiór aplikacji

**Cel ZIO:** do **31 stycznia 2027 r.** aplikacja ma być **wdrożona, przetestowana i odebrana przez Dział Nauki**. Aktualne przydziały i zakresy: [Co robić teraz](16-propozycje-zadan-po-audycie.md).

**Stan repozytorium: 09.12.2026; kontrola VM: 08.12.2026.** [PR #193](https://github.com/zio-wi-pb-mc/pb-science-office/pull/193) (Docker Demo), [PR #188](https://github.com/zio-wi-pb-mc/pb-science-office/pull/188) (procedura Shared Staging) i [PR #207](https://github.com/zio-wi-pb-mc/pb-science-office/pull/207) (bezpieczny seed kont) są scalone do `dev`.

## Co istnieje

| Środowisko | Sposób pracy | Aktualny status |
|---|---|---|
| **Local Dev** | Docker Compose, Django, PostgreSQL, lokalny kod | CI i testy aplikacji przechodzą |
| **Local Demo** | `compose.demo.yaml`, Gunicorn, `DEBUG=False`, migracje przy starcie | Projekty, CRUD, wyszukiwanie, finanse i CSV na dev 14af05c; #246 do odbioru |
| **Shared Staging** | Procedura w `docs/shared-staging.md` | Kontrola 08.12: katalog projektu pusty, Rootless Docker nieskonfigurowany; wdrożenie i odbiór przed nami (#266/#246) |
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

08.12 Paweł potwierdził w #217 lokalny Docker Demo na `a039c8d`, DEBUG=False: tworzenie/edycja projektu, ponowne logowanie i odmowa dla drugiego konta. Niezależna próba #269 potwierdziła jawny seed i rozłączne konta A/B. Nie zastępuje pełnego odbioru CRUD/F01 w #246. Obecne testy w [CI](https://github.com/zio-wi-pb-mc/pb-science-office/actions/runs/48176536586) potwierdzają budowę obrazu i podstawową dostępność, nie zastępują niezależnego odbioru punktów 3–6. Odbiór użytkowy: [#246](https://github.com/zio-wi-pb-mc/pb-science-office/issues/246), koordynacja [#217](https://github.com/zio-wi-pb-mc/pb-science-office/issues/217).

## Shared Staging — serwer testowy uczelni

VM jest dostępna od 07.12; prowadzący przygotował konto wdrożeniowe, Docker i katalog projektu. Kontrola 08.12 wieczorem: katalog projektu jest pusty, usługa rootless Docker nie istnieje, a konto wdrożeniowe nie ma dostępu do systemowego gniazda Docker (zgodnie z założeniem). Do kontroli 09.12 brak zgłoszenia uruchomienia aplikacji na VM; lokalna próba F nie jest potwierdzeniem stagingu. Celem jest działające Demo na VM do 11.12, tak aby wszyscy studenci mogli testować przed wspólnym spotkaniem 16.12 o 12:00. Jeżeli wystąpi blokada, zgłoście ją od razu w #266; lokalny PASS nie zastępuje stagingu.

| Parametr | Wartość |
|---|---|
| Adres WWW | [https://nauka.pb.edu.pl/test/](https://nauka.pb.edu.pl/test/) |
| Host SSH | `nauka.pb.edu.pl` |
| Port SSH | `2` |
| System | Ubuntu 26.04.1 LTS |
| RAM / swap | 3,3 GiB / 2 GiB |
| Dysk | ok. 48 GB wolnego miejsca w momencie przygotowania |
| Katalog projektu | `/opt/pb-science-office` |
| Docker | zainstalowany; Rootless Docker do konfiguracji przez studentów |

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

### Wdrożenie i odbiór

1. @Leucist i @kolyasiquez koordynują wspólną instalację w #217/#266. Nie uruchamiajcie konkurencyjnych instancji bez uzgodnienia. Sklonujcie prywatne repo z bezpiecznym dostępem (nie zapisujcie osobistych tokenów ani kluczy w miejscu współdzielonym).
2. Uzgodnijcie port backendu i obsługę prefiksu /test/ z administratorem; port SSH nie jest portem aplikacji. Wdrożenie na znanym SHA dev, zgodnie z docs/shared-staging.md, DEBUG=False, odrębna baza, syntetyczny seed. Bez publikowania portu PostgreSQL na zewnątrz.
3. Sprawdźcie HTTPS, static, formularze i CSRF, odrębne nazwy cookies, przekierowania, health i wersję. Nie zmieniajcie starej aplikacji ani uczelnianego proxy bez uzgodnienia.
4. #246: niezależny odbiór na serwerze, zapis SHA i PASS/FAIL, GO/NO-GO do pokazu. Backup/restore i rollback.

### Przygotowanie wspólnego testu 16.12, godz. 12:00

C/F udostępniają jedną wersję na VM do 11.12, konta testowe i osobne syntetyczne projekty/przypisania; dostęp do aplikacji przekazują prywatnie. Pozostali studenci nie potrzebują SSH do testów przeglądarkowych. Do 15.12 wszystkie grupy wykonują scenariusze z [planu testów](16-propozycje-zadan-po-audycie.md). Przed aktualizacją kopia zapasowa; 15.12 uzgodnić SHA i smoke. Nie resetować danych wspólnego środowiska w trakcie prób. Testy importu i restore przeprowadzać na izolowanych bazach, nie na bazie wspólnego stagingu. Na spotkaniu zwykła równoczesna praca kont, bez nieuzgodnionych testów obciążeniowych.

### Co zgłosić w #266 do 11.12

- SHA wdrożonego dev (`git rev-parse --short HEAD`), potwierdzenie trybu rootless (`docker info`), stan usług (`docker compose -f compose.yaml -f compose.demo.yaml ps`).
- Wynik health/readiness i wersji lokalnie oraz przez proxy, logowanie i wylogowanie, static, formularz POST/CSRF. Podawać faktyczny wynik, nie tylko status CI.
- Jeśli konfiguracja się nie powiedzie: krok, konkretny błąd i potrzebna pomoc; bez haseł, tokenów i całych plików .env. Nie kasować wolumenów i nie przechodzić na systemowego Dockera. #246 prowadzić lokalnie niezależnie.

### Dane testowe

Pierwszy pokaz na danych syntetycznych. Zespół D może wykorzystać udostępnioną zanonimizowaną kopię danych historycznych do prób migracji w odrębnej, niepublicznej bazie po sprawdzeniu anonimowości i uzgodnieniu z prowadzącym. Nie publikować dumpa ani pojedynczych rekordów na GitHubie. Podścieżka /test/ nie zapewnia izolacji originów przeglądarki; przed użyciem kont uczelnianych lub innych danych wymagany jest odbiór bezpieczeństwa i uzgodnienie z administratorem.

## Backup/restore i role bazy

#280/#279: raport uzupełniony o liczby rekordów (24 rekordy aplikacji przed/po) i odczyt danych; CI PASS, bez konfliktu; końcowe review Macieja, #230 jeszcze otwarte. #247: rozdzielenie ról PostgreSQL, CI PASS, konflikt z dev; przed użyciem istniejących danych sprawdzić bezpieczną aktualizację wolumenu i odbiór. Nie kasować bazy w celu rozwiązania problemu inicjalizacji ról.

## Logowanie uczelniane

[#249](https://github.com/zio-wi-pb-mc/pb-science-office/issues/249): SAML2 z `login.pb.edu.pl`, metadane SP/IdP do uzgodnienia. Lokalne konta testowe na pierwsze Demo; role i przypisania pozostają w aplikacji. Nie udostępniamy studentom LDAP ani sekretów.

## Do wdrożenia i przekazania

Do **15 stycznia** aplikacja ma działać w uzgodnionym środowisku; **16–25 stycznia** pracownicy Działu Nauki testują procesy. Potrzebne są instrukcja instalacji od czystego klona, dostępne migracje, test backup/restore, bezpieczne konta i ścieżka rollbacku. [PR #228](https://github.com/zio-wi-pb-mc/pb-science-office/pull/228) wymienia wymagania C — teraz potrzebne są wykonanie i testy, nie drugi raport.

[Roadmapa](21-roadmap-3-tygodnie.md) · [Plan do 31 stycznia](23-plan-do-31-stycznia.md)
