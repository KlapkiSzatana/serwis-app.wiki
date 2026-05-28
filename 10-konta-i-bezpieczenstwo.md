# Konta i bezpieczeństwo

## Moduł kont

Konta obsługuje `modules/password_protection.py`.

## Pliki

Konta są zapisywane globalnie:

```text
~/.SerwisApp/users.db
~/.SerwisApp/password_secret.key
```

Hasła są szyfrowane przez Fernet.

## Role

Aplikacja rozróżnia:

- Administratora,
- zwykłego użytkownika.

Administrator ma dostęp do operacji administracyjnych, m.in. edycji danych firmy i zarządzania użytkownikami.

## Logowanie

Przy starcie wywoływane jest `sprawdz_haslo_przy_starcie`. Aktywny użytkownik jest zapisywany w zmiennych sesji:

- `CURRENT_USER`,
- `CURRENT_USER_IS_SUPER`.

## Menedżer użytkowników

Menedżer pozwala:

- dodawać konta,
- zmieniać hasła,
- włączać lub wyłączać konta,
- ustawić rolę administratora,
- określić, czy hasło jest wymagane przy logowaniu.

## Odzyskiwanie

Moduł zawiera pytania odzyskiwania. Odpowiedzi są szyfrowane i zapisywane w lokalnej bazie kont.

## Konfiguracje poufne

- token SMS jest szyfrowany w aktywnej bazie,
- hasło SMTP jest szyfrowane w `ptms.db`,
- hasła użytkowników są szyfrowane w `users.db`.

Klucze szyfrujące są lokalnymi plikami w `~/.SerwisApp`.