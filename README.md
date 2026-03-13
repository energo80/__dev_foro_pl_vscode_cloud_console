# VSCode Cloud Console – Zasady pracy z domu i pracy / Home & Work Rules

## 🇵🇱 Zasady korzystania z VSCode Cloud Console

### Czym jest VSCode Cloud Console?
VSCode Cloud Console to środowisko programistyczne oparte na GitHub Codespaces – działa w chmurze i jest dostępne z dowolnego miejsca przez przeglądarkę internetową lub lokalną aplikację VS Code Desktop.

---

### 🏠 Dostęp z domu

1. Otwórz przeglądarkę internetową (Chrome, Edge, Firefox) i przejdź pod adres:
   [https://github.com/codespaces](https://github.com/codespaces)
2. Zaloguj się na swoje konto GitHub.
3. Uruchom istniejący codespace lub utwórz nowy dla tego repozytorium.
4. Możesz pracować bezpośrednio w przeglądarce **lub** kliknąć **„Open in VS Code Desktop"**, jeśli masz zainstalowaną aplikację VS Code.

### 🏢 Dostęp z pracy

1. Procedura logowania jest identyczna jak z domu.
2. Jeśli w firmie obowiązuje firewall lub proxy, sprawdź z działem IT, czy dostęp do portów **443 (HTTPS)** i domen GitHub jest odblokowany:
   - `github.com`
   - `*.github.dev`
   - `*.githubpreview.dev`
3. Możliwe jest połączenie przez VS Code Desktop z rozszerzeniem **GitHub Codespaces** – nie wymaga ono otwartej przeglądarki.

---

### 🔒 Zasady bezpieczeństwa

| Zasada | Opis |
|---|---|
| Wylogowuj się | Na współdzielonych lub publicznych komputerach zawsze wylogowuj się z GitHub po zakończeniu sesji. |
| Chroń tokeny | Nie przechowuj haseł, tokenów ani kluczy API bezpośrednio w plikach repozytorium. Używaj GitHub Secrets (`Settings → Secrets and variables → Actions`). |
| Zatrzymuj codespace | Gdy nie pracujesz, zatrzymaj codespace: zakładka Codespaces → `⋯` → **Stop codespace**. Zaoszczędzisz godziny z limitu bezpłatnego planu. |
| Nie udostępniaj portu publicznie | Porty przekierowane (forwarded ports) ustaw jako **Private**, chyba że potrzebna jest tymczasowa prezentacja. |

---

### 🔄 Ciągłość pracy (przełączanie między domem a pracą)

- Przed zakończeniem sesji zawsze **commituj i pushuj** zmiany do repozytorium:
  ```bash
  git add .
  git commit -m "WIP: opis zmian"
  git push
  ```
- Codespace zachowuje stan (otwarte pliki, historia terminala) dopóki nie zostanie usunięty lub nie upłynie limit bezczynności (domyślnie **30 minut**).
- W razie potrzeby możesz mieć **kilka codespaces** – jeden dla każdej gałęzi projektu.
- Unikaj pracy na niezapisanych zmianach – mogą przepaść po upływie limitu bezczynności.

---

### 🧩 Rekomendowane rozszerzenia VS Code

| Rozszerzenie | Cel |
|---|---|
| **GitLens** | Rozszerzona historia i adnotacje Git |
| **Prettier** | Automatyczne formatowanie kodu |
| **ESLint** | Statyczna analiza JavaScript / TypeScript |
| **GitHub Copilot** | Asystent AI do pisania kodu |
| **Remote – Codespaces** | Połączenie codespace z VS Code Desktop |

---

### 🔗 Przydatne linki

- [GitHub Codespaces – dokumentacja](https://docs.github.com/en/codespaces)
- [Łączenie z Codespaces przez VS Code Desktop](https://docs.github.com/en/codespaces/developing-in-codespaces/using-github-codespaces-in-visual-studio-code)
- [Zarządzanie limitami godzin Codespaces](https://docs.github.com/en/billing/managing-billing-for-github-codespaces/managing-spending-limits-for-github-codespaces)
- [GitHub Secrets](https://docs.github.com/en/actions/security-guides/encrypted-secrets)

---

## 🇬🇧 English Summary

This repository uses **GitHub Codespaces** (VSCode Cloud Console) as its cloud development environment, accessible from both home and work.

### Accessing from Home or Work

| Location | Steps |
|---|---|
| **Home** | Go to [github.com/codespaces](https://github.com/codespaces), sign in, and open or create a codespace. Work in the browser or open in VS Code Desktop. |
| **Work** | Same as home. If behind a corporate firewall, ask IT to allow HTTPS (port 443) access to `github.com`, `*.github.dev`, and `*.githubpreview.dev`. |

### Key Rules

- Always **commit and push** your changes before ending a session so your work is available from any location.
- **Stop the codespace** when not in use to avoid consuming free-tier compute hours.
- Never store secrets, passwords, or API tokens in repository files – use [GitHub Secrets](https://docs.github.com/en/actions/security-guides/encrypted-secrets).
- On shared or public computers, **sign out of GitHub** after your session.
- Keep forwarded ports set to **Private** unless sharing temporarily.

### Useful Links

- [GitHub Codespaces documentation](https://docs.github.com/en/codespaces)
- [VS Code Desktop + Codespaces](https://docs.github.com/en/codespaces/developing-in-codespaces/using-github-codespaces-in-visual-studio-code)
- [Managing Codespaces spending limits](https://docs.github.com/en/billing/managing-billing-for-github-codespaces/managing-spending-limits-for-github-codespaces)
