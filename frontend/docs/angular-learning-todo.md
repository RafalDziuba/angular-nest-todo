# TaskHub — Lista TO-DO do nauki Angulara i uwagi do projektu

Ten dokument zbiera otwarte zadania w bieżącym kodzie oraz mapę brakujących mechanizmów Angulara, które warto wdrożyć w kolejnych etapach rozwoju **TaskHub** (zwłaszcza przy budowie właściwego modułu zadań To-Do).

> Opis aktualnej architektury, diagramy przepływu danych i słownik Vue ↔ Angular znajdziesz w [angular-project-guide.md](./angular-project-guide.md).
>
> Zadania do zrobienia **przed budową dashboardu** (weryfikacja e-maila, layout, refresh tokeny, reset hasła, „Zapamiętaj mnie”, synchronizacja kart, rate limiting, wspólne typy DTO) są w [pre-dashboard-todo.md](./pre-dashboard-todo.md).

---

## 1. Otwarte uwagi i drobne TODO w obecnym kodzie (moduł Auth)

- [ ] **Usunąć zbędny `timer(1500)` w `register.ts`** — w [register.ts](../src/app/features/auth/register/register.ts) usunąć opóźnienie `switchMap(() => timer(1500))` (i ewentualnie lokalny `successMessage`) i przekierowywać na `/login` od razu po sukcesie (tak jak w `login.ts`), ponieważ globalny toast z `NotificationService` i tak pozostaje widoczny po zmianie trasy.
- [ ] **Social Login (Google / GitHub)** — podpiąć przyciski w [social-login.ts](../src/app/shared/components/social-login/social-login.ts) pod przekierowanie OAuth na backendzie NestJS (lub usunąć, jeśli nie będzie używane).
- [ ] **Rozszerzenie testów jednostkowych dla istniejącego kodu** (testy `AuthService` i `authInterceptor` są w [pre-dashboard-todo.md](./pre-dashboard-todo.md)) — dopisać testy w Vitest dla:
  - `useCooldown` (fake timers w Vitest + czyszczenie `DestroyRef`),
  - `ErrorPage` (mapowanie kodów `401`, `403`, `404`, `500` i nieznanych).
- [ ] **Decyzja co do `CustomSnackbar`** — zostawić [custom-snackbar.ts](../src/app/core/components/custom-snackbar/custom-snackbar.ts) jeśli potrzebne są ikony statusu i przycisk `X`, albo uprościć [notification.service.ts](../src/app/core/services/notification.service.ts) do zwykłego `snackBar.open(message, 'Zamknij', config)`.

---

## 2. Mechanizmy Angulara do przećwiczenia — Plan rozbudowy TaskHub

### Etap A — Fundamenty (idealne na start modułu `features/tasks/`)

- [ ] **Nowy Control Flow: `@for` (z obowiązkowym `track`), `@empty` oraz `@switch`**
  - *Cel:* wyświetlenie listy zadań To-Do (`@for (task of tasks(); track task.id)`), stanu pustej listy (`@empty`) oraz ikony/etykiety statusu lub priorytetu (`@switch`).
- [ ] **Komunikacja dziecko → rodzic i 2-way binding: `output()` oraz `model()`**
  - *Cel:* wydzielenie komponentu prezentacyjnego karty zadania (`TaskCard`), który dostaje `task = input.required<Task>()`, emituje zdarzenia przez `deleted = output<string>()` (odpowiednik `defineEmits` z Vue) i obsługuje np. zaznaczenie/checkbox przez `completed = model<boolean>(false)` (odpowiednik `defineModel` / `v-model`, w szablonie `[(completed)]="..."`).
- [ ] **Reaktywność zaawansowana: `effect()` i `linkedSignal()`**
  - *Cel:*
    - `effect()` (jak `watchEffect` w Vue) — np. automatyczny zapis wybranych filtrów/sortowania do `localStorage`.
    - `linkedSignal()` — sygnał zapisywalny automatycznie resetujący się przy zmianie źródła (np. numer strony paginacji wracający do `1`, gdy zmieni się fraza wyszukiwania lub kategoria).
