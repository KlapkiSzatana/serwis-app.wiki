# Utrzymanie i rozwój

## Kontrola składni

Podstawowa kontrola po zmianach:

```bash
python -m py_compile serwis-app.py modules/*.py setup/*.py ui/*.py
```

## Najczęstsze miejsca zmian

- nowe pola zleceń - `modules/zlecenia.py`, `modules/baza.py`, `modules/odswiez_tabele.py`, wydruki,
- nowe ustawienie - `modules/ustawienia.py` i zwykle `setup/config.py`,
- nowe kolumny bazy - migracja w `modules/baza.py`,
- nowe menu - `ui/ui_main.py`,
- nowe tłumaczenie - `locales/*.json`,
- nowe raporty - `modules/raport.py`,
- nowe wydruki - `modules/drukowanie.py`.

## Zasady bezpiecznej zmiany bazy

1. Dodaj kolumnę w `CREATE TABLE`.
2. Dodaj migracje `ALTER TABLE` dla starszych baz.
3. Upewnij się, że kod radzi sobie z brakiem kolumny przy starszych danych.
4. Sprawdź wydruki i raporty, jeżeli pole jest pokazywane klientowi.

## Zasady zmiany ustawień

Ustawienia globalne trzymaj w `config.ini`, a dane zależne od bazy w aktywnej bazie SQLite. Jeżeli ustawienie ma się przełączać razem z katalogiem bazy, powinno być zapisane w aktywnym katalogu lub samej bazie.

## Dialogi plików

Na KDE natywne dialogi mogą zgłaszać komunikat `kf.kio.widgets.kdirmodel: protocol mismatch`. Dla lokalnych ścieżek bezpieczniej używać:

```python
QFileDialog.Option.DontUseNativeDialog
```

oraz przekazywać istniejący, absolutny katalog startowy.

## Przełączanie bazy

Przełączanie bazy jest centralnie obsługiwane w `serwis-app.py` przez funkcję `przelacz_baze`. Jeżeli nowy moduł trzyma otwarte połączenie z bazą, powinien korzystać z aktualnego `conn`, `c` przekazywanego z głównego okna, a nie zapamiętywać starego połączenia na stałe.