# Zynced — komunikator (Windows + Android + strona PHP + API)

Pełny projekt: **aplikacja desktopowa (Python/CustomTkinter)**, **strona i API (PHP 8.4)**, **baza (MySQL/MariaDB)**, **instalator .exe**, **aplikacja mobilna (Kivy/APK)**, **przekaźnik głosu (opcjonalny, VPS)** i **skrypty .bat** automatyzujące wszystko.

> ⚠️ **Najpierw bezpieczeństwo.** Hasło do starej bazy (`de21.spaceify.eu`) zostało wklejone w wiadomości — **zmień je w panelu hostingu** (i hasło nowej bazy, jeśli kiedykolwiek je komuś pokazałeś/aś). Klucz Giphy też widać w rozmowie — jeśli to klucz produkcyjny, wygeneruj nowy.
> Aplikacja **nie zawiera żadnych haseł do bazy** — łączy się wyłącznie z API (PHP). Hasła istnieją tylko w `web/private/config.php` na serwerze i w `tools/local.env` na Twoim komputerze (oba pliki są w `.gitignore`).

---

## 1. Jak to działa (architektura)

```
 Windows (Zynced.exe) ─┐                      ┌───────────────┐
 Android (APK)  ───────┼── HTTPS ──► PHP API ─┤ MySQL/MariaDB │   (hosting PHP – fr1.spaceify.eu / zyncedstudio.spcfy.eu)
 Strona (index.php) ───┘            (long-poll └───────────────┘
                                     = wiadomości „na żywo”)

 Rozmowy / kamera / ekran:   klient ◄──── UDP P2P (STUN, hole punching) ────► klient     ← BEZ VPS, bez hostingu
                             (gdy P2P się nie uda:  klient ◄─ relay UDP 47100 (Twój VPS) ─► klient)  ← opcjonalnie
```

* **Czat w czasie rzeczywistym** – klient trzyma otwarte zapytanie `events/poll` (long-poll). Serwer odpowiada natychmiast, gdy pojawi się zdarzenie → wiadomość pojawia się od razu, **bez odświeżania widoku** (nowy wiersz jest dopisywany, nic się nie przebudowuje). Zdarzenia: wiadomości, edycje, reakcje, pisanie („X pisze…” + animowana kreska), znajomi, połączenia, ogłoszenia, bany.
* **Rozmowy głosowe/wideo/ekran działają bez VPS**: aplikacja pyta publiczny serwer STUN o swój adres, wymienia go przez API (sygnalizacja) i łączy się **bezpośrednio z drugim komputerem** (UDP). Każdy używa swojego łącza; kiedy nie jesteś w rozmowie – nic nie wysyłasz. Dla sieci, w których P2P jest niemożliwe (CGNAT), możesz opcjonalnie postawić **relay** na swoim VPS (rozdz. 9) — klient sam przełączy się na relay.
* **Klucz właściciela (owner key)** – losowy klucz zapisany w tabeli `owner_keys`, **zmienia się co 2 godziny** (rotacja leniwa + `cron/cleanup.php`). Wrażliwe operacje (zmiana ról adminów, optymalizacja/czyszczenie bazy, wylogowanie wszystkich, rotacja…) wymagają podania aktualnego klucza w nagłówku `X-Owner-Key`. Widzi go tylko konto `owner` w Panelu admina → zakładka **Klucz właściciela**. Poprzedni klucz działa jeszcze 2 minuty (okno przejściowe).

## 2. Struktura folderów

```
zynced/
├─ README.md, CHANGELOG.md
├─ database/      schema.sql  (+ db.txt = to samo, do wklejenia w phpMyAdmin → SQL)
├─ web/
│  ├─ public_html/    ← to wgrywasz do katalogu WWW (index.php, download.php, legal.php, api/, assets/, .htaccess)
│  ├─ private/        ← poza katalogiem WWW (config.php, lib/, cron/, lang/, legal/, storage/) – nikt z zewnątrz tego nie widzi
│  └─ nginx.conf.sample
├─ desktop/       aplikacja Windows: main.py + pakiet zynced/ (configplik.py = CAŁA konfiguracja klienta, lang/*.json)
├─ installer/     installer.py – kreator instalacji (regulaminy, licencje, akceptacja)
├─ mobile/        aplikacja Android (Kivy) + buildozer.spec
├─ server/relay/  przekaźnik UDP dla VPS (Ubuntu 24.04 ARM/x86) + install_vps.sh + unit systemd
├─ legal/         terms.txt, privacy.txt, eula.txt (używane przez instalator i stronę)
└─ tools/         wszystkie .bat (00…12), db_tool.py, deploy_web.py, make_release.py, build_installer.py, vps_deploy.ps1
```

