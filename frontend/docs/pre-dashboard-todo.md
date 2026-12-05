# TaskHub — TO-DO przed rozpoczęciem budowy dashboardu

Lista rzeczy do domknięcia w module autoryzacji i fundamentach aplikacji, zanim zaczniemy budować właściwy dashboard i moduł zadań. Część punktów wymaga zmian zarówno we frontendzie (Angular), jak i w backendzie (NestJS, `../backend`).

> Pozostałe zadania edukacyjne (mechanizmy Angulara, wzorce, narzędzia) są w [angular-learning-todo.md](./angular-learning-todo.md).
> Opis obecnej architektury: [angular-project-guide.md](./angular-project-guide.md).

**Proponowana kolejność:** 1 (weryfikacja e-maila) → 2 (layout zalogowanych) → 3 + 4 (refresh tokeny i wygaśnięcie sesji) → 5 (błąd sieci) → reszta.

---

## Stan obecny (punkt wyjścia)

- Backend wydaje **jeden `access_token` ważny 24h** (`expiresIn: '1d'` w `backend/src/auth/auth.module.ts`) w ciasteczku `HttpOnly`, plus jawne ciasteczko `is_logged_in`.
- Brak refresh tokena i endpointu `/auth/refresh`.
- Gdy token wygaśnie w trakcie pracy, [auth.interceptor.ts](../src/app/core/interceptors/auth.interceptor.ts) przekierowuje na `/unauthorized`, więc użytkownik traci bieżącą pracę.
- Link weryfikacyjny w mailu prowadzi bezpośrednio na backend (`localhost:3000/auth/verify?token=...`), który zwraca surowy JSON.

---

## Priorytet 1 — Wymagane przed dashboardem

### 1. Strona weryfikacji e-maila we frontendzie

- [ ] **Backend:** zmienić link w `backend/src/auth/mail.service.ts` na adres frontendu, np. `${FRONTEND_URL}/verify-email?token=...` (nowa zmienna `FRONTEND_URL` w `.env`).
- [ ] **Frontend:** nowa trasa `/verify-email` (z `guestGuard`) i komponent `features/auth/verify-email/`:
  - odczyt tokena jako `token = input<string>()` (działa dzięki `withComponentInputBinding()`),
  - wywołanie `GET /auth/verify?token=...` przez nową metodę `AuthService.verifyEmail(token)`,
  - stany: ładowanie, sukces (przycisk „Przejdź do logowania”), błąd (`INVALID_OR_EXPIRED_TOKEN` / `TOKEN_EXPIRED` z przyciskiem „Wyślij link ponownie” prowadzącym do `/resend-verification`).
- [ ] *(Ćwiczenie)* Dobry kandydat na pierwsze użycie `httpResource()`, bo zapytanie zależy od sygnału `token()`.

### 2. Layout dla zalogowanych (shell aplikacji)

- [ ] Komponent `MainLayout` (np. `core/layout/main-layout/`) z nagłówkiem (nazwa użytkownika, menu z wylogowaniem), opcjonalnie sidebarem i zagnieżdżonym `<router-outlet />`.
- [ ] Przebudowa [app.routes.ts](../src/app/app.routes.ts): trasy zalogowanych jako `children` jednego rodzica z `canActivate: [authGuard]` (lub `canActivateChild`), zamiast powtarzać guard przy każdej trasie.
- [ ] Przeniesienie wylogowania z [dashboard.ts](../src/app/features/dashboard/dashboard.ts) do nagłówka layoutu.
- [ ] Uproszczenie [app.html](../src/app/app.html): globalny nagłówek tylko tam, gdzie ma sens (ekrany auth mają już własny `AuthLayout`).

### 3. Odświeżanie tokenów (access + refresh)

> **Poradnik krok po kroku (punkty 3 i 4):** [refresh-tokens-guide.md](../../backend/docs/refresh-tokens-guide.md). Uwaga: poradnik ustawia refresh token z `path: '/auth'` zamiast `'/auth/refresh'`, bo potrzebuje go też `/auth/logout` (uzasadnienie w sekcji 5.5 poradnika).

Docelowy model:
- **Access token** krótki (np. 15 min), ciasteczko `HttpOnly`.
- **Refresh token** długi (np. 7 dni), osobne ciasteczko `HttpOnly` z `path: '/auth/refresh'`, żeby przeglądarka nie wysyłała go przy każdym zapytaniu.

```mermaid
sequenceDiagram
    participant C as Komponent
    participant I as authInterceptor
    participant API as Backend

    C->>I: GET /tasks
    I->>API: GET /tasks
    API-->>I: 401 ACCESS_TOKEN_EXPIRED
    I->>API: POST /auth/refresh (ciasteczko refresh)
    alt Refresh OK
        API-->>I: 200 + nowe ciasteczka
        I->>API: ponowienie GET /tasks
        API-->>C: dane (użytkownik niczego nie zauważa)
    else Refresh nieudany
        API-->>I: 401
        I->>I: clearSession()
        I-->>C: przekierowanie na /login?returnUrl=... + snackbar "Sesja wygasła"
    end
```

