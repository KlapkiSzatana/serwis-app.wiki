# SerwisApp Wiki

To wiki opisuje zasadę działania aplikacji, jej pliki, bazę danych i najważniejsze przepływy pracy.

## Podstrony

- [Uruchomienie i wymagania](01-uruchomienie.md)
- [Architektura aplikacji](02-architektura.md)
- [Pliki i scieżki](03-pliki-i-sciezki.md)
- [Baza danych](04-baza-danych.md)
- [Ustawienia](05-ustawienia.md)
- [Zlecenia i klienci](06-zlecenia-i-klienci.md)
- [Komunikacja: e-mail i SMS](07-komunikacja.md)
- [Wydruki i raporty](08-wydruki-raporty.md)
- [Backup i przywracanie](09-backup-i-przywracanie.md)
- [Konta i bezpieczeństwo](10-konta-i-bezpieczenstwo.md)
- [Tłumaczenia](11-tlumaczenia.md)
- [Utrzymanie i rozwój](12-utrzymanie-i-rozwoj.md)

## Najkrótszy opis

SerwisApp to desktopowa aplikacja PySide6 do prowadzenia zleceń serwisowych. Glównym plikiem startowym jest `serwis-app.py`, UI buduje `ui/ui_main.py`, a logika funkcji jest rozbita na moduły w katalogu `modules/`.

Najważniejsze dane biznesowe są w bazie SQLite `zlecenia.db`. Aktywna scieżka bazy jest zapamiętywana w `bazadir.json`, a domyślnie aplikacja pracuje w katalogu `~/.SerwisApp`.