## 3. PIERWSZE URUCHOMIENIE (krok po kroku)

Wymagania na Twoim PC: **Windows 10/11**, **Python 3.11+** (python.org, zaznacz *Add to PATH*). Hosting z **PHP 8.4** (rozszerzenia: `pdo_mysql`, `curl`, `gd`, `mbstring`, `openssl`, `json`) i MySQL/MariaDB.

1. **Skonfiguruj środowisko:** dwuklik `tools\00_setup.bat` (tworzy `.venv`, instaluje biblioteki, tworzy `tools\local.env` i `web\private\config.php` z szablonów).
2. **Uzupełnij hasła:**
   * `web\private\config.php` → `db.pass` (hasło bazy `s53410_baza`), `mail.pass` (**hasło aplikacji Gmail** – 16 znaków, konto Google → Bezpieczeństwo → Weryfikacja dwuetapowa → Hasła aplikacji), `calls.relay_secret` (jeśli używasz relay), `security.pepper` (dowolny długi losowy ciąg — **ustaw raz i nie zmieniaj**), opcjonalnie Stripe.
   * `tools\local.env` → dane bazy (jak wyżej) i dane FTP hostingu.
3. **Utwórz tabele:** dwuklik `tools\06_db_apply.bat` **albo** wklej zawartość `database\db.txt` do phpMyAdmin → zakładka *SQL* → *Wykonaj*. (Skrypt można uruchamiać wielokrotnie – niczego nie kasuje.)
4. **Wgraj stronę + API na hosting:** `tools\05_deploy_web.bat --config` (wgrywa kod i Twój `config.php`). Układ na hostingu:
   * katalog WWW (np. `/` lub `/public_html`) ← zawartość `web/public_html/`
   * katalog `private/` **najlepiej obok (nad) katalogiem WWW**; ustaw w `local.env`: `FTP_PRIVATE=/private`. Jeśli hosting nie pozwala wyjść poza katalog WWW, ustaw `FTP_PRIVATE=/private` **wewnątrz** WWW — `.htaccess` blokuje wtedy dostęp (na nginx dodaj blok z `web/nginx.conf.sample`).
   * Wejdź na `https://zyncedstudio.spcfy.eu` — powinna się pokazać strona główna, a `https://zyncedstudio.spcfy.eu/api/index.php?r=system/status` zwrócić JSON z `"ok":true`.
5. **Cron (zalecany)** w panelu hostingu, co 15 minut: `php /ścieżka/do/private/cron/cleanup.php` (usuwa wygasłe pliki/sesje, rotuje klucz właściciela). Bez crona też działa (sprzątanie jest „leniwe”), ale pliki po terminie znikają dokładnie dopiero po uruchomieniu sprzątania.
6. **Uruchom aplikację:** `tools\01_run_app.bat` → **Utwórz konto** → kod weryfikacyjny przyjdzie na e-mail (nadawca *Zynced Suport*, `zyncedstudio@gmail.com`).
7. **Zostań właścicielem:** po rejestracji i potwierdzeniu e-mail uruchom `tools\07_make_owner.bat` i podaj swój login. Zaloguj się ponownie → w pasku serwerów pojawi się tarcza 🛡 (Panel admina z animacją wejścia).
8. **Zbuduj .exe i instalator:** `tools\02_build_app.bat` → `tools\03_build_installer.bat` → `release\ZyncedSetup-1.0.0.exe`.
9. **Opublikuj wydanie** (żeby strona miała przycisk „Pobierz” i działały aktualizacje): `tools\04_make_release.bat` → `tools\05_deploy_web.bat --release`.
   (Skrót: `tools\11_build_all.bat` robi kroki 2→9 jednym kliknięciem.)

## 4. Co konfigurujesz i gdzie

| Plik | Co | Kto go widzi |
|---|---|---|
| `web/private/config.php` | baza, SMTP, Giphy, relay, płatności, plany/ceny, limity plików, limit IP/min (240), dni sesji (60) | tylko serwer |
| `tools/local.env` | baza (do narzędzi), FTP, VPS | tylko Ty |
| `desktop/zynced/configplik.py` | adres strony, wersja, motywy, domyślne ustawienia, limity jakości ekranu, STUN, rozmiary UI | wbudowany w aplikację (bez haseł) |
| tabela `settings` | tryb prac technicznych, rejestracja otwarta, ogłoszenie | Panel admina |

Zmiana ceny planów: `config.php → plans` (jedno miejsce; strona i aplikacja pobierają ceny z serwera).

## 5. Funkcje

