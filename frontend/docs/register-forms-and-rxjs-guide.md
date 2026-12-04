# Jak działa rejestracja w TaskHub — przewodnik po Reactive Forms i RxJS (`pipe` + `subscribe`)

Ten przewodnik tłumaczy krok po kroku mechanizm rejestracji w [register.ts](../src/app/features/auth/register/register.ts) i [register.html](../src/app/features/auth/register/register.html), żebyś zrozumiał:

1. jak w Angularze buduje się i waliduje formularze (**Reactive Forms**),
2. jak działa walidacja całego formularza (np. zgodność haseł) w połączeniu z własnym komponentem `<app-input>`,
3. **po co jest `pipe()` przed `subscribe()`**, jak płynie przez nie odpowiedź z backendu i czy tak pisze się w komercyjnych projektach.

---

## 1. Jak działają Reactive Forms w Angularze (porównanie z Vue)

W Vue formularz to zazwyczaj zwykły obiekt reaktywny (`reactive({ email: '', password: '' })`) spięty z HTML przez `v-model`, a logikę walidacji dopisujesz obok (albo przez VeeValidate / Zod).

W Angularze **Reactive Forms** odwracają myślenie: **źródłem prawdy jest drzewo obiektów w TypeScript** (`FormGroup` i `FormControl`). Każde pole to nie jest sam tekst, lecz obiekt, który automatycznie śledzi cały swój stan:

| Właściwość `FormControl`    | Co oznacza?                                                                                             |
| :-------------------------- | :------------------------------------------------------------------------------------------------------ |
| `.value` / `.getRawValue()` | Aktualna wartość pola (np. `'jan@kowalski.pl'`)                                                         |
| `.valid` / `.invalid`       | Czy pole spełnia wszystkie walidatory                                                                   |
| `.errors`                   | Szczegóły błędów, np. `{ required: true }` albo `{ minlength: { requiredLength: 6, actualLength: 3 } }` |
| `.touched` / `.untouched`   | Czy użytkownik wszedł w pole i z niego wyszedł (_blur_)                                                 |
| `.dirty` / `.pristine`      | Czy użytkownik zmienił wartość pola                                                                     |

### Struktura `registerForm` w naszym projekcie

W [register.ts](../src/app/features/auth/register/register.ts) budujemy formularz przez `NonNullableFormBuilder`:

```ts
protected readonly registerForm = this.fb.group(
  {
    firstName: ['', [Validators.required, Validators.minLength(2), Validators.maxLength(30), Validators.pattern(NAME_REGEX)]],
    lastName: ['', [Validators.required, Validators.minLength(2), Validators.maxLength(50), Validators.pattern(NAME_REGEX)]],
    email: ['', [Validators.required, Validators.email]],
    password: ['', [Validators.required, Validators.minLength(6), Validators.pattern(PASSWORD_REGEX)]],
    confirmPassword: ['', [Validators.required]],
    privacyPolicyAccepted: [false, [Validators.requiredTrue]],
    newsletterAccepted: [false],
  },
  { validators: passwordMatchValidator },
);
```

Każdy wpis ma postać: `nazwaPola: [wartośćPoczątkowa, [tablicaWalidatorów]]`.

```mermaid
flowchart TD
    FG["FormGroup: registerForm (walidator grupowy: passwordMatchValidator)"]
    FG --> C1["firstName: FormControl&lt;string&gt; (required, min 2, max 30, NAME_REGEX)"]
    FG --> C2["lastName: FormControl&lt;string&gt; (required, min 2, max 50, NAME_REGEX)"]
    FG --> C3["email: FormControl&lt;string&gt; (required, email)"]
    FG --> C4["password: FormControl&lt;string&gt; (required, min 6, PASSWORD_REGEX)"]
    FG --> C5["confirmPassword: FormControl&lt;string&gt; (required)"]
    FG --> C6["privacyPolicyAccepted: FormControl&lt;boolean&gt; (requiredTrue)"]
    FG --> C7["newsletterAccepted: FormControl&lt;boolean&gt; (brak walidatorów)"]
```

