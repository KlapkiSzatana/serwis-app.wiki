# Komunikacja: e-mail i SMS

## E-mail

Za wysyłkę odpowiada `modules/mail.py`. Konfiguracja SMTP jest pobierana przez `modules/smtp_store.py`.

Konfiguracja obejmuje:

- serwer SMTP,
- port,
- adres nadawcy,
- hasło lub token aplikacji.

Hasło jest szyfrowane kluczem z `~/.SerwisApp/secret.key` i trzymane w `~/.SerwisApp/ptms.db`.

## Wysyłka z kontekstu zlecenia

Z menu kontekstowego tabeli można wybrać `Wyślij Email Do Klienta`. Aplikacja:

1. pobiera e-mail klienta ze zlecenia,
2. formatuje numer zlecenia,
3. pobiera dane firmy,
4. otwiera okno maila z przygotowanym podpisem.

## SMS

SMS obsługuje `modules/sms.py`, a zapis konfiguracji `modules/sms_store.py`.

Konfiguracja SMSAPI:

- token OAuth,
- nazwa nadawcy.

Token jest szyfrowany kluczem `~/.SerwisApp/sms_secret.key` i zapisywany w tabeli `sms_config` aktywnej bazy.

## Wysyłka SMS z kontekstu zlecenia

Z menu kontekstowego tabeli można wybrać `Wyślij SMS Do Klienta`. Aplikacja:

1. pobiera telefon, sprzęt i datę zlecenia,
2. formatuje numer zlecenia,
3. otwiera okno SMS,
4. wysyła wiadomość przez SMSAPI.

## Limity SMS

Okno SMS liczy znaki i liczbę wiadomości. Polskie znaki skracają limit pojedynczej wiadomości.