# Time-Fit Builder — architektura techniczna

## Status i zakres

To **wysokopoziomowa propozycja architektury C4, poziom 2 (Container)** dla koncepcyjnego MVP. Repozytorium zawiera obecnie dokumentację produktową, a nie działający kod aplikacji. Diagram opisuje zatem rekomendowane granice systemu, a nie istniejące wdrożenie.

Kierunek modularnego backendu został uzgodniony jako podstawa dokumentu. Framework, dostawca AI, fizyczne przechowywanie katalogu i transport aktualizacji pozostają **do ustalenia**.

## Ustalone założenia produktu

- Aplikacja webowa, początkowo po polsku.
- Użytkownik podaje czas, energię/zmęczenie, cel lub rodzaj sesji, obszar ciała oraz tryb i dostępny sprzęt.
- MVP tworzy trening siłowy albo plan mobilności/stretchingu; rozbudowany generator cardio jest poza zakresem.
- Użytkownik może wielokrotnie poprawiać plan w czacie, także po zmianie dostępności sprzętu.
- Wymagane są role AI: User Proxy/UI, Trener oraz Safety Guard. Safety Guard może odrzucić propozycję Trenera.
- Ćwiczenia muszą pochodzić z kontrolowanego katalogu; agent nie może wymyślać rekordów ani wymagać niezaznaczonego sprzętu.
- Zgłoszenie bólu nie służy do diagnozy. Przy poważnym urazie, ostrym/silnym bólu lub braku odpowiedniej zamiany system wstrzymuje dobór dla tej sytuacji i kieruje użytkownika do specjalisty.
- Konto, historia, zapisywanie planów i płatności nie są wymagane w pierwszym MVP.
- Źródło ćwiczeń nie jest jeszcze wybrane. Licencje danych i mediów oraz dozwolone użycie tekstu przez agentów trzeba sprawdzić przed implementacją.

Szczegóły wymagań znajdują się w [zakresie MVP](../Dokumentacja%20-%20analiza%20biznesowa/mvp-scoping.md).

## C4 poziom 2 — kontenery

```mermaid
C4Container
    title Time-Fit Builder — C4 Level 2: Container diagram

    Person(user, "Użytkownik", "Osoba układająca lub modyfikująca bieżący trening")

    System_Boundary(timefit, "Time-Fit Builder") {
        Container(web, "Aplikacja webowa", "Frontend w przeglądarce — technologia do ustalenia", "Zbiera parametry i wyposażenie, pokazuje plan oraz umożliwia rozmowę i kolejne zmiany bez przeładowania widoku.")
        Container(backend, "API i koordynator agentów", "Modularny backend — technologia do ustalenia", "Waliduje żądania, odczytuje kontrolowany katalog ćwiczeń, koordynuje role User Proxy, Trenera i Safety Guard oraz zwraca zaakceptowany wynik.")
    }

    System_Ext(llm, "Zewnętrzny dostawca LLM", "API modelu — dostawca i model do ustalenia")

    Rel(user, web, "Ustawia parametry, przegląda plan i wysyła prośby o zmianę", "Przeglądarka")
    Rel(web, backend, "Przesyła parametry sesji i wiadomości; odbiera wynik", "HTTPS / format i transport do ustalenia")
    Rel(backend, llm, "Wysyła ograniczony kontekst potrzebny agentom; odbiera odpowiedzi", "API dostawcy — do ustalenia")
    Rel(backend, web, "Zwraca plan, status walidacji lub komunikat o braku bezpiecznego dopasowania", "Odpowiedź API")
```

### Kontenery

| Kontener | Odpowiedzialność | Granice i decyzje |
|---|---|---|
| **Aplikacja webowa** | Formularz parametrów, wybór trybu i sprzętu, widok planu, czat, stany ładowania i błędów. Aktualizuje widok bez pełnego przeładowania strony. | Framework, routing i stan klienta do ustalenia. Nie przechowuje kluczy do dostawcy AI. |
| **API i koordynator agentów** | Walidacja danych wejściowych i wyniku, koordynacja przepływu agentów, dostęp do katalogu, kontrola schematu odpowiedzi oraz obsługa błędów dostawcy. | Propozycja: jeden wdrażany backend typu modularny monolit. Szczegółowa technologia, hosting i kontrakt API do ustalenia. |

### Granica katalogu ćwiczeń

Kontrolowany katalog jest **modułem/danymi należącymi do backendu**, a nie osobnym wdrażanym kontenerem w tym diagramie. To świadome uproszczenie C4 poziomu 2; format i fizyczne przechowywanie (np. plik albo baza) pozostają do ustalenia po wyborze źródła i sprawdzeniu licencji. Backend powinien udostępniać agentom wyłącznie rekordy dopuszczone do użycia, znormalizowane co najmniej o identyfikator, wymagany sprzęt, grupy mięśni, poziom i instrukcję.

Nie wolno traktować kandydata z Kaggle jako zatwierdzonego katalogu ani przekazywać agentowi danych lub mediów, zanim nie zostaną sprawdzone jakość, pochodzenie i warunki licencji.

### Role agentów wewnątrz backendu

Role są na diagramie **modułami logicznymi**, nie oddzielnymi kontenerami ani niezależnymi usługami:

1. **Agent UI / User Proxy:** zbieranie kontrolek, prezentowanie statusu i aktualizacja widoku należą do aplikacji webowej; rola User Proxy po stronie backendu normalizuje intencję i przekazuje agentom ustrukturyzowany kontekst.
2. **Trener** proponuje lub modyfikuje plan, odwołując się do identyfikatorów ćwiczeń z katalogu.
3. **Safety Guard** sprawdza ograniczenia i może zaakceptować, odrzucić albo wstrzymać wynik zgodnie z regułami MVP. Plan trafia do interfejsu dopiero po przejściu wymaganej walidacji.

