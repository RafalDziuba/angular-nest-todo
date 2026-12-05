# Access token + refresh token w TaskHub: poradnik krok po kroku

Ten poradnik prowadzi przez wdrożenie pary tokenów **access + refresh** w naszym backendzie (NestJS + TypeORM + SQLite) i podpięcie jej we frontendzie (Angular). Jest pisany z myślą o kimś, kto dopiero uczy się backendu, więc przy każdym kroku wyjaśnia nie tylko *co* wpisać, ale też *dlaczego*.

Realizuje punkty **3** (odświeżanie tokenów) i **4** (obsługa wygaśnięcia sesji) z [pre-dashboard-todo.md](../../frontend/docs/pre-dashboard-todo.md).

> **Kod z tego poradnika został sprawdzony** na kopii projektu: backend kompiluje się i przechodzi ESLint, a 30 scenariuszy (logowanie, wygaśnięcie, odświeżenie, rotacja, wykrycie kradzieży, wylogowanie, kilka urządzeń, wyścig) zachowuje się tak, jak opisano niżej. Frontend się buduje, a nowe testy interceptora przechodzą (13/13 razem z istniejącymi).

## Spis treści

**Część I: zrozumienie**
1. [Jak to działa teraz](#1-jak-to-działa-teraz)
2. [Dwa tokeny, dwie role](#2-dwa-tokeny-dwie-role)
3. [Rotacja i wykrywanie kradzieży](#3-rotacja-i-wykrywanie-kradzieży)
4. [Cały przepływ na diagramie](#4-cały-przepływ-na-diagramie)
5. [Decyzje projektowe](#5-decyzje-projektowe-dlaczego-tak-a-nie-inaczej)

**Część II: backend**
- [Mapa zmian](#mapa-zmian-w-backendzie)
- [Krok 1: konfiguracja](#krok-1-konfiguracja-w-jednym-miejscu)
- [Krok 2: encja Session](#krok-2-encja-session-tabela-sessions)
- [Krok 3: komunikaty i kody błędów](#krok-3-komunikaty-i-kody-błędów)
- [Krok 4: SessionService](#krok-4-sessionservice-serce-mechanizmu)
- [Krok 5: rejestracja w module](#krok-5-rejestracja-w-module-i-krótszy-access-token)
- [Krok 6: AuthService](#krok-6-authservice-logowanie-tworzy-sesję)
- [Krok 7: ciasteczka](#krok-7-ciasteczka-w-jednym-miejscu)
- [Krok 8: kontroler](#krok-8-kontroler-login-refresh-logout)
- [Krok 9: guard](#krok-9-guard-osobny-kod-dla-wygasłego-tokena)
- [Krok 10: test ręczny backendu](#krok-10-test-ręczny-backendu)

**Część III: frontend**
- [Krok 11: AuthService.refresh()](#krok-11-authservicerefresh)
- [Krok 12: interceptor](#krok-12-interceptor-z-odświeżaniem)
- [Krok 13: kody błędów](#krok-13-nowe-kody-błędów-we-frontendzie)
- [Krok 14: testy](#krok-14-testy-interceptora-vitest)
- [Krok 15: test w przeglądarce](#krok-15-test-całości-w-przeglądarce)

**Część IV**
- [Pułapki i ograniczenia](#pułapki-i-ograniczenia)
- [Co dalej](#co-dalej-rozszerzenia)
- [Checklista](#checklista)

---

# Część I: zrozumienie

## 1. Jak to działa teraz

| Krok | Plik | Co się dzieje |
| :--- | :--- | :--- |
| `POST /auth/login` | [auth.service.ts](../src/auth/auth.service.ts) | Sprawdza hasło i podpisuje **jeden JWT ważny 24h** (`expiresIn: '1d'` w [auth.module.ts](../src/auth/auth.module.ts)). |
| | [auth.controller.ts](../src/auth/auth.controller.ts) | Ustawia ciasteczka `access_token` (HttpOnly, 24h) i `is_logged_in` (jawne, 24h). |
| `GET /auth/me` | [auth.guard.ts](../src/auth/auth.guard.ts) | Czyta `access_token`, weryfikuje podpis, wkłada dane do `request.user`. |
| `POST /auth/logout` | [auth.controller.ts](../src/auth/auth.controller.ts) | **Tylko czyści ciasteczka** w tej przeglądarce. |

Problemy:

1. **Skradzionego tokena nie da się unieważnić.** Wylogowanie kasuje ciasteczko u Ciebie, ale kopia tokena (np. przechwycona przez złośliwe rozszerzenie) działa dalej przez 24h. Backend nie ma gdzie zapisać, że token jest „zablokowany”.
2. **Po 24h użytkownik wylatuje w trakcie pracy** i traci to, co robił.
3. **Nie wiemy, gdzie użytkownik jest zalogowany**, więc nie da się zrobić „wyloguj mnie z telefonu”.

Mamy dylemat: krótki token jest bezpieczny, ale wymusza częste logowanie. Długi jest wygodny, ale niebezpieczny. Rozwiązanie: **dwa tokeny o różnych rolach**.

## 2. Dwa tokeny, dwie role

|  | Access token | Refresh token |
| :--- | :--- | :--- |
| **Do czego** | Potwierdza tożsamość przy **każdym** zapytaniu do API | Służy **tylko** do zdobycia nowego access tokena |
| **Format** | JWT (podpisany JSON) | Losowy ciąg `idSesji.sekret` |
| **Czas życia** | 15 minut | 7 dni, przedłużane przy każdym odświeżeniu |
| **Ciasteczko** | `access_token`, HttpOnly, `path: '/'` | `refresh_token`, HttpOnly, `path: '/auth'` |
| **Jak backend go sprawdza** | Matematycznie (podpis), **bez bazy danych** | Szuka sesji **w bazie** (tabela `sessions`) |
| **Czy da się go unieważnić** | Nie, ale wygasa sam po 15 min | Tak, wystarczy usunąć wiersz z bazy |

Analogia: access token to **bilet na jeden przejazd**, który pokazujesz każdemu kontrolerowi. Refresh token to **karta miejska** trzymana w portfelu: pokazujesz ją tylko w kasie (`/auth/refresh`), żeby dostać nowy bilet. Zgubiony bilet jest wart najwyżej 15 minut jazdy, a kartę miejską można zablokować w systemie.

**Stateless vs stateful** (dwa pojęcia, które warto znać):

- Access token jest **bezstanowy** (*stateless*): backend nie musi niczego pamiętać, bo wszystko, czego potrzebuje (id użytkownika, data wygaśnięcia), jest w tokenie i jest chronione podpisem. To szybkie, bo nie ma zapytania do bazy przy każdym requeście.
- Refresh token jest **stanowy** (*stateful*): backend trzyma o nim informację w bazie. To wolniejsze, ale używamy go rzadko (raz na 15 minut), a w zamian możemy go w każdej chwili unieważnić.

## 3. Rotacja i wykrywanie kradzieży

**Rotacja** oznacza, że każde użycie refresh tokena wymienia go na nowy, a stary przestaje działać. Daje to zabezpieczenie gratis: jeśli ktoś ukradnie refresh token, prędzej czy później **ten sam token zostanie użyty dwa razy** (raz przez Ciebie, raz przez złodzieja). Backend to zauważy.

| Godzina | Kto | Co robi | Co robi backend |
| :--- | :--- | :--- | :--- |
| 10:00 | Ty | Logujesz się | Tworzy sesję, daje token **R1** |
| 10:05 | Złodziej | Kopiuje R1 | Nic o tym nie wie |
| 10:15 | Ty | Odświeżasz sesję tokenem R1 | R1 pasuje, wymienia go na **R2** |
| 10:20 | Złodziej | Próbuje odświeżyć tokenem R1 | Sesja istnieje, ale R1 to **stary** token, czyli **kradzież**. Usuwa całą sesję. |
| 10:30 | Ty | Odświeżasz tokenem R2 | Sesji już nie ma: 401, musisz się zalogować |

Jeśli złodziej będzie szybszy, kolejność się odwróci (on dostanie R2, a Ty wpadniesz na „stary” R1), ale efekt będzie ten sam: sesja zginie i złodziej też zostanie odcięty. Backend **nie wie, kto jest właścicielem, a kto złodziejem**, więc kończy sesję obu. Użytkownik loguje się ponownie, złodziej nie zna hasła.

## 4. Cały przepływ na diagramie

```mermaid
sequenceDiagram
    participant B as Przeglądarka (Angular)
    participant API as Backend (NestJS)
    participant DB as Baza (tabela sessions)

    Note over B,DB: Logowanie
    B->>API: POST /auth/login {email, hasło}
    API->>DB: INSERT sesja (hash sekretu, wygasa za 7 dni)
    API-->>B: Set-Cookie: access_token (15 min), refresh_token (7 dni), is_logged_in

    Note over B,DB: Zwykła praca (przez 15 minut)
    B->>API: GET /tasks (ciasteczko access_token)
    API-->>B: 200 (sprawdzony tylko podpis JWT, bez bazy)

    Note over B,DB: Access token wygasł
    B->>API: GET /tasks
    API-->>B: 401
    B->>API: POST /auth/refresh (ciasteczko refresh_token)
    API->>DB: Znajdź sesję, porównaj hash, zapisz nowy hash
    API-->>B: 200 + nowe ciasteczka
    B->>API: GET /tasks (ponowienie)
    API-->>B: 200 (użytkownik niczego nie zauważył)

    Note over B,DB: Wylogowanie
    B->>API: POST /auth/logout (ciasteczko refresh_token)
    API->>DB: DELETE sesja
    API-->>B: Czyszczenie ciasteczek
```

## 5. Decyzje projektowe (dlaczego tak, a nie inaczej)

W internecie znajdziesz wiele wariantów tego mechanizmu. Oto wybory dla TaskHub z uzasadnieniem:

**5.1. Refresh token to losowy ciąg, a nie JWT.**
JWT przydaje się wtedy, gdy chcemy sprawdzić token *bez* zaglądania do bazy. Refresh token i tak sprawdzamy w bazie (inaczej nie dałoby się go unieważnić), więc informacje zapisane w JWT nic nam nie dają. Losowy ciąg jest prostszy i nie wymaga drugiego sekretu w `.env`.

**5.2. W bazie trzymamy hash SHA-256, a nie token i nie bcrypt.**
- *Dlaczego hash, a nie sam token?* Gdyby ktoś wykradł plik `db.sqlite`, mógłby od razu przejąć wszystkie sesje. Z hasha nie da się odtworzyć tokena. To ta sama zasada co przy hasłach.
- *Dlaczego SHA-256, a nie bcrypt jak przy hasłach?* bcrypt jest celowo **wolny**, bo hasła wymyślają ludzie i da się je zgadywać ze słownika. Nasz sekret to 256 losowych bitów, więc zgadywanie jest niemożliwe niezależnie od szybkości funkcji, a SHA-256 jest szybki.
- *Częsta pułapka z tutoriali:* bcrypt bierze pod uwagę **tylko pierwsze 72 bajty** tekstu. Dwa różne refresh tokeny w formacie JWT tego samego użytkownika mają identyczny początek (nagłówek i początek danych), więc `bcrypt.compare()` uzna je za **ten sam token**. Z SHA-256 tego problemu nie ma.

**5.3. Osobna tabela `sessions`, a nie kolumna w `users`.**
Jedna kolumna `refreshTokenHash` w tabeli `users` oznacza jedno urządzenie: zalogowanie na telefonie wylogowałoby laptopa. Osobna tabela daje **jeden wiersz na urządzenie**, a w przyszłości łatwe „wyloguj ze wszystkich urządzeń” (`DELETE ... WHERE userId = ?`).

**5.4. Format tokena: `idSesji.sekret`.**
Id pozwala szybko znaleźć wiersz po kluczu głównym. Pozwala też **wykryć kradzież**: sesja o tym id istnieje, a sekret nie pasuje, więc ktoś użył starego tokena. Gdybyśmy szukali tylko po hashu, stary token po prostu „nie zostałby znaleziony” i nie wiedzielibyśmy, czyja to była sesja.

**5.5. Ciasteczko `refresh_token` ma `path: '/auth'`, a nie `'/auth/refresh'` (jak w TODO).**
Przeglądarka wysyła ciasteczko tylko do adresów zaczynających się od jego `path`. Token jest potrzebny w dwóch miejscach: `/auth/refresh` i `/auth/logout` (żeby usunąć sesję z bazy). `'/auth'` obejmuje oba, a refresh token nadal nie leci przy zapytaniach do `/tasks` itd.

**5.6. Czasy życia jako liczby w stałych.**
W `@nestjs/jwt` v11 opcja `expiresIn` przyjmuje liczbę (sekundy) albo tekst w konkretnym formacie (`'15m'`). Zwykły `string` z `ConfigService` nie przejdzie kompilacji TypeScriptu, a liczba ze stałej działa od razu. Przeniesienie do `.env` to dobre ćwiczenie na później (z `Number(...)`).

**5.7. Sesja „przesuwna” (*sliding*): 7 dni od ostatniego odświeżenia.**
Każde odświeżenie przedłuża sesję o kolejne 7 dni, więc aktywny użytkownik nigdy nie jest wylogowywany. Alternatywa to sesja „bezwzględna” (*absolute*): np. maksymalnie 30 dni od logowania, potem trzeba podać hasło. Zmiana sprowadza się do jednej linii (patrz [Co dalej](#co-dalej-rozszerzenia)).

---

# Część II: backend

## Mapa zmian w backendzie

| Plik | Status | Co się zmienia |
| :--- | :--- | :--- |
| `src/auth/auth.config.ts` | **nowy** | Stałe: czasy życia, nazwy i opcje ciasteczek |
| `src/auth/session.entity.ts` | **nowy** | Tabela `sessions` |
| `src/auth/session.service.ts` | **nowy** | Tworzenie, rotacja i unieważnianie sesji |
| `src/auth/auth.cookies.ts` | **nowy** | Ustawianie i czyszczenie ciasteczek |
| [auth.constants.ts](../src/auth/auth.constants.ts) | zmiana | Nowe komunikaty i kody błędów |
| [auth.module.ts](../src/auth/auth.module.ts) | zmiana | Rejestracja `Session` i `SessionService`, access token 15 min |
| [auth.service.ts](../src/auth/auth.service.ts) | zmiana | Logowanie tworzy sesję; metody `refresh()` i `logout()` |
| [auth.controller.ts](../src/auth/auth.controller.ts) | zmiana | Nowy endpoint `POST /auth/refresh`, nowe `login` i `logout` |
| [auth.guard.ts](../src/auth/auth.guard.ts) | zmiana | Kod `ACCESS_TOKEN_EXPIRED` |

**Zanim zaczniesz:**

```powershell
git switch -c feat-refresh-tokens
```

Uruchom backend w trybie obserwowania zmian (`npm run start:dev` w folderze `backend`), żeby od razu widzieć błędy kompilacji. Między krokiem 6 a 8 kompilator będzie zgłaszał błędy w kontrolerze. To normalne: znikną po kroku 8.

---

## Krok 1: konfiguracja w jednym miejscu

Utwórz **`src/auth/auth.config.ts`**:

```ts
import type { CookieOptions } from 'express';

// Czas życia access tokena (JWT). Na czas testów możesz ustawić np. 20 sekund.
export const ACCESS_TOKEN_TTL_SECONDS = 15 * 60; // 15 minut
export const ACCESS_TOKEN_TTL_MS = ACCESS_TOKEN_TTL_SECONDS * 1000;

// Czas życia refresh tokena (czyli całej sesji, jeśli użytkownik nic nie robi).
export const REFRESH_TOKEN_TTL_DAYS = 7;
export const REFRESH_TOKEN_TTL_MS =
  REFRESH_TOKEN_TTL_DAYS * 24 * 60 * 60 * 1000;

export const COOKIE_NAMES = {
  ACCESS_TOKEN: 'access_token',
  REFRESH_TOKEN: 'refresh_token',
  IS_LOGGED_IN: 'is_logged_in',
} as const;

// Ciasteczko refresh_token jest wysyłane przez przeglądarkę tylko do adresów /auth/*
// (potrzebują go /auth/refresh i /auth/logout), a nie przy każdym zapytaniu do API.
export const REFRESH_TOKEN_COOKIE_PATH = '/auth';

// Wspólne opcje wszystkich ciasteczek. Na produkcji: secure: true (tylko HTTPS).
export const BASE_COOKIE_OPTIONS: CookieOptions = {
  secure: false,
  sameSite: 'lax',
};
```

**Co tu jest ważne:**

- **TTL** (*time to live*) to czas życia. Trzymamy go w dwóch jednostkach, bo biblioteka JWT liczy w **sekundach**, a Express (`maxAge` ciasteczka) w **milisekundach**. Pomylenie jednostek to klasyczny błąd: ciasteczko żyjące 900 ms zamiast 15 minut.
- **`as const`** mówi TypeScriptowi: „te wartości się nie zmienią”. Dzięki temu typ `COOKIE_NAMES.ACCESS_TOKEN` to dokładnie `'access_token'`, a nie dowolny `string`.
- Nazwy ciasteczek w jednym miejscu chronią przed literówką typu `acess_token` w jednym z pięciu plików.

## Krok 2: encja Session (tabela `sessions`)

**Encja** w TypeORM to klasa opisująca tabelę w bazie: każda właściwość z dekoratorem `@Column` to kolumna, a każdy obiekt tej klasy to jeden wiersz.

Utwórz **`src/auth/session.entity.ts`**:

```ts
import {
  Entity,
  PrimaryGeneratedColumn,
  Column,
  CreateDateColumn,
  UpdateDateColumn,
  ManyToOne,
  JoinColumn,
} from 'typeorm';
import { User } from './user.entity';

// Jeden wiersz = jedna zalogowana przeglądarka / urządzenie.
// Użytkownik zalogowany na laptopie i telefonie ma dwa wiersze.
@Entity('sessions')
export class Session {
  // UUID zamiast 1, 2, 3...: id jest częścią refresh tokena, więc nie może być łatwe do zgadnięcia
  @PrimaryGeneratedColumn('uuid')
  id: string;

  // Relacja wiele-do-jednego: wiele sesji należy do jednego użytkownika.
  // onDelete: 'CASCADE' – usunięcie użytkownika usuwa też jego sesje.
  @ManyToOne(() => User, { onDelete: 'CASCADE' })
  @JoinColumn({ name: 'userId' })
  user: User;

  // Ta sama kolumna co wyżej, ale jako zwykła liczba: wygodna przy zapisie i w zapytaniach
  @Column()
  userId: number;

  // SHA-256 sekretu z refresh tokena (64 znaki hex). Samego tokena NIGDY nie zapisujemy.
  @Column({ type: 'varchar', length: 64 })
  tokenHash: string;

  @Column({ type: 'datetime' })
  expiresAt: Date;

  @CreateDateColumn()
  createdAt: Date;

  // TypeORM aktualizuje tę datę sam przy każdej zmianie wiersza (czyli przy każdym odświeżeniu)
  @UpdateDateColumn()
  updatedAt: Date;
}
```

**Słowniczek dekoratorów:**

| Dekorator | Co robi |
| :--- | :--- |
| `@Entity('sessions')` | Ta klasa to tabela o nazwie `sessions` |
| `@PrimaryGeneratedColumn('uuid')` | Klucz główny generowany automatycznie jako UUID, np. `060086ab-06f9-4aeb-a345-5bf6190d61f6` |
| `@ManyToOne(() => User)` | Relacja: wiele sesji, jeden użytkownik. W bazie powstaje klucz obcy (*foreign key*) do tabeli `users` |
| `@JoinColumn({ name: 'userId' })` | Kolumna z kluczem obcym ma się nazywać `userId` (ta sama, którą deklarujemy niżej przez `@Column()`) |
| `@CreateDateColumn()` / `@UpdateDateColumn()` | Daty utworzenia i ostatniej zmiany wypełniane automatycznie |

**Dlaczego `user` i `userId` jednocześnie?** To dwa „widoki” tej samej kolumny. `userId` (liczba) wystarcza przy zapisie (`create({ userId: 5 })`) i w warunkach (`delete({ userId: 5 })`). `user` (cały obiekt) przydaje się, gdy chcemy pobrać sesję razem z danymi użytkownika (`relations: { user: true }`).

**Skąd tabela się weźmie?** W [app.module.ts](../src/app.module.ts) jest `synchronize: true` i wzorzec `entities: [__dirname + '/**/*.entity{.ts,.js}']`. TypeORM przy starcie sam znajdzie nowy plik `*.entity.ts` i utworzy tabelę. Po restarcie backendu możesz ją obejrzeć w `db.sqlite` (np. w IntelliJ: *Database → + → Data Source → SQLite*, albo w programie *DB Browser for SQLite*).

> `synchronize: true` jest wygodne podczas nauki, ale na produkcji się go nie używa, bo potrafi skasować dane przy zmianie encji. Tam stosuje się **migracje** (`typeorm migration:generate`).

## Krok 3: komunikaty i kody błędów

W [auth.constants.ts](../src/auth/auth.constants.ts) dopisz pod `INVALID_TOKEN`:

```ts
  ACCESS_TOKEN_EXPIRED: 'Token dostępu wygasł.',
  NO_REFRESH_TOKEN: 'Brak tokenu odświeżania. Zaloguj się ponownie.',
  INVALID_REFRESH_TOKEN:
    'Nieprawidłowy token odświeżania. Zaloguj się ponownie.',
  REFRESH_TOKEN_EXPIRED: 'Sesja wygasła. Zaloguj się ponownie.',
  REFRESH_TOKEN_REUSED:
    'Wykryto ponowne użycie tokenu odświeżania. Ze względów bezpieczeństwa sesja została zakończona.',
```

A przed `LOGOUT_SUMMARY` opisy do Swaggera:

```ts
  REFRESH_SUMMARY:
    'Odświeżenie sesji (wymiana refresh tokena na nową parę tokenów)',
  REFRESH_OK_DESC:
    'Sesja odświeżona: ustawia nowe ciasteczka access_token i refresh_token.',
  REFRESH_UNAUTHORIZED_DESC:
    'Brak, nieprawidłowy, wygasły lub ponownie użyty refresh token.',
```

Przy okazji zaktualizuj dwa istniejące opisy, żeby dokumentacja nie kłamała:

```ts
  LOGIN_OK_DESC:
    'Pomyślne logowanie (ustawia ciasteczka access_token, refresh_token i is_logged_in).',
  LOGOUT_OK_DESC:
    'Pomyślne wylogowanie (usuwa sesję z bazy i czyści ciasteczka).',
```

**Znaczenie kodów** (frontend dostaje je w polu `code` odpowiedzi):

| Kod | Kiedy | Co powinien zrobić frontend |
| :--- | :--- | :--- |
| `NO_TOKEN` | Brak ciasteczka `access_token` (np. przeglądarka usunęła je po 15 min) | Odświeżyć sesję |
| `ACCESS_TOKEN_EXPIRED` | Token jest, ale przeterminowany | Odświeżyć sesję |
| `INVALID_TOKEN` | Zły podpis, uszkodzony token | Spróbować odświeżyć; jeśli się nie uda, wylogować |
| `NO_REFRESH_TOKEN` | `/auth/refresh` bez ciasteczka | Wylogować |
| `INVALID_REFRESH_TOKEN` | Token w złym formacie albo sesja nie istnieje | Wylogować |
| `REFRESH_TOKEN_EXPIRED` | Sesja minęła (7 dni bez aktywności) | Wylogować |
| `REFRESH_TOKEN_REUSED` | Użyto starego tokena: możliwa kradzież | Wylogować (backend już zakończył sesję) |

## Krok 4: SessionService, serce mechanizmu

Cała logika tokenów trafia do osobnego serwisu. `AuthService` zostaje przy tym, czym się zajmował (rejestracja, weryfikacja e-maila, sprawdzanie hasła), a `SessionService` odpowiada za sesje. To zasada **jednej odpowiedzialności** (*single responsibility*): łatwiej czytać, łatwiej testować.

Budujemy go w czterech podkrokach.

### 4.1. Szkielet i funkcje pomocnicze

Utwórz **`src/auth/session.service.ts`**:

```ts
import { Injectable, Logger, UnauthorizedException } from '@nestjs/common';
import { InjectRepository } from '@nestjs/typeorm';
import { JwtService } from '@nestjs/jwt';
import { LessThan, Repository } from 'typeorm';
import * as crypto from 'crypto';
import { Session } from './session.entity';
import { User } from './user.entity';
import { AUTH_MESSAGES } from './auth.constants';
import { REFRESH_TOKEN_TTL_MS } from './auth.config';

export interface AuthTokens {
  accessToken: string;
  refreshToken: string;
}

type RefreshErrorCode =
  | 'NO_REFRESH_TOKEN'
  | 'INVALID_REFRESH_TOKEN'
  | 'REFRESH_TOKEN_EXPIRED'
  | 'REFRESH_TOKEN_REUSED';

@Injectable()
export class SessionService {
  private readonly logger = new Logger(SessionService.name);

  constructor(
    @InjectRepository(Session)
    private readonly sessionRepository: Repository<Session>,
    private readonly jwtService: JwtService,
  ) {}

  // TUTAJ trafią metody z kroków 4.2–4.4

  private signAccessToken(user: Pick<User, 'id' | 'email'>): Promise<string> {
    // Czas życia (expiresIn) bierze się z konfiguracji JwtModule w auth.module.ts
    return this.jwtService.signAsync({ sub: user.id, email: user.email });
  }

  // 32 losowe bajty = 256 bitów entropii, zapisane jako tekst bezpieczny w URL i ciasteczkach
  private generateSecret(): string {
    return crypto.randomBytes(32).toString('base64url');
  }

  // SHA-256 jest szybki i deterministyczny. Do losowych sekretów to wystarcza
  // (bcrypt jest potrzebny do haseł, które ludzie wymyślają sami i które da się zgadywać).
  private hash(value: string): string {
    return crypto.createHash('sha256').update(value).digest('hex');
  }

  private buildRefreshToken(sessionId: string, secret: string): string {
    return `${sessionId}.${secret}`;
  }

  private parseRefreshToken(
    token: string,
  ): { sessionId: string; secret: string } | null {
    const [sessionId, secret, ...rest] = token.split('.');
    if (!sessionId || !secret || rest.length > 0) {
      return null;
    }
    return { sessionId, secret };
  }

  private newExpiryDate(): Date {
    return new Date(Date.now() + REFRESH_TOKEN_TTL_MS);
  }

  private unauthorized(code: RefreshErrorCode): UnauthorizedException {
    return new UnauthorizedException({ message: AUTH_MESSAGES[code], code });
  }
}
```

**Co tu się dzieje:**

- **`@InjectRepository(Session)`** wstrzykuje *repozytorium*: obiekt TypeORM z metodami `findOne`, `save`, `update`, `delete` dla tabeli `sessions`. Działa to tak samo jak istniejące `userRepository` w `AuthService`.
- **`crypto`** to wbudowany moduł Node.js (nie trzeba nic instalować). `randomBytes` daje kryptograficznie bezpieczne losowe bajty. Nie używaj do tego `Math.random()`, bo jest przewidywalny.
- **`base64url`** zamienia bajty na tekst złożony tylko ze znaków `A-Z a-z 0-9 - _`, więc bez problemu mieści się w ciasteczku. 32 bajty dają 43 znaki.
- **`hash()`** zamienia sekret na 64-znakowy odcisk (*digest*). Ten sam sekret zawsze daje ten sam hash, ale z hasha nie da się odtworzyć sekretu.
- **`unauthorized()`** to mała fabryka wyjątków w tym samym formacie, którego używa reszta projektu (`{ message, code }`). Typ `RefreshErrorCode` sprawia, że TypeScript nie pozwoli przekazać kodu, którego nie ma w `AUTH_MESSAGES`.
- **`Pick<User, 'id' | 'email'>`** oznacza „obiekt, który ma przynajmniej `id` i `email` z `User`”. Funkcja nie potrzebuje całego użytkownika.

### 4.2. Logowanie: `createSession()`

W miejscu komentarza `// TUTAJ trafią metody...` wstaw:

```ts
  // Logowanie: nowa sesja (nowy wiersz w tabeli) + para tokenów
  async createSession(user: User): Promise<AuthTokens> {
    // Przy okazji sprzątamy stare, wygasłe sesje tego użytkownika
    await this.sessionRepository.delete({
      userId: user.id,
      expiresAt: LessThan(new Date()),
    });

    const secret = this.generateSecret();

    const session = await this.sessionRepository.save(
      this.sessionRepository.create({
        userId: user.id,
        tokenHash: this.hash(secret),
        expiresAt: this.newExpiryDate(),
      }),
    );

    return {
      accessToken: await this.signAccessToken(user),
      refreshToken: this.buildRefreshToken(session.id, secret),
    };
  }
```

- **`create()` vs `save()`**: `create()` tylko buduje obiekt w pamięci, a `save()` wykonuje `INSERT` i zwraca obiekt uzupełniony o wygenerowane `id`. Dopiero z tym `id` możemy złożyć token.
- **`LessThan(new Date())`** to operator TypeORM, który zamienia się na SQL `expiresAt < teraz`. Sprzątanie przy logowaniu jest najprostszą formą czyszczenia bazy; nie potrzebujemy do tego zadań cyklicznych.
- **Sekret opuszcza serwer tylko raz**, w ciasteczku. W bazie zostaje jedynie hash.

### 4.3. Odświeżanie z rotacją: `rotateSession()`

To najważniejsza metoda. Najpierw schemat decyzji:

```mermaid
flowchart TD
    A[POST /auth/refresh] --> B{Jest ciasteczko?}
    B -- nie --> E1[401 NO_REFRESH_TOKEN]
    B -- tak --> C{Format idSesji.sekret?}
    C -- nie --> E2[401 INVALID_REFRESH_TOKEN]
    C -- tak --> D{Sesja o tym id istnieje?}
    D -- nie --> E2
    D -- tak --> F{Sesja nie wygasła?}
    F -- wygasła --> G[Usuń sesję] --> E3[401 REFRESH_TOKEN_EXPIRED]
    F -- ważna --> H{Hash sekretu = hash w bazie?}
    H -- nie --> I[Usuń sesję + ostrzeżenie w logach] --> E4[401 REFRESH_TOKEN_REUSED]
    H -- tak --> J[Nowy sekret, nowy hash, +7 dni]
    J --> K[200 + nowa para tokenów]
```

Dopisz pod `createSession()`:

```ts
  // Odświeżanie: sprawdza refresh token, wymienia go na nowy (rotacja)
  // i wydaje nowy access token
  async rotateSession(refreshToken: string | undefined): Promise<AuthTokens> {
    if (!refreshToken) {
      throw this.unauthorized('NO_REFRESH_TOKEN');
    }

    // 1. Rozbijamy token "sessionId.secret" na części
    const parsed = this.parseRefreshToken(refreshToken);
    if (!parsed) {
      throw this.unauthorized('INVALID_REFRESH_TOKEN');
    }

    // 2. Szukamy sesji (razem z użytkownikiem – potrzebny do access tokena)
    const session = await this.sessionRepository.findOne({
      where: { id: parsed.sessionId },
      relations: { user: true },
    });
    if (!session) {
      throw this.unauthorized('INVALID_REFRESH_TOKEN');
    }

    // 3. Czy sesja nie wygasła?
    if (session.expiresAt < new Date()) {
      await this.sessionRepository.delete(session.id);
      throw this.unauthorized('REFRESH_TOKEN_EXPIRED');
    }

    // 4. Czy sekret pasuje do hasha w bazie?
    // Sesja istnieje, a sekret nie pasuje = ktoś użył STAREGO, już wymienionego tokena.
    // Nie wiemy, kto jest złodziejem, a kto właścicielem, więc kończymy całą sesję.
    const presentedHash = this.hash(parsed.secret);
    if (presentedHash !== session.tokenHash) {
      await this.sessionRepository.delete(session.id);
      this.logger.warn(
        `Ponowne użycie refresh tokena (sesja ${session.id}, użytkownik ${session.userId}). Sesja unieważniona.`,
      );
      throw this.unauthorized('REFRESH_TOKEN_REUSED');
    }

    // 5. Rotacja: nowy sekret, nowy hash, przedłużenie sesji.
    // Warunek tokenHash: presentedHash chroni przed wyścigiem dwóch równoległych odświeżeń:
    // zaktualizuje się tylko wtedy, gdy nikt nie zdążył wymienić tokena przed nami.
    const newSecret = this.generateSecret();
    const result = await this.sessionRepository.update(
      { id: session.id, tokenHash: presentedHash },
      { tokenHash: this.hash(newSecret), expiresAt: this.newExpiryDate() },
    );
    if (result.affected === 0) {
      throw this.unauthorized('INVALID_REFRESH_TOKEN');
    }

    return {
      accessToken: await this.signAccessToken(session.user),
      refreshToken: this.buildRefreshToken(session.id, newSecret),
    };
  }
```

**Kilka rzeczy wartych zrozumienia:**

- **`relations: { user: true }`** każe TypeORM dołączyć (SQL `JOIN`) dane użytkownika. Bez tego `session.user` byłoby `undefined`, a potrzebujemy `email` do nowego access tokena.
- **Krok 4** to wykrywanie kradzieży z [rozdziału 3](#3-rotacja-i-wykrywanie-kradzieży). `logger.warn` zostawia ślad w konsoli serwera. Na produkcji takie zdarzenia warto monitorować.
- **Krok 5: `update(warunek, zmiany)`** to SQL `UPDATE sessions SET ... WHERE id = ? AND tokenHash = ?`. Dlaczego dodatkowo sprawdzamy `tokenHash`, skoro przed chwilą go porównaliśmy? Między `findOne` a `update` jest `await`, a w tym czasie Node.js może obsłużyć inne zapytanie, np. drugie odświeżenie tym samym tokenem. Warunek gwarantuje, że wygra tylko jedno z nich. `result.affected` to liczba zmienionych wierszy. Ta technika nazywa się **optymistyczną kontrolą współbieżności** (*optimistic concurrency control*).
- **Porównanie `!==`** jest tu bezpieczne, bo porównujemy *hashe*, a nie same sekrety. Gdybyś kiedyś porównywał surowe sekrety, użyj `crypto.timingSafeEqual()`. Zwykłe porównanie kończy się na pierwszym różnym znaku, a mierząc czas odpowiedzi, da się zgadywać sekret znak po znaku (*timing attack*).

### 4.4. Wylogowanie: `revokeSession()`

Dopisz pod `rotateSession()`:

```ts
  // Wylogowanie: usuwa sesję z bazy. Nie rzuca błędów – wylogowanie ma się zawsze udać.
  async revokeSession(refreshToken: string | undefined): Promise<void> {
    const parsed = refreshToken ? this.parseRefreshToken(refreshToken) : null;
    if (!parsed) {
      return;
    }

    await this.sessionRepository.delete({
      id: parsed.sessionId,
      tokenHash: this.hash(parsed.secret),
    });
  }
```

Usuwamy wiersz tylko wtedy, gdy zgadza się **id i hash**. Samo id nie wystarczy, bo nikt nie powinien móc wylogować cudzej sesji, znając tylko jej numer. Metoda nigdy nie rzuca błędu: z punktu widzenia użytkownika wylogowanie ma się udać zawsze, nawet jeśli sesji już nie było.

## Krok 5: rejestracja w module i krótszy access token

Zamień zawartość [auth.module.ts](../src/auth/auth.module.ts):

```ts
import { Module } from '@nestjs/common';
import { TypeOrmModule } from '@nestjs/typeorm';
import { JwtModule } from '@nestjs/jwt';
import { ConfigService } from '@nestjs/config';
import { AuthService } from './auth.service';
import { AuthController } from './auth.controller';
import { User } from './user.entity';
import { Session } from './session.entity';
import { MailService } from './mail.service';
import { SessionService } from './session.service';
import { ACCESS_TOKEN_TTL_SECONDS } from './auth.config';

@Module({
  imports: [
    TypeOrmModule.forFeature([User, Session]), // Rejestrujemy encje, by móc wstrzyknąć ich repozytoria
    JwtModule.registerAsync({
      global: true,
      inject: [ConfigService],
      useFactory: (configService: ConfigService) => ({
        secret: configService.get<string>('JWT_SECRET'),
        signOptions: { expiresIn: ACCESS_TOKEN_TTL_SECONDS }, // liczba = sekundy
      }),
    }),
  ],
  providers: [AuthService, MailService, SessionService],
  controllers: [AuthController],
})
export class AuthModule {}
```

Zmiany są trzy:
1. `Session` w `TypeOrmModule.forFeature(...)`. Bez tego `@InjectRepository(Session)` rzuci błędem przy starcie (*Nest can't resolve dependencies of the SessionService*).
2. `SessionService` w `providers`. Tak mówimy Nestowi: „ta klasa jest do wstrzykiwania w tym module”.
3. `expiresIn: ACCESS_TOKEN_TTL_SECONDS` zamiast `'1d'`.

## Krok 6: AuthService, logowanie tworzy sesję

W [auth.service.ts](../src/auth/auth.service.ts):

**a)** Zamień import `JwtService` na `SessionService` (JWT podpisuje teraz `SessionService`):

```ts
// usuń:
import { JwtService } from '@nestjs/jwt';
// dodaj:
import { AuthTokens, SessionService } from './session.service';
```

**b)** W konstruktorze zamień `jwtService` na `sessionService`:

```ts
  constructor(
    @InjectRepository(User)
    private readonly userRepository: Repository<User>,
    private readonly mailService: MailService,
    private readonly sessionService: SessionService,
  ) {}
```

**c)** W metodzie `login` zmień typ zwracany i zastąp punkt 4:

```ts
  async login(loginDto: LoginDto): Promise<AuthTokens> {
    // ... punkty 1–3 bez zmian (szukanie użytkownika, weryfikacja, hasło) ...

    // 4. Nowa sesja w bazie + para tokenów (access + refresh)
    return this.sessionService.createSession(user);
  }
```

**d)** Pod metodą `login` dodaj dwie nowe:

```ts
  refresh(refreshToken: string | undefined): Promise<AuthTokens> {
    return this.sessionService.rotateSession(refreshToken);
  }

  logout(refreshToken: string | undefined): Promise<void> {
    return this.sessionService.revokeSession(refreshToken);
  }
```

Te metody tylko przekazują wywołanie dalej. Dzięki nim kontroler rozmawia wyłącznie z `AuthService` i nie musi wiedzieć, że istnieje `SessionService`. Jeśli kiedyś przy wylogowaniu trzeba będzie zrobić coś więcej (np. zapisać zdarzenie w historii), zmienisz tylko jedno miejsce.

## Krok 7: ciasteczka w jednym miejscu

Ciasteczka ustawiamy w dwóch miejscach (`login`, `refresh`) i czyścimy w dwóch (`logout`, nieudany `refresh`). Zamiast kopiować kod, wydzielamy funkcje.

Utwórz **`src/auth/auth.cookies.ts`**:

```ts
import type { CookieOptions, Response } from 'express';
import {
  ACCESS_TOKEN_TTL_MS,
  BASE_COOKIE_OPTIONS,
  COOKIE_NAMES,
  REFRESH_TOKEN_COOKIE_PATH,
  REFRESH_TOKEN_TTL_MS,
} from './auth.config';
import type { AuthTokens } from './session.service';

// Opcje każdego ciasteczka trzymamy w jednym miejscu, bo clearCookie()
// działa tylko wtedy, gdy dostanie TĘ SAMĄ ścieżkę (path), z którą ciasteczko ustawiono.
const ACCESS_COOKIE: CookieOptions = {
  ...BASE_COOKIE_OPTIONS,
  httpOnly: true,
  path: '/',
};

const REFRESH_COOKIE: CookieOptions = {
  ...BASE_COOKIE_OPTIONS,
  httpOnly: true,
  path: REFRESH_TOKEN_COOKIE_PATH,
};

const LOGGED_IN_COOKIE: CookieOptions = {
  ...BASE_COOKIE_OPTIONS,
  httpOnly: false, // jawne: frontend czyta je w initSession()
  path: '/',
};

export function setAuthCookies(response: Response, tokens: AuthTokens): void {
  response.cookie(COOKIE_NAMES.ACCESS_TOKEN, tokens.accessToken, {
    ...ACCESS_COOKIE,
    maxAge: ACCESS_TOKEN_TTL_MS,
  });

  response.cookie(COOKIE_NAMES.REFRESH_TOKEN, tokens.refreshToken, {
    ...REFRESH_COOKIE,
    maxAge: REFRESH_TOKEN_TTL_MS,
  });

  // is_logged_in żyje tak długo jak refresh token: "sesja istnieje, warto zapytać /auth/me"
  response.cookie(COOKIE_NAMES.IS_LOGGED_IN, 'true', {
    ...LOGGED_IN_COOKIE,
    maxAge: REFRESH_TOKEN_TTL_MS,
  });
}

export function clearAuthCookies(response: Response): void {
  response.clearCookie(COOKIE_NAMES.ACCESS_TOKEN, ACCESS_COOKIE);
  response.clearCookie(COOKIE_NAMES.REFRESH_TOKEN, REFRESH_COOKIE);
  response.clearCookie(COOKIE_NAMES.IS_LOGGED_IN, LOGGED_IN_COOKIE);
}
```

**Opcje ciasteczek w pigułce:**

| Opcja | Znaczenie |
| :--- | :--- |
| `httpOnly: true` | JavaScript na stronie **nie może** odczytać ciasteczka (`document.cookie` go nie pokaże). Chroni przed kradzieżą tokena przez XSS (wstrzyknięty złośliwy skrypt). |
| `secure` | Ciasteczko leci tylko po HTTPS. Lokalnie `false`, na produkcji koniecznie `true`. |
| `sameSite: 'lax'` | Przeglądarka nie dołączy ciasteczka do zapytań `POST` wysyłanych z **innych** stron. To podstawowa ochrona przed CSRF. |
| `path` | Do jakich adresów przeglądarka dołącza ciasteczko. |
| `maxAge` | Po ilu **milisekundach** przeglądarka sama usunie ciasteczko. |

**Dlaczego `is_logged_in` żyje 7 dni, a nie 15 minut?** Frontend sprawdza je przy starcie (`initSession()`), żeby zdecydować, czy w ogóle pytać o `/auth/me`. Gdyby znikało po 15 minutach razem z access tokenem, każde otwarcie aplikacji po przerwie kończyłoby się wylogowaniem, mimo że refresh token jest wciąż ważny.

## Krok 8: kontroler (login, refresh, logout)

W [auth.controller.ts](../src/auth/auth.controller.ts):

**a)** Importy: usuń `CookieOptions` z importu `express` i stałą `COOKIE_OPTIONS` (przeniosły się do `auth.cookies.ts`), dodaj nowe:

```ts
import type { Response, Request } from 'express';
// ...
import { COOKIE_NAMES } from './auth.config';
import { clearAuthCookies, setAuthCookies } from './auth.cookies';
```

**b)** Zamień metodę `login`:

```ts
  async login(
    @Body() loginDto: LoginDto,
    @Res({ passthrough: true }) response: Response,
  ): Promise<SuccessResponseDto> {
    const tokens = await this.authService.login(loginDto);
    setAuthCookies(response, tokens);
    return { success: true };
  }
```

**c)** Pod `login` dodaj nowy endpoint `refresh`:

```ts
  @Post('refresh')
  @HttpCode(200)
  @ApiOperation({ summary: AUTH_MESSAGES.REFRESH_SUMMARY })
  @ApiOkResponse({
    description: AUTH_MESSAGES.REFRESH_OK_DESC,
    type: SuccessResponseDto,
  })
  @ApiUnauthorizedResponse({
    description: AUTH_MESSAGES.REFRESH_UNAUTHORIZED_DESC,
  })
  async refresh(
    @Req() request: Request,
    @Res({ passthrough: true }) response: Response,
  ): Promise<SuccessResponseDto> {
    const refreshToken = request.cookies?.[COOKIE_NAMES.REFRESH_TOKEN] as
      | string
      | undefined;

    try {
      const tokens = await this.authService.refresh(refreshToken);
      setAuthCookies(response, tokens);
      return { success: true };
    } catch (error) {
      // Nieudane odświeżenie = koniec sesji. Czyścimy ciasteczka (w tym is_logged_in),
      // żeby frontend po przeładowaniu strony nie próbował wznawiać martwej sesji.
      clearAuthCookies(response);
      throw error;
    }
  }
```

**d)** Zamień metodę `logout`:

```ts
  @Post('logout')
  @ApiOperation({ summary: AUTH_MESSAGES.LOGOUT_SUMMARY })
  @ApiOkResponse({
    description: AUTH_MESSAGES.LOGOUT_OK_DESC,
    type: SuccessResponseDto,
  })
  async logout(
    @Req() request: Request,
    @Res({ passthrough: true }) response: Response,
  ): Promise<SuccessResponseDto> {
    const refreshToken = request.cookies?.[COOKIE_NAMES.REFRESH_TOKEN] as
      | string
      | undefined;

    await this.authService.logout(refreshToken);
    clearAuthCookies(response);
    return { success: true };
  }
```

**Wyjaśnienia:**

- **`@Res({ passthrough: true })`** daje dostęp do obiektu odpowiedzi Express (potrzebny do `response.cookie()`), ale Nest nadal sam wysyła to, co zwróci metoda (`{ success: true }`). Bez `passthrough` musiałbyś sam wywołać `response.json(...)`.
- **`@HttpCode(200)`**: Nest domyślnie odpowiada na `POST` kodem `201 Created`. Odświeżenie niczego nowego nie „tworzy” z punktu widzenia klienta, więc `200 OK` jest poprawniejsze. (`login` i `logout` zostawiamy bez zmian, żeby nie ruszać tego, czego frontend już używa.)
- **`request.cookies`** wypełnia middleware `cookie-parser`, włączone w [main.ts](../src/main.ts). Rzutowanie `as string | undefined` mówi TypeScriptowi, czego się spodziewamy (biblioteka typuje ciasteczka jako `any`).
- **`try/catch` + `throw error`**: łapiemy błąd tylko po to, żeby posprzątać ciasteczka, i rzucamy go dalej. Nest zamieni go na odpowiedź 401 z `{ message, code }`. Nagłówki `Set-Cookie` ustawione przed `throw` zostają w odpowiedzi, bo to wciąż ten sam obiekt `response`.

## Krok 9: guard, osobny kod dla wygasłego tokena

W [auth.guard.ts](../src/auth/auth.guard.ts):

**a)** Importy:

```ts
import { JwtService, TokenExpiredError } from '@nestjs/jwt';
// ...
import { COOKIE_NAMES } from './auth.config';
```

**b)** Zamień blok `catch`:

```ts
    } catch (error) {
      // Token poprawnie podpisany, ale przeterminowany → frontend powinien go odświeżyć
      if (error instanceof TokenExpiredError) {
        throw new UnauthorizedException({
          message: AUTH_MESSAGES.ACCESS_TOKEN_EXPIRED,
          code: 'ACCESS_TOKEN_EXPIRED',
        });
      }

      // Zły podpis, uszkodzony token itp.
      throw new UnauthorizedException({
        message: AUTH_MESSAGES.INVALID_TOKEN,
        code: 'INVALID_TOKEN',
      });
    }
```

**c)** W `extractTokenFromRequest` użyj stałej zamiast tekstu:

```ts
    if (request.cookies && request.cookies[COOKIE_NAMES.ACCESS_TOKEN]) {
      return request.cookies[COOKIE_NAMES.ACCESS_TOKEN] as string;
    }
```

`verifyAsync` rzuca różne klasy błędów zależnie od przyczyny: `TokenExpiredError` (minął czas), `JsonWebTokenError` (zły podpis lub format). `instanceof` sprawdza, z którym mamy do czynienia.

> **Dlaczego w przeglądarce zobaczysz częściej `NO_TOKEN` niż `ACCESS_TOKEN_EXPIRED`?** Ciasteczko `access_token` ma `maxAge` równy czasowi życia JWT, więc przeglądarka usuwa je dokładnie wtedy, gdy token wygasa, i do backendu nic nie dociera. `ACCESS_TOKEN_EXPIRED` pojawi się np. przy testach z nagłówkiem `Authorization: Bearer` albo przy rozjechanym zegarze. Dlatego frontend (krok 12) odświeża sesję przy **każdym** 401 z chronionego endpointu, a nie tylko przy jednym kodzie.

## Krok 10: test ręczny backendu

**1. Skróć czas życia access tokena** w `auth.config.ts`, żeby nie czekać 15 minut:

```ts
export const ACCESS_TOKEN_TTL_SECONDS = 20; // TYMCZASOWO do testów
```

**2. Wyloguj się i zaloguj ponownie** we frontendzie albo w Swaggerze: stare ciasteczko z poprzedniej wersji (ważne 24h) nie ma pary w postaci refresh tokena.

**3. Swagger** pod `http://localhost:3000/api-docs`. Swagger działa pod tym samym adresem co API, więc przeglądarka automatycznie wysyła i zapisuje ciasteczka. Wykonaj po kolei (*Try it out → Execute*):

| # | Akcja | Oczekiwany wynik |
| :--- | :--- | :--- |
| 1 | `POST /auth/login` | 201; w DevTools (*Application → Cookies → http://localhost:3000*) trzy ciasteczka; `refresh_token` ma *Path* `/auth` |
| 2 | Podgląd tabeli `sessions` w `db.sqlite` | Jeden wiersz; `tokenHash` to 64 znaki i **nie jest** równy wartości ciasteczka |
| 3 | `GET /auth/me` | 200 |
| 4 | Odczekaj 20 s, `GET /auth/me` | 401 `NO_TOKEN` |
| 5 | **Skopiuj** z DevTools wartość `refresh_token`, potem `POST /auth/refresh` | 200; nowe ciasteczka; w bazie to samo `id`, inny `tokenHash` |
| 6 | `GET /auth/me` | 200 |
| 7 | Stary token (skopiowany w kroku 5) wyślij w PowerShellu (polecenie niżej) | 401 `REFRESH_TOKEN_REUSED`; wiersz znika z bazy; w konsoli backendu ostrzeżenie |
| 8 | `POST /auth/refresh` w Swaggerze (z aktualnym tokenem) | 401 `INVALID_REFRESH_TOKEN`; ciasteczka wyczyszczone. Kradzież zabiła całą sesję. |
| 9 | Zaloguj się w dwóch przeglądarkach | Dwa wiersze w `sessions` |
| 10 | Wyloguj się w jednej | Jeden wiersz; druga przeglądarka nadal może się odświeżać |

Polecenie do kroku 7 (wklej skopiowaną wartość):

```powershell
curl.exe -i -X POST http://localhost:3000/auth/refresh -H "Cookie: refresh_token=WKLEJ_STARY_TOKEN"
```

Żeby zobaczyć `ACCESS_TOKEN_EXPIRED`, wyślij stary access token w nagłówku (po upływie 20 s):

```powershell
curl.exe -i http://localhost:3000/auth/me -H "Authorization: Bearer WKLEJ_STARY_ACCESS_TOKEN"
```

**4. Na koniec przywróć `15 * 60`** w `ACCESS_TOKEN_TTL_SECONDS` (albo zostaw 20 s do testów frontendu w kroku 15 i przywróć po nich).

---

# Część III: frontend

Backend potrafi już odświeżać sesję. Teraz Angular musi z tego korzystać: przy `401` wywołać `/auth/refresh` i ponowić zapytanie tak, żeby użytkownik niczego nie zauważył.

## Krok 11: `AuthService.refresh()`

W [auth.service.ts](../../frontend/src/app/core/services/auth.service.ts) (frontend):

**a)** Rozszerz import z `rxjs`:

```ts
import { catchError, finalize, map, Observable, of, shareReplay, switchMap, tap } from 'rxjs';
```

**b)** Pod `isAuthenticated` dodaj pole:

```ts
  // Trwające odświeżanie sesji (null = nic się nie odświeża)
  private refreshInFlight$: Observable<void> | null = null;
```

**c)** Przed `clearSession()` dodaj metodę:

```ts
  /**
   * Wymienia refresh token na nową parę tokenów (backend ustawia nowe ciasteczka).
   * Jeśli odświeżanie już trwa, zwraca TO SAMO zapytanie zamiast wysyłać kolejne.
   */
  refresh(): Observable<void> {
    if (!this.refreshInFlight$) {
      this.refreshInFlight$ = this.http.post<{ success: boolean }>('/auth/refresh', {}).pipe(
        map(() => undefined),
        // Po zakończeniu (sukces lub błąd) pozwalamy na kolejne odświeżenie w przyszłości
        finalize(() => (this.refreshInFlight$ = null)),
        // Jedno zapytanie HTTP współdzielone przez wszystkich subskrybentów
        shareReplay(1),
      );
    }
    return this.refreshInFlight$;
  }
```

**Dlaczego to takie ważne?** Dashboard przy wejściu wyśle np. trzy zapytania naraz (zadania, projekty, powiadomienia). Po wygaśnięciu tokena wszystkie trzy dostaną `401`. Bez współdzielenia poszłyby **trzy** odświeżenia tym samym refresh tokenem: pierwsze by się udało, a dwa kolejne backend uznałby za **kradzież** (stary token!) i zabiłby sesję.

- **`shareReplay(1)`** sprawia, że wielu subskrybentów korzysta z **jednego** zapytania HTTP i dostaje ten sam wynik.
- **`finalize`** czyści pole po zakończeniu, więc za 15 minut kolejne wygaśnięcie wywoła nowe odświeżenie.
- **`map(() => undefined)`**: nikogo nie interesuje treść odpowiedzi (`{ success: true }`), liczy się tylko to, że się udało.

## Krok 12: interceptor z odświeżaniem

Zamień zawartość [auth.interceptor.ts](../../frontend/src/app/core/interceptors/auth.interceptor.ts):

```ts
import { HttpErrorResponse, HttpInterceptorFn } from '@angular/common/http';
import { inject } from '@angular/core';
import { Router } from '@angular/router';
import { catchError, switchMap, throwError } from 'rxjs';
import { environment } from '../../../environments/environment';
import { AuthService } from '../services/auth.service';
import { NotificationService } from '../services/notification.service';

// Endpointy, przy których 401 NIE oznacza "odśwież sesję":
// - login/register/... zwracają 401 z powodu złych danych, a nie wygasłego tokena,
// - przy /auth/refresh i /auth/logout odświeżanie groziłoby nieskończoną pętlą.
const NO_REFRESH_PATHS = [
  '/auth/login',
  '/auth/register',
  '/auth/verify',
  '/auth/resend-verification',
  '/auth/refresh',
  '/auth/logout',
];

export const authInterceptor: HttpInterceptorFn = (req, next) => {
  const router = inject(Router);
  const authService = inject(AuthService);
  const notificationService = inject(NotificationService);

  // Klonujemy żądanie i włączamy withCredentials: true.
  // Jest to niezbędne, aby przeglądarka wysyłała i odbierała ciasteczka HttpOnly
  // w zapytaniach typu Cross-Origin (czyli z portu 4200 na port 3000).
  let clonedReq = req.clone({
    withCredentials: true,
  });

  // Automatycznie dodajemy prefiks z adresem backendu ze zmiennych środowiskowych,
  // jeśli ścieżka zaczyna się od "/" i nie jest zasobem statycznym.
  if (req.url.startsWith('/') && !req.url.startsWith('/assets') && !req.url.startsWith('/images')) {
    clonedReq = clonedReq.clone({
      url: `${environment.apiUrl}${req.url}`,
    });
  }

  const canRefresh = !NO_REFRESH_PATHS.some((path) => req.url.startsWith(path));

  // Błędy inne niż "wygasła sesja"
  const handleError = (error: HttpErrorResponse) => {
    if (error.status === 403) {
      router.navigate(['/unauthorized'], { queryParams: { code: 403 } });
    } else if (error.status >= 500) {
      router.navigate(['/error'], { queryParams: { code: error.status } });
    }
    return throwError(() => error);
  };

  // Refresh się nie udał: sesja naprawdę się skończyła
  const handleSessionExpired = () => {
    // Komunikat i przekierowanie tylko wtedy, gdy użytkownik BYŁ zalogowany
    // (przy starcie aplikacji initSession() sam obsłuży brak sesji)
    const wasLoggedIn = authService.isAuthenticated();
    authService.clearSession();

    if (wasLoggedIn) {
      notificationService.showWarning('Sesja wygasła, zaloguj się ponownie.');
      router.navigate(['/login'], { queryParams: { returnUrl: router.url } });
    }
  };

  return next(clonedReq).pipe(
    catchError((error: HttpErrorResponse) => {
      if (error.status !== 401 || !canRefresh) {
        return handleError(error);
      }

      // 401 na chronionym endpoincie → próbujemy odświeżyć sesję
      return authService.refresh().pipe(
        catchError(() => {
          handleSessionExpired();
          return throwError(() => error);
        }),
        // Odświeżenie się udało → ponawiamy ORYGINALNE zapytanie, tylko raz
        switchMap(() => next(clonedReq).pipe(catchError(handleError))),
      );
    }),
  );
};
```

**Jak czytać ten łańcuch RxJS:**

```mermaid
flowchart TD
    A["next(clonedReq): zapytanie"] -->|sukces| OK[Dane trafiają do komponentu]
    A -->|błąd| B{401 i endpoint chroniony?}
    B -- nie --> H["handleError: 403 → /unauthorized, 5xx → /error"]
    B -- tak --> R["authService.refresh()"]
    R -->|błąd| X["handleSessionExpired: snackbar + /login?returnUrl=..."]
    R -->|sukces| S["switchMap: ponowienie next(clonedReq)"]
    S -->|sukces| OK
    S -->|błąd| H
```

- **Kolejność operatorów ma znaczenie.** `catchError` stoi **przed** `switchMap`, więc łapie tylko błędy samego refreshu. Błąd ponowionego zapytania trafia do `handleError` i nie uruchamia kolejnego odświeżenia. To jest **zabezpieczenie przed pętlą**: każde zapytanie jest ponawiane najwyżej raz.
- **`next(clonedReq)`** zamiast `next(req)`: ponawiamy zapytanie z już dodanym prefiksem i `withCredentials`. Przeglądarka sama dołączy **nowe** ciasteczko `access_token`, bo backend ustawił je w odpowiedzi na refresh.
- **`/auth/me` zniknęło z listy wyjątków.** Wcześniej było tam, żeby `initSession()` przy starcie nie przekierowywało na `/unauthorized`. Teraz chcemy, żeby po dłuższej przerwie `/auth/me` dostało `401`, sesja się odświeżyła, a użytkownik od razu był zalogowany. Przed niechcianym przekierowaniem przy starcie chroni `wasLoggedIn`.
- **`router.url`** to bieżący adres, np. `/dashboard?filter=today`. Po zalogowaniu komponent [login.ts](../../frontend/src/app/features/auth/login/login.ts) już teraz czyta `returnUrl` i tam wraca.
- **Strona `/unauthorized` zostaje tylko dla `403`**, zgodnie z punktem 4 TODO.

## Krok 13: nowe kody błędów we frontendzie

W [auth.enums.ts](../../frontend/src/app/core/constants/auth.enums.ts) dopisz do `AuthErrorCode`:

```ts
  ACCESS_TOKEN_EXPIRED = 'ACCESS_TOKEN_EXPIRED',
  NO_REFRESH_TOKEN = 'NO_REFRESH_TOKEN',
  INVALID_REFRESH_TOKEN = 'INVALID_REFRESH_TOKEN',
  REFRESH_TOKEN_EXPIRED = 'REFRESH_TOKEN_EXPIRED',
  REFRESH_TOKEN_REUSED = 'REFRESH_TOKEN_REUSED',
```

Interceptor ich nie potrzebuje (reaguje na każde 401), ale przydadzą się np. do innego komunikatu przy `REFRESH_TOKEN_REUSED` („Ze względów bezpieczeństwa zakończyliśmy sesję”). Docelowo te enumy powinny być wspólne dla obu projektów (Priorytet 3 w TODO).

## Krok 14: testy interceptora (Vitest)

Utwórz **`frontend/src/app/core/interceptors/auth.interceptor.spec.ts`**:

```ts
import {
  HttpClient,
  HttpErrorResponse,
  provideHttpClient,
  withInterceptors,
} from '@angular/common/http';
import { HttpTestingController, provideHttpClientTesting } from '@angular/common/http/testing';
import { provideZonelessChangeDetection } from '@angular/core';
import { TestBed } from '@angular/core/testing';
import { provideRouter, Router } from '@angular/router';
import { environment } from '../../../environments/environment';
import { AuthService } from '../services/auth.service';
import { NotificationService } from '../services/notification.service';
import { authInterceptor } from './auth.interceptor';

describe('authInterceptor – odświeżanie sesji', () => {
  const api = environment.apiUrl;
  const unauthorized = { status: 401, statusText: 'Unauthorized' };

  let http: HttpClient;
  let httpMock: HttpTestingController;
  let notification: { showWarning: ReturnType<typeof vi.fn> };

  beforeEach(() => {
    notification = { showWarning: vi.fn() };

    TestBed.configureTestingModule({
      providers: [
        provideZonelessChangeDetection(),
        provideRouter([]),
        provideHttpClient(withInterceptors([authInterceptor])),
        provideHttpClientTesting(),
        { provide: NotificationService, useValue: notification },
      ],
    });

    http = TestBed.inject(HttpClient);
    httpMock = TestBed.inject(HttpTestingController);
  });

  // Sprawdza, że nie zostało żadne nieobsłużone zapytanie (np. niechciany drugi refresh)
  afterEach(() => httpMock.verify());

  it('po 401 odświeża sesję i ponawia oryginalne zapytanie', () => {
    let result: unknown;
    http.get('/tasks').subscribe((response) => (result = response));

    httpMock.expectOne(`${api}/tasks`).flush({ code: 'NO_TOKEN' }, unauthorized);
    httpMock.expectOne(`${api}/auth/refresh`).flush({ success: true });
    httpMock.expectOne(`${api}/tasks`).flush([{ id: 1 }]);

    expect(result).toEqual([{ id: 1 }]);
  });

  it('kilka równoległych 401 = tylko jeden refresh', () => {
    http.get('/tasks').subscribe();
    http.get('/projects').subscribe();

    httpMock.expectOne(`${api}/tasks`).flush(null, unauthorized);
    httpMock.expectOne(`${api}/projects`).flush(null, unauthorized);

    // expectOne rzuci błędem, jeśli refreshy będą dwa
    httpMock.expectOne(`${api}/auth/refresh`).flush({ success: true });

    httpMock.expectOne(`${api}/tasks`).flush([]);
    httpMock.expectOne(`${api}/projects`).flush([]);
  });

  it('nieudany refresh → wylogowanie, komunikat i przekierowanie na /login', () => {
    const router = TestBed.inject(Router);
    const navigateSpy = vi.spyOn(router, 'navigate').mockResolvedValue(true);
    const authService = TestBed.inject(AuthService);

    // Udajemy zalogowanego użytkownika
    authService.getMe().subscribe();
    httpMock.expectOne(`${api}/auth/me`).flush({ id: 1, email: 'jan@example.com' });
    expect(authService.isAuthenticated()).toBe(true);

    let error: HttpErrorResponse | undefined;
    http.get('/tasks').subscribe({ error: (e: HttpErrorResponse) => (error = e) });

    httpMock.expectOne(`${api}/tasks`).flush(null, unauthorized);
    httpMock.expectOne(`${api}/auth/refresh`).flush({ code: 'REFRESH_TOKEN_REUSED' }, unauthorized);

    expect(error?.status).toBe(401);
    expect(authService.isAuthenticated()).toBe(false);
    expect(notification.showWarning).toHaveBeenCalledOnce();
    expect(navigateSpy).toHaveBeenCalledWith(['/login'], { queryParams: { returnUrl: '/' } });
  });

  it('401 z /auth/login nie uruchamia odświeżania', () => {
    http.post('/auth/login', {}).subscribe({ error: () => undefined });

    httpMock.expectOne(`${api}/auth/login`).flush({ code: 'INVALID_CREDENTIALS' }, unauthorized);
    // httpMock.verify() w afterEach potwierdzi, że nie poszło żadne /auth/refresh
  });

  it('ponowione zapytanie nie jest odświeżane drugi raz (brak pętli)', () => {
    let error: HttpErrorResponse | undefined;
    http.get('/tasks').subscribe({ error: (e: HttpErrorResponse) => (error = e) });

    httpMock.expectOne(`${api}/tasks`).flush(null, unauthorized);
    httpMock.expectOne(`${api}/auth/refresh`).flush({ success: true });
    httpMock.expectOne(`${api}/tasks`).flush(null, unauthorized);

    expect(error?.status).toBe(401);
  });
});
```

Uruchom w folderze `frontend`:

```powershell
npm test -- --watch=false
```

**Jak działa `HttpTestingController`:** zamiast wysyłać prawdziwe zapytania, Angular zatrzymuje je w „poczekalni”. `expectOne(url)` sprawdza, że czeka **dokładnie jedno** zapytanie pod ten adres, a `flush(dane, opcje)` odpowiada na nie tak, jakby zrobił to serwer. Wszystko dzieje się synchronicznie, więc testy są szybkie i przewidywalne.

> **Sprawdź, czy test naprawdę coś testuje:** tymczasowo zmień w `refresh()` warunek `if (!this.refreshInFlight$)` na `if (true)`. Test „kilka równoległych 401 = tylko jeden refresh” powinien się wtedy wywalić. Jeśli przechodzi, to znaczy, że nic nie sprawdza.

## Krok 15: test całości w przeglądarce

Dashboard na razie nie wysyła żadnych zapytań do API w trakcie pracy (dane użytkownika pobiera tylko przy starcie), więc do testu dodaj **tymczasowy** przycisk.

W [dashboard.ts](../../frontend/src/app/features/dashboard/dashboard.ts):

```ts
  // TYMCZASOWO: do testowania odświeżania sesji
  protected onTestApi(): void {
    this.authService.getMe().subscribe();
  }
```

W [dashboard.html](../../frontend/src/app/features/dashboard/dashboard.html), obok przycisku wylogowania:

```html
<button (click)="onTestApi()">Test API</button>
```

Z `ACCESS_TOKEN_TTL_SECONDS = 20` na backendzie uruchom oba projekty i otwórz DevTools, zakładkę **Network**:

1. **Ciche odświeżenie:** zaloguj się, odczekaj 20 s i kliknij „Test API”. W Network zobaczysz: `me` → **401**, `refresh` → **200**, `me` → **200**. Na ekranie nic się nie dzieje, i o to chodzi.
2. **Wznowienie po przerwie:** odczekaj 20 s i przeładuj stronę (F5). `initSession()` → `/auth/me` 401 → `refresh` 200 → `/auth/me` 200: zostajesz na dashboardzie bez podawania hasła.
3. **Koniec sesji w trakcie pracy:** usuń swój wiersz z tabeli `sessions` (symulacja wylogowania z innego urządzenia albo wykrycia kradzieży), odczekaj 20 s i kliknij „Test API”. Powinieneś zobaczyć snackbar „Sesja wygasła…” i stronę `/login?returnUrl=%2Fdashboard`. Po zalogowaniu wrócisz na dashboard.
4. **Koniec sesji przy starcie:** zrób to samo, ale zamiast klikać naciśnij F5. Tym razem **bez** snackbara: aplikacja przy starcie nie wie, że byłeś zalogowany (`wasLoggedIn` = `false`), więc po prostu `authGuard` przekierowuje na `/login?returnUrl=%2Fdashboard`. Tak ma być.

Na koniec **usuń przycisk testowy** i **przywróć `15 * 60`** w `auth.config.ts`.

---

# Część IV

## Pułapki i ograniczenia

**Kilka kart przeglądarki naraz.**
`shareReplay` z kroku 11 chroni przed wieloma odświeżeniami w **jednej** karcie. Każda karta ma jednak własną instancję aplikacji Angular. Jeśli dwie karty dostaną `401` w tej samej chwili, obie wyślą `/auth/refresh` z tym samym tokenem. Sprawdziliśmy to: jedno zapytanie wygrywa, a drugie backend traktuje jak kradzież i kończy sesję, więc użytkownik jest wylogowany w obu kartach. W praktyce zdarza się to rzadko (obie karty musiałyby wysłać zapytanie w tym samym ułamku sekundy po wygaśnięciu tokena), ale przy automatycznym odpytywaniu serwera (*polling*) w kilku kartach stanie się realne.

Rozwiązaniem jest koordynacja między kartami (Priorytet 3 w TODO). Najprostsza wersja korzysta z **Web Locks API**: tylko jedna karta naraz może odświeżać, a następna, gdy przyjdzie jej kolej, wysyła już **nowe** ciasteczko ustawione przez pierwszą. Szkic dla `AuthService`:

```ts
// w refresh(): this.refreshInFlight$ = this.refreshAcrossTabs().pipe(finalize(...), shareReplay(1));

// Web Locks API: tylko jedna karta naraz wysyła /auth/refresh. Pozostałe czekają w kolejce,
// a gdy przyjdzie ich kolej, przeglądarka ma już NOWE ciasteczko ustawione przez pierwszą kartę.
private refreshAcrossTabs(): Observable<void> {
  const request = () => firstValueFrom(this.http.post<{ success: boolean }>('/auth/refresh', {}));

  return defer(() =>
    'locks' in navigator ? navigator.locks.request('taskhub-auth-refresh', request) : request(),
  ).pipe(map(() => undefined));
}
```

> Ten szkic się kompiluje, ale zmienia odświeżanie z synchronicznego na asynchroniczne (`Promise`). Testy z kroku 14 trzeba wtedy przepisać na asynchroniczne (np. `await vi.waitFor(() => httpMock.expectOne(...))`). Dlatego nie ma go w głównej części poradnika.

**`clearCookie()` musi dostać ten sam `path`.** Jeśli ustawisz ciasteczko z `path: '/auth'`, a wyczyścisz bez `path` (domyślnie `/`), przeglądarka uzna to za *inne* ciasteczko i stare zostanie. Dlatego opcje trzymamy w stałych w `auth.cookies.ts`.

**Globalny prefiks API.** Jeśli kiedyś dodasz w `main.ts` `app.setGlobalPrefix('api')`, adresy zmienią się na `/api/auth/...` i trzeba zmienić `REFRESH_TOKEN_COOKIE_PATH` na `'/api/auth'`. Inaczej przeglądarka przestanie wysyłać refresh token.

**Produkcja (Priorytet 2 w TODO).**
- `secure: true` i adres `origin` w CORS z `.env`.
- Jeśli frontend i API będą na **różnych domenach** (np. `taskhub.pl` i `api-taskhub.com`), `sameSite: 'lax'` przestanie wystarczać i trzeba będzie `sameSite: 'none'` + `secure: true` oraz dodatkowej ochrony przed CSRF. Najprościej trzymać oba pod jedną domeną (`taskhub.pl` i `api.taskhub.pl`).
- `synchronize: true` zamienić na migracje.

**Zmiana `JWT_SECRET`** unieważnia wszystkie access tokeny, ale nie refresh tokeny (są w bazie, a nie podpisane sekretem). Interceptor po prostu je odświeży i nikt nie zostanie wylogowany. To przydatne, gdy trzeba szybko zmienić sekret.

**Dlaczego nie `localStorage`?** Każdy skrypt na stronie (także wstrzyknięty przez XSS albo złośliwą bibliotekę) może odczytać `localStorage`. Ciasteczka `HttpOnly` są dla JavaScriptu niewidoczne. Za to są wysyłane automatycznie, stąd potrzeba `sameSite` jako ochrony przed CSRF.

**Zgubiona odpowiedź.** Jeśli backend wymienił token, ale odpowiedź nie dotarła do przeglądarki (zerwane połączenie w tej sekundzie), przeglądarka zostaje ze starym tokenem i przy następnym odświeżeniu zostanie wylogowana jako „kradzież”. To rzadkie i jest ceną za wykrywanie kradzieży. Bardziej zaawansowane systemy dają krótki okres karencji (*grace period*), w którym poprzedni token jest jeszcze akceptowany.

## Co dalej (rozszerzenia)

- **Wyloguj ze wszystkich urządzeń**: endpoint z `AuthGuard`, który wykonuje `sessionRepository.delete({ userId: request.user.sub })`.
- **Lista aktywnych sesji** (jak w Google czy GitHubie): dodaj do `Session` kolumny `userAgent` i `ip` (z `request.headers['user-agent']` i `request.ip`) i pokaż je w ustawieniach konta.
- **Sesja bezwzględna**: dodaj kolumnę `absoluteExpiresAt` ustawianą tylko przy logowaniu (np. +30 dni) i w `rotateSession()` sprawdzaj też ją.
- **Sprzątanie cykliczne**: `@nestjs/schedule` i zadanie `@Cron('0 3 * * *')`, które raz na dobę usuwa wszystkie wygasłe sesje (a nie tylko przy logowaniu danego użytkownika).
- **Testy jednostkowe `SessionService`** w Jest: podmień repozytorium na obiekt z `jest.fn()` (`{ provide: getRepositoryToken(Session), useValue: mockRepo }`) i sprawdź każdą gałąź z diagramu w kroku 4.3.
- **Czasy życia w `.env`**: `ACCESS_TOKEN_TTL_SECONDS=900` i `Number(configService.get('ACCESS_TOKEN_TTL_SECONDS'))`.

## Checklista

Punkty 3 i 4 z [pre-dashboard-todo.md](../../frontend/docs/pre-dashboard-todo.md):

**Backend**
- [ ] `auth.config.ts`: stałe, access token 15 min (krok 1, 5)
- [ ] Encja `Session` i tabela `sessions` z **hashem** tokena (krok 2)
- [ ] `SessionService`: tworzenie, rotacja, unieważnianie (krok 4)
- [ ] `POST /auth/refresh` z rotacją (krok 8)
- [ ] `POST /auth/logout` usuwa sesję z bazy (krok 4.4, 8)
- [ ] Kod `ACCESS_TOKEN_EXPIRED` w guardzie (krok 9)
- [ ] Wykrywanie ponownego użycia (reuse detection) (krok 4.3)
- [ ] Test ręczny według tabeli z kroku 10

**Frontend**
- [ ] `AuthService.refresh()` z jednym współdzielonym zapytaniem (krok 11)
- [ ] Interceptor: refresh przy 401 i ponowienie zapytania (krok 12)
- [ ] Zabezpieczenie przed pętlą (krok 12)
- [ ] Wygaśnięcie sesji: `clearSession()`, `/login?returnUrl=...`, snackbar (krok 12)
- [ ] `/unauthorized` tylko dla 403 (krok 12)
- [ ] Testy interceptora w Vitest (krok 14)
- [ ] Test w przeglądarce (krok 15) i przywrócenie `15 * 60`