* **Konta:** rejestracja z kodem e-mail, logowanie (bcrypt + obsługa starych hashy PHP `$2y$`), reset hasła, sesje 60 dni, lista/wylogowanie urządzeń, blokada po nieudanych próbach.
* **Czat:** serwery, kanały tekstowe/głosowe, DM, role z uprawnieniami, zaproszenia, odpowiedzi, edycja, usuwanie, **reakcje**, przypinanie, wyszukiwanie, **wskaźnik pisania + animowana kreska**, **czerwona linia „NOWE WIADOMOŚCI”**, separatory dni, kolorowe **emoji** (renderowane w kolorze) i skróty `:smile:`/`:)`, **biblioteka GIF** (Giphy), wiadomości głosowe, wzmianki `@login`.
* **Pliki:** do **3 GB** (Free) / **6 GB** (Basic) / **10 GB** (Elite), wysyłanie porcjami (wznawianie porcji), usuwanie po **5/10/25/30 dni** (+ **90 dni** w Basic/Elite), pobieranie z paskiem postępu. Dozwolony typ plików – wykonywalne/skrypty są blokowane.
* **Rozmowy:** głos, kamera, **udostępnianie ekranu** (Free 720p30, Basic Full HD 60, Elite 4K 60 – patrz uwaga w rozdz. 12), dzwonienie w DM z dzwonkiem, wyciszenie/ogłuszenie, push-to-talk (F8), wybór urządzeń.
* **Subskrypcje:** *Zynced Basic* 23,50 zł/mies. lub 200 zł/rok (zamiast 282 zł); *Zynced Elite* 55 zł/mies. lub 576 zł/rok (zamiast 660 zł). Co miesiąc **1000 Zncoins**. Zncoins kupują dekoracje awatara/profilu/banera/nicku/odznaki/motywy — albo kupujesz za PLN.
* **Panel admina** (role `admin`/`owner`): przegląd i statystyki, użytkownicy (ostrzeżenia, **ban**, **mute/kary**, **Zncoins**, **ręczne nadanie planu**, zmiana ról – klucz właściciela), **zgłoszenia**, **zamówienia** (ręczne potwierdzanie płatności), **produkty sklepu** (dodawanie/edycja), **baza danych** (ping, reset połączenia, czyszczenie, optymalizacja, wrażliwe operacje z kluczem), ogłoszenia dla wszystkich, **tryb prac technicznych**, dziennik audytu.
* **Personalizacja lokalna:** 7 motywów + własne kolory (Custom), kolor akcentu, skala interfejsu, rozmiar czcionki, zaokrąglenia, tryb kompaktowy, zegar 12/24h, animacje, GIF-y, dźwięki, tryb „nie przeszkadzać”, prywatność, profil (baner/awatar/kolory/bio/zaimki/status).
* **Wszystko w jednym oknie** – zero wyskakujących okienek (dialogi, powiadomienia i panele są wbudowane). Wyjątek: systemowe okno wyboru pliku.
* **Japoński styl** tylko na ekranie logowania/rejestracji (słońce, Fuji, fale seigaiha, sakura, 繋がる).

## 6. Płatności

* Domyślnie `payments.provider = manual`: klient składa zamówienie, widzi instrukcję (`manual_info`), a Ty w **Panelu admina → Zamówienia** klikasz *Potwierdź płatność* (plan/przedmiot aktywuje się od razu). Możesz też nadać plan ręcznie w karcie użytkownika.
* Automatycznie: ustaw `provider = stripe`, wpisz `stripe_secret` i `stripe_webhook`, a w Stripe dodaj webhook `https://zyncedstudio.spcfy.eu/api/index.php?r=billing/stripe` (zdarzenie `checkout.session.completed`). Plan aktywuje się sam.
* Do sprzedaży realnych usług skonsultuj z księgowym/prawnikiem: faktury, VAT, regulamin sklepu. Dołączone teksty prawne to **solidna baza, ale nie zastępują porady prawnej**.

## 7. Aktualizacje aplikacji (automatyczne)

Aplikacja co godzinę (i przy starcie) pyta `api → system/update`. Gdy jest nowsza wersja, u góry pojawia się fioletowy baner **„Dostępna aktualizacja → Aktualizuj”**: pobiera instalator, weryfikuje SHA-256 i uruchamia `ZyncedSetup.exe --update` (cicha aktualizacja, bez kreatora). Wymuszenie: `--mandatory` lub ustawienie `min_version` w tabeli `settings`.

