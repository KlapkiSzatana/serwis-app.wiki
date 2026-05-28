# Baza danych

## Silnik

Aplikacja używa SQLite. Inicjalizacja odbywa się w `modules/baza.py` przez funkcję `init_baza`.

## Główne tabele

### `zlecenia`

Przechowuje zlecenia serwisowe. Najważniejsze kolumny:

- `id` - techniczny identyfikator,
- `imie_nazwisko`,
- `telefon`,
- `email`,
- `sprzet`,
- `nr_seryjny`,
- `opis`,
- `uwagi`,
- `status`,
- `data_zlecenia`,
- `naprawa_opis`,
- `koszt_czesci`,
- `koszt_uslugi`,
- `pilne`,
- `nr_roczny`,
- `numer_format`,
- `wystawil`.

### `firma`

Dane firmy drukowane na dokumentach:

- nazwa,
- adres,
- telefon,
- e-mail,
- NIP,
- godziny otwarcia.

### `sms_config`

Konfiguracja SMSAPI zapisywana w aktywnej bazie. Token jest szyfrowany przez `modules/sms_store.py`.

### `smtp_config`

Tabela tworzona w głównej bazie dla zgodności struktury, ale faktyczna konfiguracja SMTP jest zapisywana przez `modules/smtp_store.py` w `~/.SerwisApp/ptms.db`.

### `czesci_zlecenia`

Lista części przypisanych do zlecenia:

- zlecenie,
- nazwa,
- cena brutto,
- data dodania.

### `gwarancje`

Wystawione gwarancje po zakończeniu naprawy:

- zlecenie,
- numer seryjny,
- sprzet,
- opis naprawy,
- data wystawienia,
- okres w miesiącach,
- data końca gwarancji.

## Migracje

Przy starcie aplikacja sprawdza brakujące kolumny i dodaje je do starszych baz. Dotyczy to m.in. `email`, `naprawa_opis`, kosztów, `pilne`, `nr_roczny`, `numer_format` i `wystawil`.

## Zmiana bazy

Zmiana bazy:

1. zapisuje nową ścieżkę do `bazadir.json`,
2. inicjalizuje strukturę bazy,
3. zamyka stare połączenie,
4. przestawia `config.DB_FILE`,
5. odświeża tabelę i status stopki.