**Backend (NestJS):**
- [ ] Skrócić czas życia access tokena (np. 15 min) i dodać generowanie refresh tokena przy logowaniu.
- [ ] Przechowywać **hash** refresh tokena w bazie (kolumna w `User` lub osobna tabela sesji, co pozwala na wiele urządzeń).
- [ ] Endpoint `POST /auth/refresh`: weryfikacja refresh tokena, wydanie nowej pary tokenów z **rotacją** (stary refresh przestaje działać).
- [ ] `POST /auth/logout`: unieważnienie refresh tokena w bazie, nie tylko czyszczenie ciasteczek.
- [ ] Osobny kod błędu dla wygasłego access tokena (np. `ACCESS_TOKEN_EXPIRED`) w `auth.guard.ts`, żeby frontend odróżniał „odśwież” od „wyloguj”.
- [ ] *(Bezpieczeństwo)* Wykrywanie ponownego użycia starego refresh tokena (reuse detection) i unieważnienie całej sesji.

**Frontend (Angular):**
- [ ] Metoda `AuthService.refresh()` zwracająca `Observable`.
- [ ] Rozszerzenie [auth.interceptor.ts](../src/app/core/interceptors/auth.interceptor.ts): przy `401` (poza `/auth/login`, `/auth/refresh` i innymi publicznymi endpointami) wywołać refresh, a po sukcesie ponowić oryginalne zapytanie.
- [ ] **Równoległe zapytania:** gdy kilka requestów dostanie `401` naraz, refresh ma pójść **tylko raz**, a pozostałe mają poczekać i się ponowić (współdzielony `Observable` z `shareReplay` albo `BehaviorSubject` + `filter` + `take(1)`).
- [ ] Zabezpieczenie przed pętlą: nie odświeżać przy błędzie samego `/auth/refresh` i nie ponawiać zapytania więcej niż raz.
- [ ] Testy interceptora w Vitest (`HttpTestingController`): udany refresh + ponowienie, nieudany refresh + wylogowanie, kilka równoległych `401` = jeden refresh.

### 4. Obsługa wygaśnięcia sesji (UX)

- [ ] Po nieudanym refreshu: `clearSession()`, przekierowanie na `/login?returnUrl=<bieżący adres>` i snackbar „Sesja wygasła, zaloguj się ponownie”.
- [ ] Strona `/unauthorized` zostaje tylko dla `403` (brak uprawnień).

### 5. Błąd sieci (backend niedostępny)

- [ ] Obsługa `status === 0` w interceptorze: snackbar „Brak połączenia z serwerem” (bez przekierowania).
- [ ] *(Opcjonalnie)* Automatyczne ponowienie zapytań `GET` przy chwilowym braku sieci (`retry({ count: 2, delay: ... })`).

---

## Priorytet 2 — Wkrótce (nie blokuje startu dashboardu)

- [ ] **Reset hasła:**
  - backend: `POST /auth/forgot-password` (token jednorazowy z datą ważności, mail z linkiem do frontendu) i `POST /auth/reset-password`,
  - frontend: formularze `forgot-password` i `reset-password` (token z query params, walidacja zgodności haseł przez istniejący `passwordMatchValidator`), podpięcie linku „Nie pamiętasz hasła?” w [login.html](../src/app/features/auth/login/login.html).
- [ ] **„Zapamiętaj mnie”:** podpięcie checkboxa w [login.html](../src/app/features/auth/login/login.html) do `loginForm` i przekazanie flagi do `/auth/login`; backend ustawia dłuższy refresh token (np. 30 dni) albo ciasteczko sesyjne bez `maxAge`, gdy flaga jest wyłączona.
- [ ] **Testy modułu auth:** `AuthService` (`HttpTestingController`), `authInterceptor` (prefiks `apiUrl`, `withCredentials`, `401` / `403` / `0` / `500`), `ErrorPage`, `VerifyEmail`.
- [ ] **Husky + `lint-staged` + CI na GitHub Actions** (szczegóły w [angular-learning-todo.md](./angular-learning-todo.md)), najlepiej zanim przybędzie dużo kodu.
- [ ] **Konfiguracja ciasteczek pod produkcję:** `secure: true` i pozostałe opcje (`sameSite`, domena) z `.env` zamiast wpisanego na sztywno `secure: false` w `backend/src/auth/auth.controller.ts`; `origin` w CORS też z `.env`.

---

## Priorytet 3 — Istotne usprawnienia

- [ ] **Synchronizacja sesji między kartami przeglądarki:**
  - wylogowanie (lub wygaśnięcie sesji) w jednej karcie wylogowuje pozostałe, a zalogowanie odświeża stan w innych kartach,
  - implementacja przez `BroadcastChannel` w `AuthService` (np. komunikaty `logout` / `login`), z zamknięciem kanału przy `DestroyRef`,
  - opcjonalnie: koordynacja refreshu między kartami, żeby dwie karty nie odświeżały tokena jednocześnie (ważne przy rotacji refresh tokenów).
- [ ] **Limit prób logowania (rate limiting) na backendzie:**
  - `@nestjs/throttler` na `POST /auth/login`, `/auth/register`, `/auth/resend-verification`, `/auth/forgot-password`,
  - frontend: obsługa `429 Too Many Requests` (czytelny komunikat, ewentualnie wykorzystanie istniejącego `useCooldown()` z czasem z nagłówka `Retry-After`).
- [ ] **Wspólne typy DTO między backendem a frontendem:**
  - teraz `User` i kształty odpowiedzi są zdefiniowane osobno w obu projektach (ryzyko rozjazdu),
  - opcje: wspólny pakiet z typami (np. `shared/` w monorepo z npm workspaces), **Nx** lub generowanie klienta/typów z dokumentacji Swagger (OpenAPI), np. `openapi-typescript` / `ng-openapi-gen`,
  - przy okazji: wspólne enumy kodów błędów (`AuthErrorCode`) zamiast duplikowania ich we frontendzie.