- [ ] **Deklaratywne pobieranie danych: `httpResource()` / `resource()` + komentarz porównawczy innych wzorców GET**
  - *Cel:* użyć nowego API Angulara (19–21) `httpResource()` przy najbliższym zapytaniu `GET` (np. `GET /tasks`), korzystając z `.value()`, `.isLoading()`, `.error()`, `.reload()`.
  - *Dodatkowo (edukacyjnie):* bezpośrednio w komentarzu przy tym pierwszym `GET` dopisać krótkie przykłady, jak wyglądałoby to samo zapytanie w pozostałych popularnych wzorcach (`HttpClient` + `toSignal()`, serwis-fasada z `signal`, `@tanstack/angular-query`), żeby mieć ściągawkę porównawczą w kodzie.
- [ ] **Pipes (wbudowane i własne `@Pipe`)**
  - *Cel:* użycie `DatePipe` dla terminów zadań oraz napisanie własnego czystego pipe'a (np. `DueDatePipe` wyświetlającego „za 2 dni”, „dzisiaj”, „po terminie”).
- [ ] **Własne Dyrektywy (`@Directive`) i `hostDirectives`**
  - *Cel:* napisanie 1–2 dyrektyw atrybutowych (np. `appAutoFocus` dla inputu w modalu lub `appClickOutside` dla dropdownu filtrów) oraz wypróbowanie kompozycji zachowań przez `hostDirectives`.
- [ ] **Wyszukiwarka na bazie RxJS Interop (`toSignal` + `debounceTime` + `distinctUntilChanged`)**
  - *Cel:* połączenie `searchControl.valueChanges` z operatorami `debounceTime(300)` i `distinctUntilChanged()` oraz konwersja do sygnału przez `toSignal(..., { initialValue: '' })`.

---

### Etap B — Wzorce komercyjne (rozbudowa funkcji zadań i formularzy)

- [ ] **Architektura Smart vs Dumb + zagnieżdżony Routing (`children` / `loadChildren`)**
  - *Cel:* wydzielenie osobnego pliku `features/tasks/tasks.routes.ts` podpiętego w [app.routes.ts](../src/app/app.routes.ts) przez `loadChildren`, zagnieżdżony `<router-outlet />` w layoutcie po zalogowaniu (sidebar + nawigacja) oraz trasa szczegółów `/tasks/:id` z odczytem parametru `:id` jako `input.required<string>()` (dzięki już włączonemu `withComponentInputBinding()`).
- [ ] **Guard `CanDeactivateFn`**
  - *Cel:* zabezpieczenie formularza edycji zadania przed przypadkowym wyjściem przy niezapisanych zmianach (`form.dirty`).
- [ ] **Wszystkie 4 operatory spłaszczające RxJS + `combineLatest`**
  - *Cel:* świadome użycie i utrwalenie różnic (klasyk na rekrutacjach Angular!):
    - `switchMap` — wyszukiwanie / pobieranie (anuluje poprzednie żądanie),
    - `exhaustMap` — obsługa submitu / logowania (ignoruje kolejne kliknięcia, dopóki trwa bieżące żądanie),
    - `concatMap` — zapis kolejności zadań (wykonuje żądania jedno po drugim),
    - `mergeMap` — równoległe akcje niezależne (np. masowe usuwanie zaznaczonych zadań),
    - `combineLatest` — łączenie wielu strumieni (np. filtrów i parametrów trasy).
- [ ] **Zaawansowane formularze: `FormArray`, `MatDialog`, walidator asynchroniczny, `ControlValueAccessor`**
  - *Cel:*
    - Okno tworzenia/edycji zadania otwierane przez `MatDialog` (`MAT_DIALOG_DATA`, `MatDialogRef`).
    - `FormArray` do dynamicznej listy podzadań (checklisty) lub tagów.
    - Własny `AsyncValidatorFn` (np. sprawdzanie na backendzie, czy email/nazwa projektu jest już zajęta — z debouncingiem).
    - Napisanie jednego własnego komponentu implementującego `ControlValueAccessor` (np. selektor priorytetu `Low / Medium / High`), żeby zrozumieć, jak działają natywne kontrolki z `formControlName`.
    - *(Opcjonalnie)* Zapoznanie się z eksperymentalnymi **Signal Forms** w Angular 21.
- [ ] **Zapytania o widok i cykl życia: `viewChild()`, `contentChild()`, `afterNextRender()`, `host`**
  - *Cel:* użycie `viewChild<ElementRef>(...)` (odpowiednik `useTemplateRef` z Vue), `afterNextRender()` do operacji na DOM oraz właściwości `host: { ... }` w `@Component` zamiast zbędnych wrapperów `<div>`.
