# TaskHub (Angular 21) — Architektura, technologie i przewodnik dla programisty Vue

Ten dokument opisuje aktualną architekturę projektu **TaskHub**, zastosowane mechanizmy Angulara 21 oraz przepływ danych w aplikacji, z odniesieniami do odpowiadających im konceptów z Vue 3.

> Lista rzeczy do dalszej nauki i rozbudowy projektu znajduje się w osobnym pliku: [angular-learning-todo.md](./angular-learning-todo.md).

---

## 1. Zastosowane technologie i standardy

| Obszar | Rozwiązanie w projekcie | Kluczowe pliki |
| :--- | :--- | :--- |
| **Angular 21 (Standalone)** | Brak `NgModule`, start aplikacji przez `bootstrapApplication()`, lokalne `imports` w komponentach. | [main.ts](../src/main.ts), [app.config.ts](../src/app/app.config.ts) |
| **Zoneless + `OnPush`** | `provideZonelessChangeDetection()` bez `zone.js` oraz `ChangeDetectionStrategy.OnPush` ustawione domyślnie w generatorach CLI. | [app.config.ts](../src/app/app.config.ts), [angular.json](../angular.json) |
| **Signals + Signal Inputs** | `signal()`, `computed()`, `input()`, `input.required()`, `.asReadonly()` do synchronicznego stanu UI. | [auth.service.ts](../src/app/core/services/auth.service.ts), [dashboard.ts](../src/app/features/dashboard/dashboard.ts), [auth-layout.ts](../src/app/shared/components/auth-layout/auth-layout.ts) |
| **RxJS + RxJS Interop** | Strumienie HTTP i asynchroniczność (`switchMap`, `tap`, `catchError`, `finalize`, `timer`) + mosty `toSignal()`, `toObservable()`, `takeUntilDestroyed()`. | [auth.service.ts](../src/app/core/services/auth.service.ts), [register.ts](../src/app/features/auth/register/register.ts), [input.ts](../src/app/shared/components/input/input.ts) |
| **Wzorzec „Composable”** | Funkcja `useCooldown()` korzystająca z `inject(DestroyRef)` do automatycznego czyszczenia `setInterval`. | [cooldown.ts](../src/app/shared/utils/cooldown.ts) |
| **Nowy Control Flow** | Składnia `@if` / `@else if` / `@else` zamiast starszych dyrektyw `*ngIf`. | [login.html](../src/app/features/auth/login/login.html), [input.html](../src/app/shared/components/input/input.html) |
| **Funkcyjne DI (`inject()`)** | Wstrzykiwanie zależności przez `inject()` w komponentach, serwisach, guardach, interceptorach i funkcjach pomocniczych. | cały projekt |
| **Architektura `core` / `features` / `shared`** | Podział na singletony aplikacyjne (`core/`), leniwie ładowane domeny (`features/`) i komponenty generyczne (`shared/`). | katalog `src/app/` |
| **Routing + Guardy + Lazy Loading** | Dynamiczne ładowanie przez `loadComponent`, funkcyjne guardy `authGuard` / `guestGuard`, `withComponentInputBinding()`, obsługa `401`/`403`/`404`/`500`. | [app.routes.ts](../src/app/app.routes.ts), [auth.guard.ts](../src/app/core/guards/auth.guard.ts), [error-page.ts](../src/app/features/error-page/error-page.ts) |
| **Inicjalizacja sesji przed routingiem** | `provideAppInitializer()` wywołuje `AuthService.initSession()` zanim guardy ocenią pierwszą trasę. | [app.config.ts](../src/app/app.config.ts) |
| **`HttpInterceptorFn` + `HttpOnly` cookies** | Centralne doklejanie `environment.apiUrl`, `withCredentials: true` oraz przechwytywanie błędów `401` / `403` / `>= 500`. | [auth.interceptor.ts](../src/app/core/interceptors/auth.interceptor.ts) |
| **Silnie typowane Reactive Forms** | `NonNullableFormBuilder`, `getRawValue()`, wbudowane `Validators`, walidator krzyżowy `passwordMatchValidator` oraz generyczny `FormInput`. | [register.ts](../src/app/features/auth/register/register.ts), [password-match.validator.ts](../src/app/shared/validators/password-match.validator.ts), [input.ts](../src/app/shared/components/input/input.ts) |
| **Angular Material M3 + SCSS** | Motyw `mat.theme()`, nadpisania Sass (`mat.snack-bar-overrides`), enkapsulowane style komponentów oraz custom `MatSnackBar`. | [styles.scss](../src/styles.scss), [custom-snackbar.ts](../src/app/core/components/custom-snackbar/custom-snackbar.ts) |
| **Jakość i testy** | Strict TS + Strict Templates, `angular-eslint@21` (flat config), Prettier oraz testy jednostkowe w Vitest. | [tsconfig.json](../tsconfig.json), [eslint.config.js](../eslint.config.js), [package.json](../package.json) |

