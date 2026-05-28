# Backup i przywracanie

## Moduł

Backup jest w `modules/backup.py`.

## Tworzenie kopii

Backup tworzy plik ZIP z rozszerzeniem `.bak`. Kopiowany jest katalog:

```text
~/.SerwisApp
```

Podczas pakowania pomijane są pliki SQLite `-wal` i `-shm`.

## Ostatnia ścieżka

Ostatnia wybrana ścieżka zapisu kopii jest trzymana w:

```text
~/.SerwisApp/last_path.txt
```

## Automatyczny backup

Opcja automatycznego backupu jest zapisywana w `config.ini` w sekcji `BACKUP`. Jeśli jest włączona, aplikacja wykonuje kopię przy zamykaniu.

## Przywracanie

Przywracanie rozpakowuje kopię do katalogu aplikacji. W praktyce należy traktować to jako operację administracyjną, bo nadpisuje aktualne pliki aplikacji w `~/.SerwisApp`.

## Uwaga przy nowym wyborze katalogu bazy

Nowy aktywny katalog bazy może znajdować się poza `~/.SerwisApp`. Standardowy backup kopiuje katalog `~/.SerwisApp`, więc przy pracy na zewnętrznym katalogu bazy trzeba upewnić się, że sam plik `zlecenia.db` i pliki robocze w aktywnym katalogu też są objęte procedurą kopii.