**Dlaczego `NonNullableFormBuilder` zamiast zwykłego `FormBuilder`?**
Domyślny `FormBuilder` zakłada, że po wywołaniu `.reset()` pole przyjmuje wartość `null`, więc TypeScript daje typ `string | null`. `NonNullableFormBuilder` sprawia, że `.reset()` wraca do wartości początkowej (`''` lub `false`), a `registerForm.getRawValue()` zwraca obiekt o pewnych, czystych typach (`string`, `boolean`) bez konieczności pisania `if (!email || !password)`.

---

## 2. Jak HTML łączy się z formularzem i wyświetla błędy

W [register.html](../src/app/features/auth/register/register.html) używamy trzech powiązań:

1. **Podpięcie całego formularza:**

   ```html
   <form [formGroup]="registerForm" (ngSubmit)="onSubmit()"></form>
   ```
   - `[formGroup]` łączy tag `<form>` z obiektem `registerForm` w TS.
   - `(ngSubmit)` odpala `onSubmit()` po kliknięciu przycisku `type="submit"` lub naciśnięciu Enter (Angular automatycznie wywołuje `preventDefault()`, nie musisz tego robić ręcznie jak `@submit.prevent` w Vue).
   - Przycisk submit ma `[disabled]="registerForm.invalid || isLoading()"` — dopóki choć jedno pole lub walidator grupowy ma błąd, formularza nie da się wysłać.

2. **Podpięcie gotowej kontrolki Angular Material po nazwie (`formControlName`):**

   ```html
   <mat-checkbox formControlName="privacyPolicyAccepted">...</mat-checkbox>
   ```

   Angular sam szuka kontrolki o nazwie `privacyPolicyAccepted` wewnątrz otaczającego `[formGroup]`.

3. **Przekazanie kontrolki do naszego komponentu `<app-input>` (`[control]`):**
   ```html
   <app-input
     [control]="registerForm.controls.confirmPassword"
     label="Potwierdź hasło"
     type="password"
     parentErrorKey="passwordMismatch"
     [customErrors]="confirmPasswordErrors"
   />
   ```
   Przekazujemy cały obiekt `FormControl` jako Signal Input do [FormInput](../src/app/shared/components/input/input.ts), a on wewnątrz podpina go do `<input matInput [formControl]="control()" />`.

### Jak działa walidacja zgodności haseł (`passwordMatchValidator`)?

Pojedyncze pole `confirmPassword` widzi tylko siebie — nie ma dostępu do `password`. Dlatego w [password-match.validator.ts](../src/app/shared/validators/password-match.validator.ts) podpinamy walidator **do całej grupy `registerForm`**, która widzi oba pola naraz:

```ts
export const passwordMatchValidator: ValidatorFn = (
  control: AbstractControl,
): ValidationErrors | null => {
  const password = control.get('password');
  const confirmPassword = control.get('confirmPassword');

  if (!password || !confirmPassword) return null;

  return password.value === confirmPassword.value ? null : { passwordMismatch: true };
};
```

Co dzieje się, gdy wpisujesz hasło w trybie **Zoneless + OnPush**?

```mermaid
flowchart LR
    A["Użytkownik wpisuje znak w password lub confirmPassword"] --> B["FormGroup uruchamia passwordMatchValidator"]
    B --> C["registerForm.errors = { passwordMismatch: true }"]
    C --> D["Emitowane jest zdarzenie na control.parent.events"]
    D --> E["toSignal() w FormInput aktualizuje sygnał controlEvent"]
    E --> F["errorMessage = computed() przelicza tekst błędu"]
    F --> G["Szablon pokazuje &lt;mat-error&gt;Podane hasła nie są identyczne.&lt;/mat-error&gt;"]
```

Dzięki przekazaniu `parentErrorKey="passwordMismatch"` komponent `<app-input>` jest **generyczny** (nie zna nazw pól rejestracji), a dzięki zamianie `control.events` i `control.parent.events` na sygnał przez `toSignal()`, błąd znika natychmiast nawet wtedy, gdy poprawisz pierwsze pole `password`.

---

## 3. Serce tematu: `pipe()` i `subscribe()` w `onSubmit()`

Spójrzmy na fragment odpowiedzialny za wysłanie formularza w [register.ts](../src/app/features/auth/register/register.ts):