---

## 2. Szybki słownik: Vue 3 ↔ Angular 21 (na przykładach z TaskHub)

| Koncept z Vue 3 | Odpowiednik w projekcie Angular 21 | Przykład w kodzie |
| :--- | :--- | :--- |
| `createApp(App).use(router).mount()` | `bootstrapApplication(App, appConfig)` | [main.ts](../src/main.ts), [app.config.ts](../src/app/app.config.ts) |
| `ref(false)` | `signal<boolean>(false)` (odczyt: `isLoading()`, zapis: `.set()` / `.update()`) | [login.ts](../src/app/features/auth/login/login.ts) |
| `computed(() => ...)` | `computed(() => ...)` | [dashboard.ts](../src/app/features/dashboard/dashboard.ts), [input.ts](../src/app/shared/components/input/input.ts) |
| `defineProps<{ title: string }>()` | `readonly title = input.required<string>()` (Signal Input) | [auth-layout.ts](../src/app/shared/components/auth-layout/auth-layout.ts) |
| `<slot />` | `<ng-content />` (Content Projection) | [auth-layout.ts](../src/app/shared/components/auth-layout/auth-layout.ts) |
| `<RouterView />` i `<RouterLink to="...">` | `<router-outlet />` i `<a routerLink="...">` | [app.html](../src/app/app.html), [login.html](../src/app/features/auth/login/login.html) |
| `router.beforeEach(...)` | `CanActivateFn` (`authGuard`, `guestGuard`) zwracający `true` lub `UrlTree` | [auth.guard.ts](../src/app/core/guards/auth.guard.ts) |
| `useRoute()` | `inject(ActivatedRoute)` (albo bindowanie przez `withComponentInputBinding()`) | [login.ts](../src/app/features/auth/login/login.ts), [error-page.ts](../src/app/features/error-page/error-page.ts) |
| `v-if` / `v-else-if` / `v-else` | `@if (...) { } @else if (...) { } @else { }` | [login.html](../src/app/features/auth/login/login.html) |
| `:disabled="..."` i `@click="..."` | `[disabled]="..."` (property binding) i `(click)="..."` (event binding) | [login.html](../src/app/features/auth/login/login.html) |
| Pinia store (`defineStore`) | Serwis z `@Injectable({ providedIn: 'root' })` + prywatny `signal` + `.asReadonly()` | [auth.service.ts](../src/app/core/services/auth.service.ts) |
| Composable `useCooldown()` + `onUnmounted` | Funkcja `useCooldown()` + `inject(DestroyRef).onDestroy(...)` | [cooldown.ts](../src/app/shared/utils/cooldown.ts) |
| Axios `interceptors` | `HttpInterceptorFn` rejestrowany w `provideHttpClient(withInterceptors([...]))` | [auth.interceptor.ts](../src/app/core/interceptors/auth.interceptor.ts) |
| `<style scoped>` | Domyślna `ViewEncapsulation.Emulated` (Angular izoluje CSS komponentu) | [auth-layout.scss](../src/app/shared/components/auth-layout/auth-layout.scss), [dashboard.scss](../src/app/features/dashboard/dashboard.scss) |

---

## 3. Diagram architektury warstwowej