**Jak wydać nową wersję:**
1. Zmień `APP_VERSION` w `desktop/zynced/configplik.py` (np. `1.0.1`) i dopisz sekcję `## [1.0.1]` w `CHANGELOG.md`.
2. Uruchom `tools\11_build_all.bat` (lub kroki 02 → 03 → 04 → `05_deploy_web.bat --release`).

**Jakie pliki trafiają na hosting przy aktualizacji:**
| Co zmieniłeś | Co wgrywasz | Polecenie |
|---|---|---|
| Kod aplikacji Windows | `private/storage/releases/manifest.json` + `files/ZyncedSetup-x.y.z.exe` | `05_deploy_web.bat --release` |
| Kod PHP / API / strona | `web/public_html/**`, `web/private/lib/**` (nie nadpisuj `config.php`) | `05_deploy_web.bat` |
| Konfiguracja serwera | `web/private/config.php` | `05_deploy_web.bat --config` |
| Nowy język lub poprawka tłumaczenia | `desktop/zynced/lang/<kod>.json` | `05_deploy_web.bat` (bez aktualizacji aplikacji!) |
| Nowe tabele/kolumny | `database/schema.sql` (dopisz `CREATE TABLE IF NOT EXISTS` / `ALTER`) | `06_db_apply.bat` |
| Relay na VPS | `server/relay/*` | `08_deploy_vps.bat` |

## 8. Języki (PL / EN + dowolne kolejne)

Każdy język to jeden plik `desktop/zynced/lang/<kod>.json` (np. `de.json`). Uruchom `tools\10_new_language.bat` (kopiuje `en.json`), przetłumacz wartości i zmień `_meta` (`name`, `flag`). Po `05_deploy_web.bat` plik trafia do `private/lang/` (użytkownicy **nie mają bezpośredniego dostępu** do tego katalogu) i aplikacje pobierają go **same** (`system/lang`) — pojawi się w *Ustawienia → Język* bez nowej wersji programu. Brakujące klucze automatycznie wracają do angielskiego.

## 9. Głos, kamera, ekran — z VPS i bez

**Bez VPS (domyślnie):** nic nie konfigurujesz. Ruch: komputer ↔ komputer (UDP), przez publiczne serwery STUN Google/Cloudflare (tylko do poznania adresu). Działa w większości domowych sieci. Przy problemach: sprawdź zaporę Windows (Zynced używa losowego portu UDP) i spróbuj ponownie.

**Z VPS (zalecane na produkcję):** relay jest tylko *planem B* (CGNAT, sieci firmowe) i **nie dekoduje rozmów**.

*Oracle Cloud Free Tier, Ubuntu 24.04 ARM, Pterodactyl* — relay używa **tylko UDP 47100** (wolny; zajęte porty: 22, 80, 443, 8080, 2022, 25565-25575, 30120, 40120, 3306), nie uruchamia żadnego serwera WWW, więc **nie koliduje** z panelem Pterodactyl ani z hostingiem stron. Zasoby: **~25–40 MB RAM**, **< 5 MB dysku**, CPU znikome (unit ma `MemoryMax=128M`, `CPUQuota=60%`). Ruch zależy od liczby osób na relayu: głos ≈ 130 kb/s na strumień; ekran 1080p ≈ kilkanaście Mb/s na odbiorcę — Free Tier ma 10 TB/mies.

**Instalacja jednym kliknięciem** — uzupełnij `VPS_HOST` w `tools\local.env`, potem `tools\08_deploy_vps.bat`. Albo ręcznie w **PowerShell**:

```powershell
# 1) połącz się z VPS (podmień IP i ścieżkę klucza)
ssh -i $env:USERPROFILE\.ssh\id_ed25519 ubuntu@TWOJE_IP

# 2) z Windows wyślij pliki relaya
scp -i $env:USERPROFILE\.ssh\id_ed25519 -r .\server\relay\* ubuntu@TWOJE_IP:~/zynced-relay/

# 3) zainstaluj usługę (wypisze RELAY_SECRET – skopiuj go do web\private\config.php)
ssh -i $env:USERPROFILE\.ssh\id_ed25519 -t ubuntu@TWOJE_IP "cd ~/zynced-relay && sudo bash install_vps.sh"

# 4) sprawdź działanie
ssh -i $env:USERPROFILE\.ssh\id_ed25519 ubuntu@TWOJE_IP "systemctl status zynced-relay --no-pager; sudo ss -ulpn | grep 47100"
ssh -i $env:USERPROFILE\.ssh\id_ed25519 ubuntu@TWOJE_IP "journalctl -u zynced-relay -n 30 --no-pager"
```

