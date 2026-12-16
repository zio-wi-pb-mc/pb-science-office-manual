# Plan dostawy ZIO — do 31 stycznia 2027

**Cel: wdrożony, przetestowany i odebrany system w uzgodnionym zakresie.**

## Pierwsze wdrożenie testowe

16.12 odbyły się wspólne testy A–F na /test/mc/, na obecnej syntetycznej bazie demonstracyjnej. Lista i szczegóły projektów są dostępne, role dziekana i rektora mają lokalny odczyt; zapisy, finanse i zakresy uprawnień wymagają retestu. Odrębne /test/ pozostaje do odbioru C. F02 #263, menu #299, panel przypisań #300 i proces fiszki #301 są do domknięcia. #246 ma potwierdzić gotowość do pokazu; testy studenckie nie zastępują formalnego odbioru. [Wyniki i plan napraw](16-propozycje-zadan-po-audycie.md). Przed kontami uczelnianymi lub rzeczywistymi danymi uzgodnić izolację i odbiór bezpieczeństwa.

## Baza docelowa i praca między zajęciami

C odpowiada za /test/ ([#266](https://github.com/zio-wi-pb-mc/pb-science-office/issues/266)) i osobną pustą bazę docelową ([#306](https://github.com/zio-wi-pb-mc/pb-science-office/issues/306)); D za importer, A za finanse, E za dostęp. [Instrukcja C](18-srodowiska-mvp.md). Produkcja nie korzysta z baz demonstracyjnych; miejsce, izolacja, uprawnienia i odtworzenie do zatwierdzenia przed importem realnych danych. Wspólny interfejs #302 koordynują F/B; proste błędy każdy student naprawia sam po zarejestrowaniu Issue, przez review/CI i retest.

## Decyzje z Działem Nauki

Po pierwszym pokazie ustalamy wymagane formularze, zasady rezerw i narzutów, format raportów, zakres migracji historycznej i osoby do testów użytkownika. Nie zakładamy automatycznego wyłączenia starej aplikacji; ewentualny okres przejściowy wymaga uzgodnienia. Nie dodajemy kolejnych formularzy przed potwierdzeniem potrzeb. #275: uzgodnić konieczność archiwizacji/przywracania w MVP, role, zachowanie przypisań i blokadę przy otwartej rezerwacji.

## Kryteria przekazania

- Odtwarzalna instalacja i działające środowisko na uczelni; role i logowanie, dostęp tylko do uprawnionych danych.
- Uzgodnione procesy biznesowe, finanse i raporty: sprawdzone przypadki liczbowe, odmowy i poprawki.
- Próbna migracja z raportem zgodności, powtórzenie importu, jawne odrzucenia; zakres danych finansowych uzgodniony biznesowo.
- Backup/restore, bezpieczne sekrety, instrukcja operatora, plan rollbacku.
- Testy i akceptacja pracowników Działu Nauki; wydanie dev → main wyłącznie przez prowadzącego.

Kolejność etapów i orientacyjne terminy: [Roadmapa](21-roadmap-3-tygodnie.md). Aktualne zadania: [Co robić teraz](16-propozycje-zadan-po-audycie.md). Analiza wymagań: [Audyt legacy](22-audyt-legacy-parity.md).
