# Uruchomienie i wymagania

## Start aplikacji

Główny punkt wejścia:

```bash
python serwis-app.py
```

Aplikacja korzysta z PySide6 i SQLite. Przy starcie wykonywane są kolejno:

1. instalacja tłumaczeń przez `modules/i18n.py`,
2. załadowanie konfiguracji z `~/.SerwisApp/config/config.ini`,
3. odczyt aktywnej ścieżki bazy z `~/.SerwisApp/config/bazadir.json`,
4. inicjalizacja bazy przez `modules/baza.py`,
5. logowanie użytkownika przez `modules/password_protection.py`,
6. budowa głównego okna przez `ui/ui_main.py`,
7. odświeżenie tabeli zleceń.

## Pierwsze uruchomienie

Przy pierwszym starcie aplikacja tworzy katalog `~/.SerwisApp` oraz podkatalogi konfiguracyjne. Jeśli nie ma wybranego języka, uruchamiany jest dialog wyboru języka. Jeśli nie ma bazy, tworzona jest lokalna baza SQLite.

## Główne okno

Główne okno pokazuje tabele zleceń, szybkie filtry statusu, filtr daty, wyszukiwarkę i przyciski operacyjne:

- `Dodaj` - nowe zlecenie,
- `Edytuj` - poprawa danych lub dopisanie naprawy,
- `Usuń` - usuniecie zlecenia,
- `Drukuj` - wydruk zlecenia lub raportu,
- `Zakończ` - zmiana statusu na ukończone,
- `Backup` - kopia i przywracanie,
- `Klienci` - baza kontrahentów.

## Zamykanie

Przy zamykaniu zapisywane są ustawienia okna, szerokości i widoczność kolumn, filtr statusu oraz wykonywany jest automatyczny backup, jeżeli włączono go w module kopii zapasowej.