Potem **w konsoli Oracle Cloud** → Networking → VCN → Security List (lub NSG) → *Add Ingress Rule*: Source `0.0.0.0/0`, protokół **UDP**, port **47100**. W `web/private/config.php` ustaw `calls.relay_host` = IP VPS, `calls.relay_secret` = wygenerowany sekret → `05_deploy_web.bat --config`. Panel admina → Przegląd pokaże „Relay: OK”.

## 10. Aplikacja mobilna (Android)

`mobile/` zawiera lekkiego klienta Kivy (logowanie, lista serwerów/DM, czat na żywo, wysyłanie wiadomości). Budowa APK wymaga Linuxa: `tools\09_build_mobile.bat` (WSL2 + Ubuntu, instaluje buildozer). APK trafi do `mobile\bin\` i po `04_make_release.bat` na stronę (przycisk „Pobierz APK”). Rozmowy głosowe/ekran są w wersji desktop.

## 11. Bezpieczeństwo (lista kontrolna)

* Zmień hasła, które pojawiły się w rozmowach (patrz początek). `config.php` ma uprawnienia 640 i leży poza WWW.
* Katalog `private/` zablokowany (`.htaccess` + poza WWW). Pliki użytkowników leżą w `private/storage/uploads` pod losowymi nazwami i są wydawane tylko po autoryzacji (członkostwo w kanale).
* Limit zapytań na IP/min, tymczasowa blokada IP przy rażącym nadużyciu, blokada logowania po nieudanych próbach, limity per-akcja (rejestracja, kody, wysyłanie, GIF-y…). Za Cloudflare/proxy ustaw `trust_proxy = true`.
* Kody e-mail są jednorazowe, wygasają po 15 min i mają limit prób. Obrazy profilu są przekodowywane (usuwa to metadane i ewentualny ukryty kod).
* Ustaw w `config.php`: `debug = false` (produkcja). Włącz HTTPS (hosting zwykle robi to automatycznie).
* Zrób regularną kopię bazy (phpMyAdmin → Eksport) – pliki użytkowników celowo nie są archiwizowane.
* Strona **nie opisuje szczegółów szyfrowania/zabezpieczeń** (zgodnie z założeniem).

## 12. Uczciwe uwagi techniczne

* **Udostępnianie ekranu 4K/60:** limity planów (720p30 / 1080p60 / 4K60) są egzekwowane, ale rzeczywista jakość zależy od łącza i procesora — klatki są kodowane w JPEG przez Pythona z adaptacyjną jakością (ograniczenie wielkości klatki), więc 4K@60 bywa możliwe tylko w dobrych warunkach. To rozwiązanie „bez serwera”; pełna jakość jak w Discordzie wymagałaby kodeka sprzętowego (H.264/AV1) i serwera SFU.
* **GIF-y:** klucz Giphy „beta” ma limit zapytań (ok. 100/h). Odpowiedzi są cache’owane po stronie serwera (10 min), ale przy dużym ruchu złóż wniosek o klucz produkcyjny w Giphy Developers. Dostawcy z naprawdę nielimitowanym darmowym API nie ma.
* **Hosting współdzielony:** long-poll (10 s) zajmuje proces PHP. Przy dużym ruchu zmniejsz `realtime.wait` w config.php (np. 5) lub przenieś API na VPS (to samo `public_html`, osobny vhost na innym porcie niż 80/443/8080, np. za Caddy/nginx).
* **Pliki do 10 GB:** są wysyłane w porcjach (domyślnie 4 MB; jeśli hosting ogranicza `post_max_size`, zmniejsz `files.chunk_bytes`). Realny limit to miejsce na dysku hostingu (`files.total_quota_mult` ogranicza łączną pojemność na użytkownika).

## 13. Rozwiązywanie problemów

| Objaw | Co zrobić |
|---|---|
| Aplikacja: „Brak połączenia” | Sprawdź `https://…/api/index.php?r=system/status` w przeglądarce; zajrzyj do `private/storage/logs/` |
| `not_configured` | Brak `private/config.php` lub zła ścieżka — sprawdź `FTP_PRIVATE` |
| `db_unavailable` | Złe dane bazy w `config.php` / baza nie przyjmuje połączeń z hostingu |
| Brak maili z kodem | Uzupełnij `mail.pass` (hasło aplikacji Gmail). Kod zapisuje się w logu tylko przy `debug = true` |
| Brak awatarów/banerów | Rozszerzenie PHP `gd` musi być włączone |
| Brak dźwięku w rozmowie | `pip install sounddevice numpy`; wybierz urządzenia w Ustawieniach → Głos i wideo; sprawdź zaporę UDP |
| Log aplikacji | `%APPDATA%\Zynced\zynced.log` |

© Zynced Studio