```ts
this.authService
  .register({
    email,
    password,
    firstName,
    lastName,
    privacyPolicyAccepted,
    newsletterAccepted,
  })
  .pipe(
    tap((res) => {
      const msg = res.message || 'Konto zostało utworzone pomyślnie! Przekierowanie...';
      this.successMessage.set(msg);
      this.notificationService.showSuccess(msg);
    }),
    finalize(() => this.isLoading.set(false)),
    switchMap(() => timer(1500)),
    takeUntilDestroyed(this.destroyRef),
  )
  .subscribe({
    next: () => {
      this.router.navigate(['/login']);
    },
    error: (err: HttpErrorResponse) => {
      const message = err?.error?.message || 'Wystąpił błąd podczas rejestracji. Spróbuj ponownie.';
      this.errorMessage.set(message);
      this.notificationService.showError(message);
    },
  });
```

### Metafora rurociągu: dlaczego `pipe()` JEST PRZED `subscribe()`?

W Vue/JS przyzwyczaiłeś się do `Promise` (`fetch` / `axios`): gdy wywołasz `axios.post(...)`, zapytanie leci do sieci **natychmiast**.

W Angularze `HttpClient` zwraca **`Observable` (RxJS)**, które jest **leniwe** (działa jak instalacja hydrauliczna przed odkręceniem kranu):

1. **`this.authService.register(...)`** — tworzy _źródło strumienia_ (przepis na zapytanie `POST /auth/register`). **Na tym etapie nic jeszcze nie zostało wysłane do sieci!**
2. **`.pipe(op1, op2, op3, op4)`** — **buduje rurociąg** (taśmę produkcyjną). Dokładasz kolejne stacje, przez które przejdzie odpowiedź z backendu, zanim trafi na sam koniec. Metoda `.pipe()` zwraca nowe, wzbogacone `Observable` — **nadal nic jeszcze nie ruszyło!**
3. **`.subscribe({ next, error })`** — **odkręca kran (przycisk START)**. Dopiero tutaj Angular fizycznie wysyła zapytanie HTTP, a odpowiedź zaczyna płynąć przez wszystkie operatory w `.pipe(...)` aż do `next` (sukces) lub `error` (błąd).

**Dlaczego nie można dać `pipe()` po `subscribe()`?**

- **Technicznie:** `.pipe()` jest metodą na `Observable` i zwraca `Observable`. Natomiast `.subscribe()` uruchamia strumień i zwraca obiekt `Subscription` (uchwyt służący tylko do ewentualnego `.unsubscribe()`), który nie ma metody `.pipe()`.
- **Logicznie:** najpierw musisz złożyć rurociąg, a dopiero potem puścić wodę.

### Czy `pipe()` + `subscribe()` to standardowa praktyka w komercyjnych projektach?

**Tak — to absolutny standard w każdym komercyjnym projekcie Angulara.** Co więcej, dobrą praktyką jest zasada **„gruby `pipe()`, cienki `subscribe()`”**:

- W `pipe()` trzymasz deklaratywny przepływ: transformacje danych (`map`), łączenie zapytań (`switchMap`), czyszczenie spinnera (`finalize`), efekty uboczne (`tap`), obsługę błędów (`catchError`) i zarządzanie czasem życia subskrypcji (`takeUntilDestroyed`).
- W `subscribe()` zostaje tylko ostateczna reakcja końcowa (albo przy pobieraniu danych do widoku w ogóle rezygnuje się z ręcznego `subscribe()` na rzecz `toSignal()` / `httpResource()` / `async` pipe).

### Szybkie porównanie: `Promise` (znane z Vue) vs `Observable` (RxJS w Angularze)

| Cecha              | `Promise` (`async/await`)            | `Observable` (`pipe` + `subscribe`)                            |
| :----------------- | :----------------------------------- | :------------------------------------------------------------- |
| Kiedy startuje?    | Natychmiast przy wywołaniu funkcji   | Dopiero po wywołaniu `.subscribe()`                            |
| Liczba wartości    | Zawsze maksymalnie 1                 | 0, 1 lub wiele w czasie (np. kliknięcia, WebSocket, `timer`)   |
| Anulowanie w locie | Trudne (wymaga `AbortController`)    | Wbudowane — `takeUntilDestroyed` samo przerywa HTTP i `timer`! |
| Łączenie kroków    | `.then().then()` lub kolejne `await` | `.pipe(tap(...), switchMap(...), finalize(...))`               |

