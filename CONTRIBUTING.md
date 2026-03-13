# Zasady pracy / Contributing Guidelines

Witaj w projekcie VSCode Cloud Console! Poniżej znajdziesz zasady współpracy obowiązujące w tym repozytorium.

---

## 1. Gałęzie (Branches)

- `main` – gałąź produkcyjna; zmiany trafiają tu wyłącznie przez Pull Requesty.
- `develop` – gałąź integracyjna; tu zbiegają się feature-branches przed wejściem na `main`.
- Feature-branches: `feature/<krótki-opis>` (np. `feature/login-screen`).
- Bugfix-branches: `fix/<krótki-opis>` (np. `fix/null-pointer-exception`).

## 2. Commity

- Używaj krótkich, opisowych komunikatów commitów w języku angielskim lub polskim.
- Stosuj konwencję: `typ: krótki opis` (np. `feat: dodanie logowania`, `fix: poprawka błędu null`).
- Typy commitów: `feat`, `fix`, `docs`, `style`, `refactor`, `test`, `chore`.
- Jeden commit = jedna logiczna zmiana.

## 3. Pull Requesty

- Każda zmiana musi przejść przez Pull Request (PR).
- PR powinien być recenzowany przez co najmniej jedną inną osobę z zespołu.
- Opis PR musi zawierać: cel zmiany, sposób testowania i ewentualne uwagi dla recenzenta.
- Nie merge'uj własnego PR bez akceptacji innej osoby (chyba że jesteś jedynym członkiem zespołu).

## 4. Code Review

- Recenzje powinny być konstruktywne i merytoryczne.
- Komentarze kieruj do kodu, nie do osoby.
- Jako recenzent: zaakceptuj PR (`Approve`) lub poproś o zmiany (`Request changes`) – nie pozostawiaj PR bez decyzji.
- Autor PR odpowiada za rozwiązanie wszystkich wątków recenzji przed merge'em.

## 5. Jakość kodu

- Kod musi przechodzić wszystkie istniejące testy przed wystawieniem PR.
- Nowe funkcjonalności powinny być pokryte testami.
- Trzymaj się stylu kodowania przyjętego w projekcie (linter, formatter).
- Nie commituj kodu z zakomentowanymi fragmentami ani debugowymi `console.log`.

## 6. Komunikacja

- Pytania i dyskusje techniczne prowadzimy w Issues lub Discussions na GitHubie.
- W nagłych sprawach używaj kanału `#dev_foro_test`.
- Szanuj czas innych – przed zadaniem pytania sprawdź dokumentację i istniejące Issues.

## 7. Zgłaszanie błędów (Issues)

- Przed otwarciem nowego Issue sprawdź, czy podobne już istnieje.
- Opis błędu powinien zawierać: kroki do odtworzenia, oczekiwane zachowanie, rzeczywiste zachowanie oraz środowisko (OS, wersja VSCode).
- Używaj odpowiednich etykiet (`bug`, `enhancement`, `question`, itp.).

## 8. Licencja

Wnosząc zmiany do tego repozytorium, akceptujesz, że Twój kod zostanie objęty licencją projektu.

---

*Zasady mogą być aktualizowane – śledź zmiany w tym pliku.*
