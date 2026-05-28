# Ustawienia

Centralne okno ustawień jest w `modules/ustawienia.py`.

## Układ okna

Lewa kolumna:

- `Firma z logo`,
- `Konfiguracja e-mail`.

Prawa kolumna:

- `Numeracja`,
- `Wybór języka`,
- `Konfiguracja SMS`,
- `Konta`,
- `Wybór ścieżki`.

## Firma z logo

Administrator może edytować dane firmy i wgrać logo PNG. Dane firmy są trzymane w tabeli `firma` aktywnej bazy. Logo jest globalne i zapisywane jako:

```text
~/.SerwisApp/logo/serwisapp.png
```

## E-mail

Konfiguracja SMTP obejmuje:

- serwer,
- port,
- adres e-mail,
- hasło lub token aplikacji.

Hasło jest szyfrowane i zapisywane przez `modules/smtp_store.py`.

## Numeracja

Wzór numeracji zapisuje `modules/numeracja.py` w `config.ini`. Domyślny format:

```text
NR/MM/RRRR
```

Dostępne tokeny:

- `NR` - kolejny numer,
- `MM` lub `M` - miesiąc,
- `RRRR` lub `RR` - rok,
- `DD` lub `D` - dzień,
- `ID` - identyfikator z bazy.

Zmiana numeracji dotyczy nowych zleceń. Stare zachowują format zapisany w kolumnie `numer_format`.

## Wybór języka

Wybór w comboboxie nie zmienia języka automatycznie. Język zmienia się dopiero po kliknięciu `Zapisz język`. Konfiguracja jest zapisywana w sekcji `APP` pliku `config.ini`.

## SMS

W ustawieniach SMS zapisuje się token SMSAPI i nazwę nadawcy. Token jest szyfrowany, a konfiguracja trafia do aktywnej bazy.

## Konta

Sekcja pokazuje aktywnego użytkownika i rolę oraz otwiera menedżer kont.

## Wybór ścieżki

Sekcja pozwala wskazać katalog bazy. Aplikacja tworzy w nim `zlecenia.db`, jeżeli plik nie istnieje. Jeżeli nie zmienisz ścieżki, aplikacja działa jak dotychczas na domyślnym katalogu `~/.SerwisApp`.