---

## 4. Jak płynie kod przez `pipe()` w `register.ts` — 3 scenariusze

Zobacz na diagramie, jak ten sam rurociąg zachowuje się w **trzech różnych sytuacjach**:

```mermaid
flowchart TD
    Start["subscribe() uruchamia POST /auth/register"] --> Api{"Odpowiedź z backendu"}

    Api -->|"Sukces (201 Created)"| Tap["1. tap(res): ustawia successMessage + zielony snackbar"]
    Tap --> FinOk["2. finalize(): isLoading.set(false) - gasi spinner OD RAZU"]
    FinOk --> SwMap["3. switchMap(): startuje timer(1500) - czeka 1,5 s"]
    SwMap --> Destroy{"Czy użytkownik został na stronie przez 1,5 s?"}
    Destroy -->|"Tak"| Next["4. subscribe.next(): router.navigate(['/login'])"]
    Destroy -->|"Nie (kliknął inny link)"| Cancel["takeUntilDestroyed() anuluje timer - brak przekierowania!"]

    Api -->|"Błąd (np. 409 Email zajęty)"| FinErr["finalize(): isLoading.set(false) - ZAWSZE gasi spinner!"]
    FinErr --> Err["subscribe.error(): ustawia errorMessage + czerwony snackbar"]
```

### Co dokładnie robi każdy z 4 operatorów w tym `pipe()`?

1. **`tap((res) => ...)`** — „podgląd” strumienia. Nie zmienia danych płynących dalej, tylko wykonuje efekt uboczny: zapisuje `successMessage` i pokazuje zielony toast w `NotificationService`. Gdy backend zwróci błąd, `tap` zostaje **pominięty**.
2. **`finalize(() => this.isLoading.set(false))`** — odpowiednik bloku `finally` w `try / catch / finally`. Wykona się **zawsze** (czy rejestracja się udała, czy rzuciła błąd, czy została anulowana).
   - _Dlaczego `finalize` stoi PRZED `switchMap(() => timer(1500))`?_ Ponieważ w RxJS `finalize` odpala się wtedy, gdy zakończy się strumień **powyżej niego** (czyli zapytanie HTTP). Dzięki temu spinner na przycisku znika **natychmiast** po odpowiedzi serwera, a nie kręci się jeszcze przez 1,5 sekundy odliczania przed przekierowaniem!
3. **`switchMap(() => timer(1500))`** — przełącza strumień z zakończonego zapytania HTTP na nowy strumień `timer(1500)`, który po 1500 ms wyemituje pojedynczą wartość `0`. Zastępuje niebezpieczny `setTimeout`.
4. **`takeUntilDestroyed(this.destroyRef)`** — **zawsze stawiany na samym końcu `pipe()`**. Nasłuchuje na zniszczenie komponentu `Register` (gdy użytkownik przejdzie na inną podstronę). Jeśli użytkownik sam kliknie „Zaloguj się” albo cofnie stronę w trakcie 1,5-sekundowego odliczania, `takeUntilDestroyed` natychmiast anuluje `timer(1500)` i `router.navigate(['/login'])` już się nie wywoła.

---

## 5. Pięć złotych zasad do zapamiętania

1. **Formularz żyje w TS, nie w HTML** — zawsze używaj `NonNullableFormBuilder` i `getRawValue()`, żeby mieć pełne wsparcie TypeScript.
2. **Walidatory jednego pola → na kontrolce; walidatory wielu pól → na `FormGroup`** (tak jak `passwordMatchValidator`).
3. **Bez `subscribe()` nic nie ruszy** — `HttpClient` zwraca leniwe `Observable`. Jeśli zapomnisz `.subscribe()` (albo `toSignal()`), zapytanie w ogóle nie pojawi się w zakładce Network w DevTools!
4. **Kolejność w `pipe()` ma znaczenie** — dane płyną z góry na dół, a `takeUntilDestroyed()` prawie zawsze powinno być ostatnim operatorem w `pipe()`.
5. **`finalize()` zamiast duplikowania `isLoading.set(false)`** — gwarantuje, że ekran nigdy nie utknie w stanie ładowania.
