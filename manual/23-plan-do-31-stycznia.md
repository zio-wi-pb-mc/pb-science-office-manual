# Plan dostawy ZIO — do 31 stycznia 2027

**Cel: wdrożony, przetestowany i odebrany system w uzgodnionym zakresie.**

## Pierwsze wdrożenie testowe

VM udostępniona 07.12. Kontrola 08.12: katalog projektu pusty, Rootless Docker jeszcze nieskonfigurowany. Zespół C z F przygotowuje działające Demo do 11.12 (#217/#266); w razie blokady zgłasza konkretny błąd od razu. #246 potwierdza gotowość do pokazu na danych syntetycznych. Liderzy A/B/E/F przygotowują krótkie scenariusze użytkowe; F zgłosił lokalny PASS 08.12. 11–15.12 wszystkie zespoły testują wspólną wersję i poprawiają błędy. **16.12, środa, godz. 12:00: wspólny odbiór integracyjny A–F na VM.** Jest to próba studencka przed pokazem, nie formalny odbiór Działu Nauki. [Plan scenariuszy](16-propozycje-zadan-po-audycie.md). Przed kontami uczelnianymi lub rzeczywistymi danymi uzgodnić izolację i odbiór bezpieczeństwa.

## Decyzje z Działem Nauki

Po pierwszym pokazie ustalamy wymagane formularze, zasady rezerw i narzutów, format raportów, zakres migracji historycznej i osoby do testów użytkownika. Nie zakładamy automatycznego wyłączenia starej aplikacji; ewentualny okres przejściowy wymaga uzgodnienia. Nie dodajemy kolejnych formularzy przed potwierdzeniem potrzeb. #275: uzgodnić konieczność archiwizacji/przywracania w MVP, role, zachowanie przypisań i blokadę przy otwartej rezerwacji.

## Kryteria przekazania

- Odtwarzalna instalacja i działające środowisko na uczelni; role i logowanie, dostęp tylko do uprawnionych danych.
- Uzgodnione procesy biznesowe, finanse i raporty: sprawdzone przypadki liczbowe, odmowy i poprawki.
- Próbna migracja z raportem zgodności, powtórzenie importu, jawne odrzucenia; zakres danych finansowych uzgodniony biznesowo.
- Backup/restore, bezpieczne sekrety, instrukcja operatora, plan rollbacku.
- Testy i akceptacja pracowników Działu Nauki; wydanie dev → main wyłącznie przez prowadzącego.

Kolejność etapów i orientacyjne terminy: [Roadmapa](21-roadmap-3-tygodnie.md). Aktualne zadania: [Co robić teraz](16-propozycje-zadan-po-audycie.md). Analiza wymagań: [Audyt legacy](22-audyt-legacy-parity.md).