```mermaid
flowchart TD
    Main["main.ts + app.config.ts (Bootstrap, Zoneless, Router, HttpClient, provideAppInitializer)"] --> AppRoot["App (app-root: header + router-outlet)"]

    AppRoot --> Router["app.routes.ts (Lazy Loading + authGuard / guestGuard)"]

    subgraph Features["features/ (Domeny biznesowe - Smart Components)"]
        Login["auth/login"]
        Register["auth/register"]
        Resend["auth/resend-verification"]
        Dashboard["dashboard"]
        ErrorPage["error-page (401 / 403 / 404 / 500)"]
    end

    Router --> Login
    Router --> Register
    Router --> Resend
    Router --> Dashboard
    Router --> ErrorPage

    subgraph Shared["shared/ (Reużywalne klocki - Dumb Components & Utils)"]
        AuthLayout["AuthLayout (ng-content)"]
        FormInput["FormInput (Material + computed + control.events)"]
        Social["SocialLogin"]
        Cooldown["useCooldown (DestroyRef + Signal)"]
        Validators["passwordMatchValidator"]
    end

    subgraph Core["core/ (Singletony aplikacyjne, guardy i komunikacja z API)"]
        AuthSvc["AuthService (_currentUser + isAuthenticated)"]
        Guards["authGuard / guestGuard"]
        NotifSvc["NotificationService (MatSnackBar + CustomSnackbar)"]
        Interceptor["authInterceptor (apiUrl + withCredentials + 401/403/500)"]
    end

    Login --> Shared
    Register --> Shared
    Resend --> Shared

    Router --> Guards
    Guards --> AuthSvc
    Login --> Core
    Register --> Core
    Resend --> Core
    Dashboard --> AuthSvc
    ErrorPage --> AuthSvc
```

**Zasada zależności między warstwami:**
- **`core/`** — kod instancjonowany raz na całą aplikację (serwisy singletony, guardy, interceptory, komponenty używane wyłącznie przez serwisy `core/`, stałe i enumy). Nie zależy od `features/` ani `shared/`.
- **`features/`** — niezależne piony biznesowe ładowane leniwie (`loadComponent`). Mogą korzystać z `core/` oraz `shared/`.
- **`shared/`** — generyczne komponenty UI, walidatory i funkcje pomocnicze, całkowicie niezależne od logiki domenowej.

---

## 4. Przepływ danych (Data Flow)

### 4.1. Start aplikacji i ochrona tras (`provideAppInitializer` + Guardy)

```mermaid
sequenceDiagram
    actor User as Użytkownik
    participant Boot as app.config.ts (provideAppInitializer)
    participant Auth as AuthService
    participant API as Backend NestJS (:3000)
    participant Guard as authGuard / guestGuard
    participant Route as Docelowy widok

    User->>Boot: Otwiera aplikację (np. /dashboard)
    Boot->>Auth: initSession()
    alt Jest cookie is_logged_in
        Auth->>API: GET /auth/me (withCredentials: true)
        API-->>Auth: User JSON (lub błąd -> null)
        Auth->>Auth: _currentUser.set(user lub null)
    else Brak cookie
        Auth->>Auth: _currentUser.set(null)
    end
    Boot-->>Guard: Inicjalizacja zakończona, router uruchamia guard
    alt Zalogowany (isAuthenticated() === true)
        Guard-->>Route: Zwraca true -> renderuje Dashboard
    else Niezalogowany
        Guard-->>Route: Zwraca UrlTree /login?returnUrl=/dashboard
    end
```

### 4.2. Proces logowania (współpraca RxJS + Signals)

```mermaid
sequenceDiagram
    actor User as Użytkownik
    participant Login as Login Component
    participant Auth as AuthService (Singleton)
    participant Int as authInterceptor
    participant API as Backend NestJS (:3000)
    participant Dash as Dashboard Component

    User->>Login: Wpisuje email/hasło i klika Zaloguj się
    Login->>Login: Walidacja loginForm, isLoading.set(true)
    Login->>Auth: authService.login(email, password).pipe(finalize, takeUntilDestroyed)
    Auth->>Int: http.post('/auth/login', payload)
    Int->>API: POST http://localhost:3000/auth/login (withCredentials: true)
    API-->>Int: 200 OK + Set-Cookie (HttpOnly JWT + is_logged_in)
    Int-->>Auth: { success: true }

    Note over Auth: switchMap() przełącza strumień na pobranie profilu
    Auth->>Int: http.get('/auth/me')
    Int->>API: GET http://localhost:3000/auth/me (przeglądarka wysyła cookie)
    API-->>Auth: User JSON
    Note over Auth: tap() aktualizuje prywatny sygnał _currentUser.set(user)
    Auth-->>Login: Emisja User w next()

    Note over Login: finalize() zawsze ustawia isLoading.set(false)
    Login->>Login: NotificationService.showSuccess() + odczyt returnUrl
    Login->>Dash: router.navigateByUrl(returnUrl || '/dashboard')
    Dash->>Auth: Odczyt reaktywny przez computed() -> currentUser()
    Dash-->>User: Renderuje "Witaj, <imię>!"
```

