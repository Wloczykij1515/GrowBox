# 🌱 Smart GrowBox – ESP32

![ESP32](https://img.shields.io/badge/ESP32-IoT-blue)
![Status](https://img.shields.io/badge/Status-In%20Development-orange)
![Automation](https://img.shields.io/badge/Automation-Smart%20GrowBox-green)
![Platform](https://img.shields.io/badge/Platform-Embedded-lightgrey)

## 📖 O projekcie

Smart GrowBox to projekt w pełni zautomatyzowanego systemu
do uprawy roślin w kontrolowanych warunkach środowiskowych,
opartego na mikrokontrolerze ESP32.

Głównym celem projektu jest zapewnienie optymalnych warunków
do rozwoju roślin poprzez ciągłe monitorowanie parametrów
środowiskowych oraz automatyczne sterowanie urządzeniami
znajdującymi się wewnątrz growboxa.

System będzie przesyłał dane do telefonu za pośrednictwem
sieci Wi-Fi, umożliwiając użytkownikowi zdalne monitorowanie
warunków panujących wewnątrz growboxa w czasie rzeczywistym.

## 🎯 Główne funkcjonalności

- 🌡️ Pomiar temperatury w dwóch punktach growboxa
- 💧 Pomiar wilgotności powietrza w dwóch punktach
- 🌀 Automatyczne sterowanie wentylacją
- 💨 Automatyczne sterowanie nawilżaczem powietrza
- 💡 Sterowanie oświetleniem LED według harmonogramu
- 📱 Zdalne monitorowanie parametrów na telefonie
- 📡 Bezprzewodowa komunikacja przez Wi-Fi
- 🔔 Powiadomienia o przekroczeniu ustalonych wartości
- 📊 Rejestrowanie historii pomiarów
- ⚙️ Możliwość konfiguracji parametrów środowiskowych

## 🔧 Wykorzystane komponenty

| Komponent | Ilość | Zastosowanie |
|-----------|:-----:|--------------|
| ESP32 | 1 | Główna jednostka sterująca i komunikacja Wi-Fi |
| Czujnik wilgotności | 2 | Pomiar wilgotności powietrza |
| Czujnik temperatury | 2 | Pomiar temperatury |
| MOSFET AO3400A | 3 | Sterowanie urządzeniami wykonawczymi |
| Wentylator | 3 | Wymiana i cyrkulacja powietrza |
| Lampa LED Full Spectrum | 1 | Oświetlenie wspomagające wzrost roślin |
| Nawilżacz powietrza | 1 | Regulacja wilgotności powietrza |

## 🧠 Zasada działania

Centralnym elementem systemu jest mikrokontroler ESP32,
który cyklicznie odczytuje dane z czujników temperatury
i wilgotności rozmieszczonych wewnątrz growboxa.

Na podstawie zebranych danych oraz zdefiniowanych przez
użytkownika wartości docelowych system automatycznie
podejmuje decyzje dotyczące pracy poszczególnych urządzeń.

### 🌡️ Regulacja temperatury

- Odczyt temperatury z dwóch niezależnych czujników.
- Porównanie pomiarów z ustalonym zakresem temperatury.
- Zwiększenie wentylacji po przekroczeniu górnego progu.
- Zmniejszenie wentylacji po powrocie do właściwego zakresu.

### 💧 Regulacja wilgotności

- Monitorowanie wilgotności powietrza.
- Uruchomienie nawilżacza przy zbyt niskiej wilgotności.
- Wyłączenie nawilżacza po osiągnięciu wartości docelowej.
- Zwiększenie wymiany powietrza przy nadmiernej wilgotności,
  jeżeli pozwalają na to warunki otoczenia.

### 🌀 System wentylacji

Planowany układ trzech wentylatorów obejmuje:

- **Wentylator nawiewny** – dostarczanie świeżego powietrza.
- **Wentylator wyciągowy** – odprowadzanie ciepłego
  i wilgotnego powietrza.
- **Wentylator cyrkulacyjny** – zapewnienie równomiernego
  rozprowadzenia powietrza wewnątrz growboxa.

### 💡 System oświetlenia

Lampa LED o pełnym spektrum światła będzie sterowana
automatycznie na podstawie skonfigurowanego harmonogramu
dobowego, umożliwiając symulację naturalnego cyklu dnia
i nocy.

## 🏗️ Architektura systemu

```mermaid
flowchart TD
    A[2x Czujnik temperatury] --> E[ESP32]
    B[2x Czujnik wilgotności] --> E

    E --> C[Układ sterowania MOSFET]
    C --> F[3x Wentylator]

    E --> G[Sterowanie oświetleniem]
    G --> H[Lampa LED Full Spectrum]

    E --> I[Sterowanie nawilżaczem]
    I --> J[Nawilżacz powietrza]

    E <-->|Wi-Fi| K[Aplikacja mobilna]
```

## Schemat elektroniczny systemu
[![Schemat GrowBox](schemat.png)](https://app.cirkitdesigner.com/project/122d1087-5a2c-4b58-a688-ed95eac112e6?view=interactive_preview)

## 📱 Monitorowanie zdalne

System będzie umożliwiał użytkownikowi sprawdzanie aktualnego
stanu growboxa z poziomu telefonu.

### Planowane funkcje aplikacji

- Podgląd aktualnej temperatury i wilgotności.
- Niezależny podgląd każdego czujnika.
- Podgląd stanu pracy wentylatorów.
- Podgląd stanu oświetlenia i nawilżacza.
- Wyświetlanie wykresów historycznych.
- Konfiguracja wartości docelowych.
- Ręczne sterowanie urządzeniami.
- Otrzymywanie powiadomień o nieprawidłowościach.

### Przykładowy widok danych

| Parametr | Wartość |
|----------|---------|
| 🌡️ Temperatura 1 | 24.5°C |
| 🌡️ Temperatura 2 | 25.1°C |
| 💧 Wilgotność 1 | 65% |
| 💧 Wilgotność 2 | 63% |
| 🌀 Wentylator nawiewny | 🟢 ON |
| 🌀 Wentylator wyciągowy | 🟢 ON |
| 🌀 Wentylator cyrkulacyjny | 🟢 ON |
| 💡 Oświetlenie LED | 🟢 ON |
| 💨 Nawilżacz | 🔴 OFF |
| 📡 Połączenie Wi-Fi | 🟢 Online |
| ⚙️ Tryb pracy | Automatyczny |

> Powyższe dane są przykładowe i służą wyłącznie
> do zaprezentowania działania systemu.

## ⚙️ Tryby pracy

### Tryb automatyczny

ESP32 samodzielnie zarządza urządzeniami na podstawie
odczytów z czujników, ustawionych progów oraz harmonogramu
oświetlenia.

### Tryb manualny

Użytkownik może ręcznie sterować poszczególnymi urządzeniami
za pomocą telefonu.

## 🛡️ Planowane zabezpieczenia

- Wykrywanie błędów odczytu czujników.
- Powiadomienia o krytycznej temperaturze.
- Wykrywanie nadmiernej wilgotności.
- Histereza zapobiegająca częstemu przełączaniu urządzeń.
- Automatyczne ponowne łączenie z siecią Wi-Fi.
- Kontynuowanie pracy automatycznej po utracie połączenia
  z internetem.
- Zapisywanie konfiguracji w pamięci nieulotnej ESP32.

## 🛠️ Technologie

- **ESP32** – mikrokontroler
- **C/C++** – planowany język programowania
- **Arduino Framework** – planowane środowisko programistyczne
- **Wi-Fi** – komunikacja bezprzewodowa
- **PWM** – planowana regulacja prędkości kompatybilnych wentylatorów
- **IoT** – zdalne monitorowanie i zarządzanie systemem

## 📋 Roadmapa

- [x] Opracowanie koncepcji projektu
- [x] Wstępny dobór komponentów
- [ ] Zaprojektowanie schematu elektronicznego
- [ ] Budowa układu elektronicznego
- [ ] Implementacja obsługi czujników
- [ ] Implementacja sterowania wentylatorami
- [ ] Implementacja sterowania nawilżaczem
- [ ] Implementacja harmonogramu oświetlenia
- [ ] Implementacja algorytmów automatyzacji
- [ ] Konfiguracja komunikacji Wi-Fi
- [ ] Integracja z aplikacją mobilną
- [ ] Implementacja systemu powiadomień
- [ ] Implementacja zapisu historii pomiarów
- [ ] Testy i kalibracja czujników
- [ ] Montaż końcowy growboxa
- [ ] Optymalizacja działania systemu

## 🚀 Możliwości rozbudowy

W przyszłości projekt może zostać rozszerzony o:

- Automatyczny system podlewania.
- Czujniki wilgotności gleby.
- Czujnik poziomu wody w zbiorniku.
- Czujnik stężenia CO₂.
- Czujnik natężenia światła.
- Kamerę do zdalnego podglądu roślin.
- Wyświetlacz OLED.
- Integrację z Home Assistant.
- Aktualizacje oprogramowania OTA.
- Monitorowanie zużycia energii elektrycznej.
- Automatyczne profile środowiskowe dla różnych gatunków roślin.

## 📷 Galeria

Zdjęcia konstrukcji, schematy elektroniczne oraz zrzuty
ekranu aplikacji zostaną dodane w kolejnych etapach projektu.

## 🚧 Status projektu

**W trakcie realizacji**

Projekt znajduje się obecnie na etapie projektowania
i doboru komponentów elektronicznych.

---

<p align="center">
  🌱 Smart GrowBox | ESP32 | IoT | Automation
</p>
