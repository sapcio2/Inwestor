# Inwestor 5.0 RC1

**Inwestor** to aplikacja do zarządzania portfelem inwestycyjnym, analizy spółek oraz wspomagania decyzji inwestycyjnych.

Wersja **5.0 RC1** rozwija projekt w kierunku kompletnej aplikacji webowej działającej na własnym serwerze. Łączy portfel, dane rynkowe, analizę fundamentalną i techniczną, wyceny, raporty, automatyzację oraz integrację z Home Assistant.

> **Status:** Release Candidate
> **Platformy:** Linux AppImage, Debian / Ubuntu (DEB), Linux Portable, Windows Standard i Windows USB
> **Wydania:** [Pobierz instalatory](https://github.com/sapcio2/Inwestor/releases)

## Pobierz Inwestora 5.0

Najnowsze wydanie Linux to **[Inwestor 5.0 RC1.5](https://github.com/sapcio2/Inwestor/releases/tag/v5.0-rc1.5-linux)**. Zawiera AppImage, pakiet DEB (Debian / Ubuntu) oraz osobne archiwum Linux Portable.

| Platforma | Wersja | Pobieranie |
| --- | --- | --- |
| **Linux AppImage (x86_64)** | RC1.5 | [Pobierz AppImage](https://github.com/sapcio2/Inwestor/releases/download/v5.0-rc1.5-linux/Inwestor-5.0-RC1.5-linux-x86_64.AppImage) · [SHA256](https://github.com/sapcio2/Inwestor/releases/download/v5.0-rc1.5-linux/Inwestor-5.0-RC1.5-linux-x86_64.AppImage.sha256) |
| **Linux Debian / Ubuntu (amd64)** | RC1.5, pakiet `.deb` | [Pobierz Linux DEB](https://github.com/sapcio2/Inwestor/releases/download/v5.0-rc1.5-linux/Inwestor-5.0-RC1.5-linux-amd64.deb) · [SHA256](https://github.com/sapcio2/Inwestor/releases/download/v5.0-rc1.5-linux/Inwestor-5.0-RC1.5-linux-amd64.deb.sha256) |
| **Linux Portable** | RC1.5, archiwum `.zip` | [Pobierz Linux Portable](https://github.com/sapcio2/Inwestor/releases/download/v5.0-rc1.5-linux/Inwestor-5.0-RC1.5-Linux-Portable.zip) · [SHA256](https://github.com/sapcio2/Inwestor/releases/download/v5.0-rc1.5-linux/Inwestor-5.0-RC1.5-Linux-Portable.zip.sha256) |
| **Windows Standard (x64)** | Preview, archiwum `.zip` | [Pobierz Windows Standard](https://github.com/sapcio2/Inwestor/releases/tag/v5.0-win1.9d-preview) |
| **Windows USB (x64)** | Preview, archiwum `.zip` | [Pobierz Windows USB](https://github.com/sapcio2/Inwestor/releases/tag/v5.0-win1.9d-preview) |

> Wydania mają status RC lub Preview. Przed instalacją lub aktualizacją na danych produkcyjnych wykonaj kopię zapasową.

## Financial Manager — XTB

Bezpłatna aplikacja uzupełniająca Inwestor 5.0, umożliwiająca monitorowanie kapitału, majątku oraz wyników inwestycyjnych na rachunkach XTB.

- Obsługa rachunków PLN, USD, EUR, IKE i OKI.
- Rejestr wpłat, wypłat i transferów.
- Automatyczna integracja z API Inwestora.
- Historia majątku i wykresy.
- Automatyczne kopie zapasowe.
- Licencja GNU GPL v3.

Aplikacja działa lokalnie w przeglądarce. Instalator Linux został przetestowany na Debianie 13. Wymaga działającego backendu Inwestora i tokenu API.

- [Kod źródłowy i dokumentacja](https://github.com/sapcio2/Financial-Manager-XTB)
- [Pobierz Financial Manager — XTB](https://github.com/sapcio2/Financial-Manager-XTB/releases/latest)

## ☕ Wesprzyj rozwój Inwestora 5.0

Dotychczasowe wydania Inwestora 5.0 zostały udostępnione na warunkach **GNU GPLv3**. Prawa przyznane odbiorcom tych wydań pozostają w mocy.

Planowany model **Freeware / Closed Source** dotyczy wyłącznie ewentualnych przyszłych wydań i **nie został jeszcze wprowadzony**.

**Kod źródłowy wcześniejszych wydań:** sposób udostępnienia odpowiadającego kodu źródłowego dla opublikowanych instalatorów GPLv3 wymaga jeszcze uporządkowania. W sprawie konkretnego wydania można skontaktować się z autorem przez [GitHub Issues](https://github.com/sapcio2/Inwestor/issues), podając wersję i nazwę instalatora. Kontakt nie zastępuje obowiązków GPLv3.

Jeśli aplikacja jest dla Ciebie przydatna, możesz dobrowolnie wesprzeć jej dalszy rozwój.

[![Buy Me a Coffee](https://img.shields.io/badge/Buy_Me_a_Coffee-Wesprzyj_projekt-FFDD00?logo=buymeacoffee&logoColor=black)](https://buymeacoffee.com/inwestor5)

Wsparcie jest całkowicie dobrowolne i nie jest wymagane do korzystania z aplikacji.

## Zrzuty ekranu

Zrzuty prezentują interfejs aplikacji, w tym konto demonstracyjne. Oceny raportów i spółek nie stanowią rekomendacji inwestycyjnych.

### Dashboard
![Główny Dashboard](docs/screenshots/dashboard.png)
*Główny panel aplikacji webowej.*

### AI Decision Center
![Ranking analityczny](docs/screenshots/decision_center.png)
*Ranking, priorytety i jakość danych.*

![Szczegóły analizy](docs/screenshots/decision_details.png)
*Wycena, ryzyko historyczne i filary oceny.*

### Market Intelligence
![Wyceny Fair Value](docs/screenshots/market_intelligence.png)
*Analiza fundamentalna i Fair Value.*

### Report Center
![Automatyczna ocena raportu](docs/screenshots/report_center.png)
*Ocena konkretnego raportu finansowego i jej uzasadnienie; nie jest rekomendacją kupna akcji.*

## Galeria Home Assistant

Integracja umożliwia prezentowanie danych Inwestora i wybranych sygnałów w Home Assistant. Szczegóły: [instrukcja instalacji i konfiguracji](docs/HOME_ASSISTANT.md).

### Konfiguracja integracji
![Konfiguracja integracji Home Assistant](docs/screenshots/home_assistant/configuration.png)

### Portfel demonstracyjny
![Portfel demonstracyjny w Home Assistant](docs/screenshots/home_assistant/portfolio_demo.png)

### Raporty finansowe
![Raporty finansowe w Home Assistant](docs/screenshots/home_assistant/reports.png)

### Dywidendy
![Dywidendy w Home Assistant — dane prywatne zasłonięte](docs/screenshots/home_assistant/dividends_redacted.png)

### Sygnały kupna
![Sygnały kupna w Home Assistant](docs/screenshots/home_assistant/signals.png)

### Stan systemu
![Stan systemu w Home Assistant](docs/screenshots/home_assistant/system.png)

## Najważniejsze możliwości

### Portfel
- obsługa wielu rachunków inwestycyjnych,
- import operacji i transakcji XTB,
- bieżąca wartość portfela,
- wynik i historia wyników,
- analiza benchmarków,
- historia transakcji,
- plan kapitału i prywatna rezerwa gotówkowa,
- symulator portfela.

### Watchlista i rynek
- Watchlista 2.0,
- notowania GPW i USA,
- skaner rynku,
- historia kursu spółki,
- wskaźniki techniczne,
- podgląd arkusza zleceń BID/ASK,
- automatyczna aktualizacja danych.

### Decision Center
System wspomagający podejmowanie decyzji inwestycyjnych na podstawie wielu niezależnych źródeł danych.

Obejmuje m.in. poziomy decyzji i sygnały kupna, historię decyzji, ocenę jakości i kompletności danych, Decision Evidence, kolejkę działań oraz priorytety inwestycyjne.

Inwestor nie składa automatycznie zleceń maklerskich.

### Composite Rating
Composite Rating łączy wyniki różnych obszarów analizy w jeden widok pomagający porównywać spółki i ustalać priorytety. Obejmuje ranking, priorytety, szczegóły decyzji, ocenę jakości danych i kolejkę działań.

### Market Intelligence
Moduł analizy fundamentalnej obejmuje dane fundamentalne, sprawozdania finansowe, automatyczne pobieranie danych, Fair Value, wyceny porównawcze, kartę spółki oraz historię danych.

### Financial Health
Ocena kondycji finansowej spółek wykorzystuje m.in.:
- **Piotroski F-Score**,
- **Altman Z-Score**,
- **Beneish M-Score**.

Silnik kontroluje również kompletność danych potrzebnych do wyliczenia poszczególnych modeli.

### Dividend Center
Centrum Dywidend łączy rzeczywiste wypłaty zaimportowane z XTB, nadchodzące dywidendy, informacje o posiadanych akcjach, prognozowane kwoty brutto oraz filtrowanie według rachunku.

### Report Center
Centrum Raportów prezentuje nadchodzące publikacje wyników spółek i łączy je z kontekstem portfela, Watchlisty, danych fundamentalnych i ocen spółek.

### Automatyzacja
Inwestor posiada backend automatyzacji umożliwiający okresowe odświeżanie danych rynkowych i wykonywanie pełnych aktualizacji. System rozróżnia m.in. sesje GPW i USA oraz stan aktualności danych.

### Home Assistant

[Instrukcja instalacji i konfiguracji integracji Home Assistant](docs/HOME_ASSISTANT.md)

Integracja z Home Assistant obejmuje m.in. bezpieczny dostęp przez API token, monitoring stanu Inwestora, kontrolę aktualności danych, dane rynkowe, sygnały kupna, historię zmian sygnałów, dane dywidendowe, karty i sensory oraz powiadomienia mobilne dla wybranych zdarzeń.

### Wielu użytkowników
Wersja 5.0 posiada system użytkowników i mechanizmy izolacji prywatnych danych pomiędzy kontami, w tym logowanie, administratora, zarządzanie użytkownikami, sesje, API tokeny oraz prywatne Watchlisty i dane użytkownika.

## Instalacja na Debianie / Ubuntu

Najprostszą metodą instalacji jest pobranie aktualnego pakietu DEB z [wydania Inwestor 5.0 RC1.5](https://github.com/sapcio2/Inwestor/releases/tag/v5.0-rc1.5-linux), a następnie uruchomienie w katalogu pobranego pliku:

```bash
sudo apt install ./Inwestor-5.0-RC1.5-linux-amd64.deb
```

Dla systemów, na których wygodniejsza jest wersja przenośna, dostępny jest również AppImage. Osobny pakiet **Linux Portable** można pobrać jako [archiwum ZIP RC1.5](https://github.com/sapcio2/Inwestor/releases/download/v5.0-rc1.5-linux/Inwestor-5.0-RC1.5-Linux-Portable.zip). Po rozpakowaniu uruchom `start.sh` lub `Uruchom_Inwestor.sh` zgodnie z instrukcją w archiwum.

Pakiet instaluje aplikację w `/opt/inwestor/AppDir` oraz usługę systemd `inwestor-backend.service`.

Stan usługi:

```bash
systemctl status inwestor-backend.service
```

## Pakiety Linux — Inwestor 5.0 RC1.5

Pliki instalacyjne są publikowane w [wydaniu RC1.5](https://github.com/sapcio2/Inwestor/releases/tag/v5.0-rc1.5-linux).

### Debian / Ubuntu (amd64)
- **Plik:** `Inwestor-5.0-RC1.5-linux-amd64.deb`
- **Package:** `inwestor`
- **Version pakietu:** `5.0.rc1`
- **Architecture:** `amd64`
- **SHA256:** `db7532aa1299d5ecd0cab1c63c181c0538e38ada4ce5528e145daf697025376d`

Weryfikacja:

```bash
sha256sum Inwestor-5.0-RC1.5-linux-amd64.deb
```

### Linux AppImage (x86_64)
- **Plik:** `Inwestor-5.0-RC1.5-linux-x86_64.AppImage`
- **SHA256:** `3cc74990f261c9f87fe3f13c5af8a5bbdfd3cdaea8adb84ceaf16ae9ceb43d0c`

Weryfikacja:

```bash
sha256sum Inwestor-5.0-RC1.5-linux-x86_64.AppImage
```

### Linux Portable (x86_64)
- **Plik:** `Inwestor-5.0-RC1.5-Linux-Portable.zip`
- **SHA256:** `4b37c71c818d9a7fbdb9edfa31488456d23ff7a8f20ce5ce3cdcc7638d24c05b`
- **Pobieranie:** [archiwum ZIP](https://github.com/sapcio2/Inwestor/releases/download/v5.0-rc1.5-linux/Inwestor-5.0-RC1.5-Linux-Portable.zip)
- **Suma kontrolna:** [plik SHA256](https://github.com/sapcio2/Inwestor/releases/download/v5.0-rc1.5-linux/Inwestor-5.0-RC1.5-Linux-Portable.zip.sha256)

Weryfikacja po pobraniu:

```bash
sha256sum -c Inwestor-5.0-RC1.5-Linux-Portable.zip.sha256
```

## Dane aplikacji

Dane użytkownika nie są częścią kodu źródłowego ani pakietu publikowanego w repozytorium. Inwestor wykorzystuje własną bazę SQLite oraz mechanizmy migracji schematu bazy danych.

Przed aktualizacją produkcyjnej instalacji zalecane jest wykonanie kopii zapasowej danych.

## Bezpieczeństwo

Repozytorium nie powinno zawierać baz danych użytkownika, raportów XTB użytkownika, tokenów API, haseł, plików `.env`, prywatnych kluczy ani certyfikatów.

Nigdy nie publikuj takich danych w zgłoszeniach GitHub ani w commitach.

## Wersja RC

**5.0 RC1.5 jest wydaniem z linii Release Candidate.**

Projekt jest aktywnie rozwijany. Przed użyciem nowej wersji na danych produkcyjnych zalecane jest posiadanie aktualnej kopii zapasowej.

## Zastrzeżenie

Inwestor jest narzędziem analitycznym i wspomagającym zarządzanie portfelem.

Prezentowane oceny, wyceny, sygnały, rankingi i inne wyniki analiz **nie stanowią rekomendacji inwestycyjnej**. Decyzje inwestycyjne użytkownik podejmuje samodzielnie.

## Pierwsze uruchomienie i automatyczne aktualizacje

Po instalacji pakietu Debian `.deb` aplikacja działa jako usługa systemowa z dedykowanym użytkownikiem systemowym `inwestor`. **Nie jest to konto do logowania w interfejsie WWW.**

1. Otwórz interfejs WWW Inwestora pod adresem serwera i portem skonfigurowanym podczas instalacji (zwykle `http://ADRES_SERWERA:8000`).
2. Przy pierwszym wejściu utwórz **pierwszego administratora aplikacji**. Wybierz nazwę użytkownika i hasło (minimum 12 znaków). To osobne konto aplikacyjne, niezależne od konta systemowego `inwestor`.
3. Zaloguj się na utworzone konto.
4. Zaimportuj własny raport transakcji z **XTB** w odpowiedniej funkcji importu. **Import XTB nie jest częścią automatycznej pełnej aktualizacji** — bez importu historia transakcji i stan portfela mogą być niekompletne.

### Automatyczna pełna aktualizacja

Inwestor ma harmonogram pełnej aktualizacji danych. **Domyślny termin to 03:00 czasu `Europe/Warsaw`**; w konkretnej instalacji godzina może zostać zmieniona. Aktualizacja obejmuje m.in. notowania, skaner rynku, dane fundamentalne i rankingi. Wykonywanie pełnej aktualizacji **przy każdym uruchomieniu aplikacji nie jest tu deklarowane**.

Pierwsze pobranie danych może potrwać dłużej. Aktualizacja danych rynkowych **nie pobiera automatycznie raportów XTB**. Po aktualizacji pakietu warto sprawdzić ustawienia harmonogramu, jeżeli były dostosowywane do lokalnych zadań kopii zapasowych.
