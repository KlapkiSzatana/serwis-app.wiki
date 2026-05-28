# SerwisApp Wiki

To wiki opisuje zasadę działania aplikacji, jej pliki, bazę danych i najważniejsze przepływy pracy.

## Podstrony

- [Uruchomienie i wymagania](01-uruchomienie)
- [Architektura aplikacji](02-architektura)
- [Pliki i ścieżki](03-pliki-i-ścieżki)
- [Baza danych](04-baza-danych)
- [Ustawienia](05-ustawienia)
- [Zlecenia i klienci](06-zlecenia-i-klienci)
- [Komunikacja: e-mail i SMS](07-komunikacja)
- [Wydruki i raporty](08-wydruki-raporty)
- [Backup i przywracanie](09-backup-i-przywracanie)
- [Konta i bezpieczeństwo](10-konta-i-bezpieczenstwo)
- [Tłumaczenia](11-tlumaczenia)
- [Utrzymanie i rozwój](12-utrzymanie-i-rozwoj)

## Najkrótszy opis

SerwisApp to desktopowa aplikacja PySide6 do prowadzenia zleceń serwisowych. Glównym plikiem startowym jest `serwis-app.py`, UI buduje `ui/ui_main.py`, a logika funkcji jest rozbita na moduły w katalogu `modules/`.

Najważniejsze dane biznesowe są w bazie SQLite `zlecenia.db`. Aktywna scieżka bazy jest zapamiętywana w `bazadir.json`, a domyślnie aplikacja pracuje w katalogu `~/.SerwisApp`.