Dokładna liczba wywołań modelu i kolejność wewnętrznych kroków mogą się zmienić; obowiązkowe pozostaje to, że Safety Guard może zablokować wynik, a odpowiedź nie omija katalogu i walidacji.

## Główne przepływy

### Utworzenie planu

1. Przeglądarka zbiera czas, energię, cel/rodzaj sesji, obszar ciała, poziom podany przez użytkownika oraz tryb i sprzęt.
2. Frontend wysyła żądanie do backendu; backend waliduje zakresy i spójność wejścia.
3. Koordynator udostępnia Trenerowi tylko potrzebny kontekst i dozwolone rekordy katalogu.
4. Trener układa plan jako dane strukturalne odnoszące się do rekordów katalogu.
5. Backend sprawdza schemat i ograniczenia, a Safety Guard ocenia wynik.
6. Backend zwraca zaakceptowany plan albo czytelny komunikat, że nie ma dopasowania lub należy wstrzymać dobór.

### Modyfikacja przez czat

1. Frontend wysyła nową wiadomość oraz kontekst bieżącej sesji potrzebny do modyfikacji.
2. Koordynator rozpoznaje zmianę (np. brak sprzętu lub preferencję) i ponownie uruchamia ograniczony przepływ Trener → Safety Guard.
3. Backend zwraca zaktualizowany plan lub wyjaśnienie, dlaczego zmiana nie może zostać bezpiecznie zastosowana.
4. Frontend aktualizuje bieżący widok bez pełnego przeładowania.

Sposób utrzymania kontekstu pomiędzy kolejnymi wiadomościami (stan w przeglądarce, krótka sesja backendowa lub inny wariant) **nie jest ustalony**. Niezależnie od wariantu MVP nie zakłada trwałej historii użytkownika.

## Kontrakty i walidacja

Szczegóły API są do ustalenia, ale niezależnie od technologii warto utrzymać następujące granice:

- Wejście ma jawny schemat dla czasu, energii, celu, trybu, sprzętu, poziomu oraz wiadomości i bieżącego planu.
- Wynik planu składa się z identyfikatorów ćwiczeń z katalogu oraz wymaganych parametrów sesji; tekst modelu nie może sam tworzyć nowego ćwiczenia.
- Backend ponownie sprawdza, czy każdy identyfikator istnieje, wymagany sprzęt jest dostępny, a ćwiczenie nie narusza reguł bezpieczeństwa.
- Wynik odrzucony przez walidator nie może być zwrócony jako poprawny plan. Błąd dostawcy, brak pasującego ćwiczenia i blokada bezpieczeństwa powinny mieć rozróżnialne, bezpieczne komunikaty.
- Frontend obsługuje stan ładowania, brak dopasowania, odmowę/ostrzeżenie Safety Guard i błąd usługi; nie pokazuje surowych sekretów ani szczegółów wewnętrznych dostawcy.

## Przekrojowe wymagania techniczne

- **Sekrety:** klucz dostawcy LLM pozostaje po stronie backendu i jest dostarczany przez konfigurację środowiska/sekretów wdrożeniowych.
- **Minimalizacja danych:** wysyłać do modelu tylko kontekst konieczny do utworzenia lub aktualizacji planu. Nie wysyłać danych osobowych, jeśli nie są potrzebne.
- **Dostępność dostawcy:** jawnie obsłużyć timeout, limit dostawcy, niepoprawne wyjście i brak połączenia; nie udawać, że plan został wygenerowany.
- **Bezpieczeństwo ruchu:** komunikacja przeglądarka–backend oraz backend–dostawca powinna używać HTTPS.
- **Logowanie:** nie zapisywać bez potrzeby pełnych wiadomości ani treści potencjalnie wrażliwych. Zakres, retencja i anonimizacja logów wymagają decyzji przed wdrożeniem.
- **AI i bezpieczeństwo ćwiczeń:** Safety Guard nie jest zweryfikowany klinicznie i nie diagnozuje. Nie przedstawiać go jako gwarancji bezpieczeństwa ani zamiennika specjalisty.
- **Brak kont w MVP:** uwierzytelnianie, trwała baza profili, historia, billing i subskrypcje są poza zakresem pierwszej wersji.
- **Aktualizacja UI:** wymaganie „bez przeładowania” nie przesądza o WebSocket/SSE; zwykłe żądanie API może spełnić wymaganie. Transport należy wybrać na podstawie prototypu.

## Decyzje do potwierdzenia przed implementacją

1. Wybór frameworka i środowiska uruchomieniowego frontendu oraz backendu.
2. Dostawca LLM, model, obsługa limitów, kosztów i retencji danych przez dostawcę.
3. Format, źródło, licencja i miejsce przechowywania katalogu ćwiczeń.
4. Kontrakt API i sposób przenoszenia bieżącego kontekstu czatu/planu.
5. Hosting, konfiguracja sekretów, monitoring i polityka logów.
6. Reguły Safety Guard oraz ekspercka weryfikacja przed ewentualnym wdrożeniem komercyjnym.
7. Szczegółowy projekt testów, w tym przypadki sprzętu, niepoprawnych odpowiedzi AI i zgłoszeń bólu.

**Rekomendacja na prototyp:** zacząć od jednego backendu z wyraźnie oddzielonymi modułami koordynacji, katalogu, Trenera i Safety Guard. Nie rozdzielać agentów na osobne usługi, dopóki potrzeby wdrożeniowe lub pomiary nie uzasadnią dodatkowej złożoności.