---

## 5. Kluczowe mechanizmy zastosowane w projekcie

### 1. Dependency Injection (DI) i Injection Context
W Angularze serwisy (`@Injectable({ providedIn: 'root' })`) są zarządzane przez kontener DI i pobierane przez `inject(...)`. Daje to:
- jedną instancję serwisu w całej aplikacji (singleton) bez ręcznego eksportu zmiennych globalnych,
- łatwe mockowanie zależności w testach (`providers: [...]` w `TestBed`),
- **Injection Context**, dzięki któremu zwykła funkcja jak `useCooldown()` ([cooldown.ts](../src/app/shared/utils/cooldown.ts)) może wywołać `inject(DestroyRef)` i automatycznie posprzątać po sobie w momencie zniszczenia komponentu.

### 2. Zoneless + `OnPush` + Signals
Projekt działa całkowicie bez `zone.js` (`provideZonelessChangeDetection()`). Angular odświeża widok wyłącznie wtedy, gdy:
- zmieni się **Signal** odczytywany w szablonie (lub `computed()`),
- zajdzie zdarzenie DOM podpięte w szablonie (`(click)`, `(ngSubmit)`),
- wyemituje `async` pipe lub jawnie oznaczony strumień.

Dzięki temu model reaktywności jest bardzo zbliżony do Vue 3 — szybki, przewidywalny i precyzyjny.

### 3. Złota zasada: RxJS do zdarzeń i HTTP, Signals do stanu UI
- **RxJS (`Observable`)** obsługuje operacje rozłożone w czasie:
  - łączenie zapytań sekwencyjnych (`switchMap` w `AuthService.login`),
  - efekty uboczne i błędy (`tap`, `catchError`),
  - gwarantowane sprzątanie stanu ładowania (`finalize`),
  - bezpieczne opóźnienie przekierowania (`timer(1500)` w [register.ts](../src/app/features/auth/register/register.ts)),
  - anulowanie subskrypcji przy zniszczeniu komponentu (`takeUntilDestroyed(this.destroyRef)`).
- **Signals** trzymają synchroniczny stan UI (`_currentUser`, `isAuthenticated`, `isLoading`, `errorMessage`, `cooldown.seconds`).
- **Most RxJS ↔ Signals (`@angular/core/rxjs-interop`):** w [input.ts](../src/app/shared/components/input/input.ts) zdarzenia z `FormControl.events` (i `parent.events`) są zamieniane przez `toSignal()` na sygnał, dzięki czemu `errorMessage = computed(...)` działa w pełni reaktywnie nawet w trybie Zoneless.

### 4. Reactive Forms i `NonNullableFormBuilder`
Model formularza, stan pól (`dirty`, `touched`, `valid`, `errors`) i walidacja żyją w TypeScript. Zastosowanie `NonNullableFormBuilder` oraz `getRawValue()` gwarantuje ścisłe typy (np. `string` zamiast `string | null | undefined`), a komponent [FormInput](../src/app/shared/components/input/input.ts) pozostaje generyczny dzięki parametrowi `parentErrorKey = input<string | null>(null)`.

### 5. `InjectionToken` i portale UI (Angular CDK / Material)
[CustomSnackbar](../src/app/core/components/custom-snackbar/custom-snackbar.ts) jest renderowany dynamicznie przez `MatSnackBar.openFromComponent(...)` w overlayu, więc nie otrzymuje danych przez `input()`. Zamiast tego wstrzykuje dane przez token `MAT_SNACK_BAR_DATA` oraz referencję `MatSnackBarRef` do zamknięcia powiadomienia. Identycznie w Angular Material działają modale (`MatDialog`).
