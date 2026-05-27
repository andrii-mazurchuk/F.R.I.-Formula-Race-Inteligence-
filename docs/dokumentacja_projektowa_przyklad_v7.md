# DOKUMENTACJA PROJEKTOWA MAS

**Nazwa Projektu:**
**Wersja:** 1.0 | **Data:** ________________ | **Autor:** ________________ | **Numer indeksu:** ________________

PJATK // MAS

---

## Spis treści

1. [Wymagania użytkownika (historyjka)](#1-wymagania-użytkownika-historyjka)
   - 1.1. [Kontekst i tło](#11-kontekst-i-tło)
   - 1.2. [Historyjka użytkownika](#12-historyjka-użytkownika)
2. [Diagramy przypadków użycia (wymagania funkcjonalne)](#2-diagramy-przypadków-użycia-wymagania-funkcjonalne)
   - 2.1. [Aktorzy systemu](#21-aktorzy-systemu)
   - 2.2. [Diagram przypadków użycia – widok ogólny](#22-diagram-przypadków-użycia--widok-ogólny)
3. [Wymagania niefunkcjonalne](#3-wymagania-niefunkcjonalne)
   - 3.1. [Wydajność](#31-wydajność)
   - 3.2. [Bezpieczeństwo](#32-bezpieczeństwo)
   - 3.3. [Niezawodność i dostępność](#33-niezawodność-i-dostępność)
   - 3.4. [Skalowalność](#34-skalowalność)
   - 3.5. [Użyteczność](#35-użyteczność)
   - 3.6. [Przenośność i kompatybilność](#36-przenośność-i-kompatybilność)
4. [Diagram klas – analityczny](#4-diagram-klas--analityczny)
   - 4.1. [Diagram](#41-diagram)
5. [Diagram klas – projektowy](#5-diagram-klas--projektowy)
   - 5.1. [Diagram](#51-diagram)
6. [Scenariusz przypadku użycia](#6-scenariusz-przypadku-użycia)
   - 6.1. [Identyfikacja przypadku użycia](#61-identyfikacja-przypadku-użycia)
   - 6.2. [Scenariusz główny](#62-scenariusz-główny)
   - 6.3. [Scenariusze alternatywne](#63-scenariusze-alternatywne)
   - 6.4. [Scenariusze wyjątkowe](#64-scenariusze-wyjątkowe)
7. [Diagram aktywności dla przypadku użycia](#7-diagram-aktywności-dla-przypadku-użycia)
   - 7.1. [Diagram](#71-diagram)
8. [Diagram stanu dla klasy](#8-diagram-stanu-dla-klasy)
   - 8.1. [Wybrana klasa](#81-wybrana-klasa)
   - 8.2. [Diagram](#82-diagram)
9. [Projekt GUI](#9-projekt-gui)
   - 9.1. [Mapa nawigacji](#91-mapa-nawigacji)
   - 9.2. [Makiety ekranów (wireframes / mockupy)](#92-makiety-ekranów-wireframes--mockupy)
10. [Omówienie decyzji projektowych i skutków analizy dynamicznej](#10-omówienie-decyzji-projektowych-i-skutków-analizy-dynamicznej)
    - 10.1. [Kluczowe decyzje architektoniczne](#101-kluczowe-decyzje-architektoniczne)
    - 10.2. [Decyzje dotyczące modelu danych](#102-decyzje-dotyczące-modelu-danych)
    - 10.3. [Analiza dynamiczna – wnioski](#103-analiza-dynamiczna--wnioski)
    - 10.4. [Kompromisy i alternatywy](#104-kompromisy-i-alternatywy)
    - 10.5. [Wnioski końcowe](#105-wnioski-końcowe)

---

## 1. Wymagania użytkownika (historyjka)

Niniejszy rozdział zawiera opis systemu z perspektywy użytkownika końcowego, sformułowany w formie historyjki (ang. *user story*). Historyjka opisuje, kto jest użytkownikiem systemu, czego potrzebuje oraz dlaczego — bez zagłębiania się w szczegóły techniczne implementacji.

### 1.1. Kontekst i tło

> [Opisz krótko kontekst, w którym system będzie używany. Jaki problem rozwiązuje system?]

### 1.2. Historyjka użytkownika

> [Dodaj historyjkę użytkownika według powyższego opisu. Jak na PRI.]

---

## 2. Diagramy przypadków użycia (wymagania funkcjonalne)

W tym rozdziale przedstawiono wymagania funkcjonalne systemu w postaci diagramów przypadków użycia (ang. *Use Case Diagrams*) zgodnych z notacją UML. Każdy diagram ilustruje interakcje między aktorami a systemem.

### 2.1. Aktorzy systemu

> [Wymień wszystkich aktorów (użytkowników i systemy zewnętrzne) biorących udział w interakcji z systemem.]

- **Aktor 1:** [nazwa i opis roli]
- **Aktor 2:** [nazwa i opis roli]

### 2.2. Diagram przypadków użycia – widok ogólny

> [Wstaw tutaj diagram UML (Use Case Diagram) — obraz, najlepiej wektorowy. Opisz go poniżej.]

Powyższy diagram przedstawia główne przypadki użycia systemu. Aktorzy po lewej stronie reprezentują zewnętrznych użytkowników, natomiast owale wewnątrz prostokąta systemu oznaczają poszczególne funkcje.

---

## 3. Wymagania niefunkcjonalne

Wymagania niefunkcjonalne określają jakościowe cechy systemu, takie jak wydajność, bezpieczeństwo, niezawodność, skalowalność czy użyteczność. Nie opisują konkretnych funkcji, lecz ograniczenia i standardy, jakim system musi odpowiadać.

> Są to przykładowe podpunkty — dokumentacja nie musi zawierać ich wszystkich i/lub w takiej kolejności i/lub w takiej ilości.

### 3.1. Wydajność

- **WN-P-01:** System powinien obsługiwać co najmniej [X] jednoczesnych użytkowników.
- **WN-P-02:** Czas odpowiedzi dla typowej operacji nie powinien przekraczać [X] sekund.

> [Uzupełnij wartości liczbowe odpowiednie dla projektu.]

### 3.2. Bezpieczeństwo

- **WN-B-01:** Wszystkie dane użytkowników muszą być przechowywane w formie zaszyfrowanej.
- **WN-B-02:** System musi obsługiwać uwierzytelnianie dwuskładnikowe (2FA).
- **WN-B-03:** [Dodaj kolejne wymagania bezpieczeństwa]

### 3.3. Niezawodność i dostępność

- **WN-N-01:** System powinien być dostępny przez [X]% czasu (np. 99,9%).
- **WN-N-02:** W przypadku awarii czas przywrócenia systemu (RTO) nie powinien przekraczać [X] minut.

### 3.4. Skalowalność

- **WN-S-01:** Architektura systemu powinna umożliwiać skalowanie horyzontalne.

> [Opisz mechanizmy skalowania przewidziane w projekcie.]

### 3.5. Użyteczność

- **WN-U-01:** Interfejs użytkownika powinien być zgodny z wytycznymi WCAG 2.1 na poziomie AA.
- **WN-U-02:** System powinien być obsługiwany intuicyjnie bez uprzedniego szkolenia.

### 3.6. Przenośność i kompatybilność

- **WN-K-01:** System powinien działać poprawnie w przeglądarkach: Chrome, Firefox, Edge (wersje aktualne).
- **WN-K-02:** [Inne wymagania kompatybilności]

---

## 4. Diagram klas – analityczny

Analityczny diagram klas przedstawia pojęcia dziedziny problemowej (domeny) bez uwzględniania szczegółów implementacyjnych. Klasy na tym etapie odpowiadają encjom ze świata rzeczywistego, a relacje między nimi odzwierciedlają logikę biznesową.

### 4.1. Diagram

> [Wstaw tutaj analityczny diagram klas UML (Class Diagram). Pamiętaj o zaznaczeniu atrybutów, operacji i relacji (asocjacja, agregacja, kompozycja, dziedziczenie).]

---

## 5. Diagram klas – projektowy

Projektowy diagram klas rozszerza diagram analityczny o szczegóły implementacyjne: typy danych atrybutów, widoczność składowych (`public` / `private` / `protected`), interfejsy, klasy abstrakcyjne oraz wzorce projektowe zastosowane w architekturze.

### 5.1. Diagram

> [Wstaw tutaj projektowy diagram klas UML z pełnymi detalami implementacyjnymi.]

---

## 6. Scenariusz przypadku użycia

Scenariusz przypadku użycia opisuje krok po kroku interakcję między aktorem a systemem dla wybranego przypadku użycia. Zawiera scenariusz główny (ścieżkę pomyślną) oraz scenariusze alternatywne i wyjątkowe.

### 6.1. Identyfikacja przypadku użycia

| Pole | Wartość |
|------|---------|
| **Nazwa** | [Pełna nazwa przypadku użycia] |
| **Aktor inicjujący** | [nazwa aktora] |
| **Warunek wstępny** | [co musi być spełnione przed rozpoczęciem] |
| **Warunek końcowy (sukces)** | [stan systemu po pomyślnym wykonaniu] |
| **Warunek końcowy (porażka)** | [stan systemu po niepomyślnym wykonaniu] |

### 6.2. Scenariusz główny

> [Opisz krok po kroku przebieg przypadku użycia w ścieżce pomyślnej.]

1. Aktor [akcja].
2. System [reakcja].
3. Aktor [akcja].
4. System [reakcja / wynik końcowy].

### 6.3. Scenariusze alternatywne

> [Opisz warianty alternatywne (np. użytkownik wybrał inną opcję).]

- **Alt. 3a:** Jeżeli [warunek], system [zachowanie alternatywne].

### 6.4. Scenariusze wyjątkowe

> [Opisz sytuacje wyjątkowe (błędy, brak danych, timeout itp.).]

- **Wyjątek 2a:** Jeżeli [błąd], system wyświetla komunikat [treść] i [akcja naprawcza].

---

## 7. Diagram aktywności dla przypadku użycia

Diagram aktywności (ang. *Activity Diagram*) przedstawia przepływ sterowania lub danych podczas realizacji przypadku użycia. Ilustruje kolejność wykonywanych czynności, rozgałęzienia warunkowe, zrównoleglenie procesów oraz węzły decyzji.

### 7.1. Diagram

> [Wstaw tutaj diagram aktywności UML dla przypadku użycia UC-[XX]. Zaznacz węzły inicjujący i końcowy, decyzje, rozwidlenia i złączenia.]

---

## 8. Diagram stanu dla klasy

Diagram stanu (ang. *State Machine Diagram*) opisuje cykl życia obiektu wybranej klasy — stany, w których obiekt może się znajdować, oraz przejścia między nimi wywołane zdarzeniami lub warunkami.

### 8.1. Wybrana klasa

> [Podaj nazwę klasy, dla której opracowano diagram stanu, oraz uzasadnij ten wybór.]

### 8.2. Diagram

> [Wstaw tutaj diagram stanu UML (State Machine Diagram) dla wybranej klasy. Zaznacz stan inicjalny, stany pośrednie, stan końcowy, zdarzenia i akcje.]

---

## 9. Projekt GUI

Projekt interfejsu graficznego użytkownika (GUI) przedstawia układy ekranów, nawigację między widokami oraz zasady wizualne stosowane w systemie. Celem jest zapewnienie spójnego, intuicyjnego i dostępnego interfejsu.

### 9.1. Mapa nawigacji

> [Wstaw schemat nawigacji (sitemap) lub opisz słownie strukturę ekranów i przejść między nimi.]

### 9.2. Makiety ekranów (wireframes / mockupy)

> [Wstaw makiety lub zrzuty ekranu dla każdego głównego widoku. Dla każdego widoku podaj krótki opis.]

- **Ekran 1 – [nazwa]:** [opis i cel ekranu]
- **Ekran 2 – [nazwa]:** [opis i cel ekranu]
- **Ekran 3 – [nazwa]:** [opis i cel ekranu]

---

## 10. Omówienie decyzji projektowych i skutków analizy dynamicznej

Niniejszy rozdział podsumowuje kluczowe decyzje podjęte na etapie projektowania oraz omawia wnioski wynikające z przeprowadzonej analizy dynamicznej systemu. Uzasadnienia decyzji uwzględniają kontekst techniczny, ograniczenia projektowe oraz potrzeby użytkowników.

### 10.1. Kluczowe decyzje architektoniczne

> [Opisz najważniejsze decyzje dotyczące architektury systemu: wybór wzorca (np. MVC, mikroserwisy, monolith), technologii, bazy danych, sposobu implementacji itp.]

- **Decyzja 1: [Tytuł]** — [Opis decyzji i uzasadnienie]
- **Decyzja 2: [Tytuł]** — [Opis decyzji i uzasadnienie]
- **Decyzja 3: [Tytuł]** — [Opis decyzji i uzasadnienie]

### 10.2. Decyzje dotyczące modelu danych

> [Omów decyzje dotyczące struktury danych, normalizacji, relacji i sposobu persystencji danych.]

### 10.3. Analiza dynamiczna – wnioski

> [Opisz wyniki analizy dynamicznej: diagramy sekwencji, komunikacji lub inne artefakty dynamiczne. Jakie wzorce interakcji zidentyfikowano?]

- **Interakcja 1:** [opis przepływu komunikatów i wnioski]

### 10.4. Kompromisy i alternatywy

> [Opisz odrzucone alternatywy i uzasadnij, dlaczego wybrano preferowane rozwiązanie. Jakie kompromisy zostały zaakceptowane?]

- **Alternatywa A vs. wybrane rozwiązanie:** [uzasadnienie]
- **Kompromis:** [opis wpływu na inne atrybuty jakości]

### 10.5. Wnioski końcowe

> [Podsumuj całokształt dokumentacji: co zostało osiągnięte na etapie analizy i projektowania, jakie są dalsze kroki (implementacja, testy).]
