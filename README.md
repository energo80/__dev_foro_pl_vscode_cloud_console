# VSCode Cloud Console – Zasady Pracy / Work Session Guidelines

## 🇵🇱 Zasady korzystania z sesji (Polish)

### Czym jest VSCode Cloud Console?
VSCode Cloud Console to środowisko programistyczne działające w chmurze (np. GitHub Codespaces), dostępne z dowolnego miejsca przez przeglądarkę internetową lub lokalną aplikację VS Code.

### Jak korzystać z sesji z domu i z pracy?

#### 1. Logowanie
- Zaloguj się na swoje konto GitHub pod adresem [https://github.com](https://github.com).
- Przejdź do zakładki **Codespaces**: [https://github.com/codespaces](https://github.com/codespaces).
- Uruchom istniejący codespace lub utwórz nowy dla tego repozytorium.

#### 2. Dostęp z domu
- Otwórz przeglądarkę (Chrome, Edge, Firefox) i przejdź pod adres: [https://github.com/codespaces](https://github.com/codespaces).
- Zaloguj się na swoje konto GitHub.
- Uruchom codespace – możesz pracować bezpośrednio w przeglądarce lub wybrać opcję **„Open in VS Code Desktop"**, jeśli masz zainstalowaną aplikację VS Code.

#### 3. Dostęp z pracy
- Procedura logowania jest identyczna jak z domu.
- Jeśli w firmie obowiązuje firewall lub proxy, sprawdź z działem IT, czy dostęp do portów 443 (HTTPS) i odpowiednich domen GitHub jest odblokowany.
- Możliwe jest też połączenie przez VS Code Desktop z rozszerzeniem **GitHub Codespaces**.

#### 4. Zasady bezpieczeństwa
- **Nie zostawiaj otwartej sesji** na współdzielonych lub publicznych komputerach.
- **Wylogowuj się** z GitHub po zakończeniu pracy, jeśli korzystasz z cudzego urządzenia.
- **Nie przechowuj haseł ani tokenów** bezpośrednio w plikach repozytorium. Używaj sekretów GitHub (`Settings → Secrets`).
- **Zatrzymuj codespace**, gdy nie pracujesz – zaoszczędzisz godziny z limitu bezpłatnego planu: zakładka Codespaces → `⋯` → **Stop codespace**.

#### 5. Ciągłość pracy (praca między domem a biurem)
- Regularnie **commituj i pushuj** zmiany do repozytorium GitHub, aby mieć je dostępne w każdym miejscu.
- Codespace zachowuje swój stan (otwarte pliki, terminal), dopóki nie zostanie usunięty lub nie wygaśnie bezczynność (domyślnie 30 minut).
- Możesz mieć **kilka codespaces** dla różnych gałęzi projektu.

#### 6. Rekomendowane rozszerzenia VS Code
| Rozszerzenie | Cel |
|---|---|
| GitLens | Lepsza historia Git |
| Prettier | Formatowanie kodu |
| ESLint | Statyczna analiza JS/TS |
| Remote – Codespaces | Połączenie z desktopem |

---

## 🇬🇧 English Summary

This repository uses **GitHub Codespaces** (VSCode Cloud Console) as its development environment.

### Accessing from Home or Work
1. Go to [https://github.com/codespaces](https://github.com/codespaces) and sign in.
2. Open or create a codespace for this repository.
3. Work directly in the browser, or click **"Open in VS Code Desktop"**.

### Key Rules
- Always **commit and push** your changes before closing the session.
- **Stop the codespace** when not in use to avoid consuming free-tier hours.
- Never store secrets or credentials in repository files – use [GitHub Secrets](https://docs.github.com/en/actions/security-guides/encrypted-secrets).
- On shared/public computers, **sign out** of GitHub after your session.

### Useful Links
- [GitHub Codespaces documentation](https://docs.github.com/en/codespaces)
- [Connecting to Codespaces from VS Code Desktop](https://docs.github.com/en/codespaces/developing-in-codespaces/using-github-codespaces-in-visual-studio-code)
- [Managing spending limits for Codespaces](https://docs.github.com/en/billing/managing-billing-for-github-codespaces/managing-spending-limits-for-github-codespaces)