- [ ] **Optymalizacja szablonów: `@defer` (Deferrable Views) i `NgOptimizedImage`**
  - *Cel:* leniwe załadowanie cięższego widoku na poziomie HTML (np. `@defer (on viewport) { <app-tasks-stats /> } @placeholder { ... } @loading { ... }`) oraz użycie dyrektywy `ngSrc` (`NgOptimizedImage`) dla grafik.

---

### Etap C — Poziom komercyjny / Enterprise

- [ ] **Zaimplementować NgRx SignalStore, gdy projekt się rozrośnie**
  - *Krok 1 (mniejszy projekt):* Wzorzec **Facade / Service with Signals** dla `TasksService` (prywatne sygnały stanu + publiczne `.asReadonly()` + `computed()` selektory).
  - *Krok 2 (rozbudowa projektu):* Wdrożyć **`@ngrx/signals` (NgRx SignalStore)** (`signalStore`, `withState`, `withComputed`, `withMethods`, `rxMethod`) — obecnie najpopularniejsze nowoczesne rozwiązanie w projektach komercyjnych i najbliższe mentalnie Pinii z Vue.
  - *Krok 3 (teoria / rekrutacje):* Zapoznać się koncepcyjnie z klasycznym **NgRx Store** (Actions, Reducers, Effects, Selectors), bo wciąż występuje w dużych projektach enterprise.
- [ ] **Automatyczne testy E2E (Playwright)**
  - *Cel:* dodać **Playwright** (obecnie najpopularniejsze narzędzie E2E w komercyjnym Angularze — szybkie, wspiera równoległe przeglądarki, ma świetny trace viewer; alternatywą jest Cypress) i napisać scenariusze E2E m.in. dla logowania, rejestracji, guardów tras oraz CRUD zadań.
- [ ] **Automatyzacja jakości (Husky, `lint-staged`, CI przy PR)**
  - *Pre-commit (`husky` + `lint-staged`):* automatyczne uruchamianie `eslint --fix` i `prettier --check` tylko na zmodyfikowanych plikach przed każdym commitem (opcjonalnie `commitlint` do pilnowania formatu Conventional Commits, np. `feat:`, `fix:`).
  - *CI na GitHub Actions (przy push / wystawieniu PR):* workflow uruchamiający `npm run lint`, `npm test`, `npm run build` i testy E2E Playwright jako wymagany check przed mergem PR.
  - *Dobre praktyki repozytorium:* szablon PR (`.github/PULL_REQUEST_TEMPLATE.md`) oraz automatyczne aktualizacje zależności (Dependabot / Renovate).
- [ ] **Testowanie zaawansowane (Vitest + Angular Material Harnesses)**
  - *Cel:* testy komponentów z użyciem `TestbedHarnessEnvironment` (np. `MatInputHarness`, `MatButtonHarness`, `MatDialogHarness`) zamiast kruchych selektorów CSS.
- [ ] **Globalna obsługa błędów (`ErrorHandler`)**
  - *Cel:* własna implementacja `ErrorHandler` przechwytująca nieobsłużone wyjątki JS (z logowaniem i przyjaznym komunikatem dla użytkownika).
- [ ] **Internacjonalizacja (i18n)**
  - *Cel:* wdrożenie wielojęzyczności (PL / EN) za pomocą `@jsverse/transloco` (bardzo popularne w komercji, wspiera zmianę języka w locie) lub oficjalnego `@angular/localize`.
- [ ] **Angular CDK i Dostępność (a11y)**
  - *Cel:* np. tablica Kanban z przeciąganiem zadań przez `@angular/cdk/drag-drop`, obsługa nawigacji klawiaturą i atrybutów ARIA (wspierana już przez reguły `templateAccessibility` w [eslint.config.js](../eslint.config.js)).
- [ ] **Architektura na większą skalę (opcjonalnie na koniec)**
  - *Cel:* reguły granic modułów w ESLint (blokujące np. importy z `features/` w `shared/` lub `core/`), zapoznanie z **Nx** (monorepo pozwalające współdzielić typy DTO między tym frontendem a Twoim backendem **NestJS**) oraz **SSR + Incremental Hydration**.
