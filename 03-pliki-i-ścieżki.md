# Pliki i ścieżki

## Domyślny katalog aplikacji

Domyślny katalog użytkownika:

```text
~/.SerwisApp
```

Tworzony jest przez `setup/config.py` i moduły pomocnicze.

## Pliki globalne

W katalogu domyślnym znajdują się pliki globalne aplikacji:

- `config/config.ini` - ustawienia okna, kolumn, filtrów, języka i numeracji,
- `config/bazadir.json` - aktyywna ścieżka bazy,
- `logo/serwisapp.png` - logo firmy,
- `users.db` - konta użytkowników,
- `password_secret.key` - klucz szyfrowania haseł użytkowników,
- `sms_secret.key` - klucz szyfrowania tokenu SMS,
- `ptms.db` - konfiguracja SMTP,
- `secret.key` - klucz szyfrowania SMTP,
- `last_path.txt` - ostatnia ścieżka backupu,
- `przewodnik.pdf` - przewodnik kopiowany z zasobów aplikacji.

## Aktywny katalog bazy

Aktywna baza jest wskazywana przez `bazadir.json`. Domyślnie jest to:

```text
~/.SerwisApp/zlecenia.db
```

Po wybraniu innego katalogu w `Ustawienia -> Wybór ścieżki` aplikacja zapisuje tam plik:

```text
zlecenia.db
```

Do aktywnego katalogu bazy są też kierowane pliki robocze:

- `cennik.txt`,
- `czesci.txt`.

Dzięki temu można przełączać się między zestawami danych bez ręcznego kopiowania tych plików.

## Stare okno wyboru bazy

Menu `Narzędzia -> Wybierz Bazę Danych` nadal pozwala wybrać bazę lokalną lub wskazać konkretny plik SQLite jako bazę zdalną/sieciową. Nowe ustawienie `Wybór ścieżki` jest wygodniejszą wersją dla wyboru katalogu.