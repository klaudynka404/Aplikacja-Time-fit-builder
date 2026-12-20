# Time-Fit Builder — idealny odbiorca i persona

## Status profilu

Poniższy ICP łączy informacje podane przez autorkę projektu z hipotezami, które trzeba sprawdzić. Nie przedstawiono wyników rozmów ani testów z użytkownikami.

## Główny odbiorca (ICP)

**Odbiorca szeroki:** samodzielnie ćwicząca osoba dorosła (18+), która chce dbać o aktywność pomimo nieregularnego dnia, ograniczonego czasu, zmęczenia albo zmiany dostępnego sprzętu. Produkt ma uwzględniać poziom początkujący, średnio zaawansowany i zaawansowany.

**Węższy segment do pierwszej walidacji — hipoteza:** osoba mniej więcej w wieku 18–40 lat, łącząca naukę lub pracę siedzącą z napiętym grafikiem. Sama wybiera swoje nawyki treningowe i może decydować o subskrypcjach. Wiek i zawód są propozycją zawężenia na potrzeby pierwszych rozmów, nie potwierdzonym profilem rynku.

W aplikacji użytkownik może chcieć:

- treningu siłowego, mobilności lub stretchingu;
- skupić się na górnej lub dolnej części ciała albo treningu całego ciała (FBW);
- wskazać przez czat konkretny priorytet, np. pośladki albo plecy;
- ćwiczyć w domu bez sprzętu, w domu z kilkoma akcesoriami lub na siłowni;
- wielokrotnie poprawić plan, np. gdy maszyna jest zepsuta, sprzęt jest zajęty albo ćwiczenie mu nie odpowiada.

Cardio nie jest pierwszym głównym generatorem planów MVP. Jeżeli użytkownik pyta o cardio, aplikacja może podsunąć proste aktywności, np. spacer, rolki, rower, bieżnię, łyżwy lub Zumbę, zamiast budować rozbudowany program cardio.

## Persona robocza: „osoba, której zmienił się dzień”

| Cecha | Opis |
|---|---|
| Sytuacja | Dorosła osoba pracująca lub studiująca; ma nieregularny dzień i czasem mniej czasu, niż zakładał plan |
| Poziom | Może być początkująca, średnio zaawansowana lub zaawansowana; aplikacja ma uwzględniać poziom w doborze ćwiczeń i wysiłku |
| Cel | Zrobić trening dopasowany do aktualnego czasu, energii, celu i dostępnego sprzętu |
| Sprzęt | Tego dnia może ćwiczyć bez sprzętu, korzystać z własnych akcesoriów albo mieć dostęp do siłowni |
| Zachowanie | Ustawia parametry, przegląda wygenerowany plan i opisuje w czacie preferencje lub ograniczenia |
| Decyzja o zakupie | Samodzielnie decyduje, czy chce płatnej subskrypcji; freemium jest planowanym modelem, lecz podział bezpłatnych i płatnych funkcji nie jest ustalony |

## Konkretna sytuacja użycia

Osoba kończy naukę lub pracę i ma mniej czasu niż planowała. Wybiera czas i poziom energii. W domu może zaznaczyć posiadane hantle, sztangę, talerze, ławkę, piłkę gimnastyczną lub kettlebell, a także dodać inny sprzęt. Jeżeli wybiera tryb siłowni, system zakłada dostęp do obsługiwanych urządzeń; gdy wyciąg jest zepsuty lub sprzęt zajęty, użytkownik informuje o tym w czacie. Aplikacja aktualizuje plan bez przeładowania strony.

Jeśli podczas ćwiczeń użytkownik napisze, że boli go kolano, aplikacja nie powinna automatycznie kończyć całej sesji. Safety Guard ma zablokować ćwiczenia oznaczone jako obciążające ten obszar i dopuścić zamianę tylko z kontrolowanego katalogu. Gdy nie ma odpowiedniego zamiennika albo zgłoszenie wskazuje na poważny uraz lub silny, nagły ból, aplikacja ma przerwać dobór dla tej sytuacji i skierować użytkownika do specjalisty. Aplikacja nie diagnozuje.

## Problem, zadanie i oczekiwany wynik

- **Problem:** sztywny plan nie uwzględnia tego, ile czasu, energii i sprzętu osoba rzeczywiście ma w danym momencie.
- **Zadanie (JTBD):** „Gdy mój dzień lub dostępny sprzęt się zmienia, pomóż mi ułożyć i poprawić trening bez samodzielnego szukania każdego zamiennika”.
- **Oczekiwany wynik:** plan odpowiada zaznaczonym warunkom, jest czytelny i można go modyfikować w czacie wielokrotnie.
- **Granica produktu:** system wspiera dobór ćwiczeń; nie diagnozuje kontuzji, nie prowadzi rehabilitacji i nie zastępuje konsultacji medycznej.

## Dane wejściowe i forma rozmowy

**Kontrolki interfejsu:** czas, poziom energii/zmęczenia, cel lub rodzaj sesji oraz główna partia ciała (np. góra, dół, FBW). Wybór sprzętu realizuje osobna lista trybu i checkboxów, nie suwak.

**Czat:** użytkownik może doprecyzować poziom zaawansowania, priorytet partii (np. pośladki lub plecy), preferencje, ograniczenia i zmianę bieżących warunków. Przykłady: „maszyna jest zepsuta”, „nie lubię tego ćwiczenia”, „boli mnie kolano”.

Cele rozważane w szerszej wizji to siła, kondycja, mobilność, redukcja i budowanie masy. W MVP priorytetem są trening siłowy oraz stretching/mobilność. Sposób uwzględnienia pozostałych celów należy opisać jako zakres dalszego rozwoju albo propozycje aktywności, nie jako pełną, już potwierdzoną funkcję.

## Co warto zbadać

| Pytanie badawcze | Jak je sprawdzić |
|---|---|
| Czy zmiana dostępnego czasu lub sprzętu rzeczywiście prowadzi do odwołania treningu? | Rozmowa o ostatnim konkretnym przypadku i obserwacja obecnego rozwiązania |
| Czy użytkownik woli suwak, checkbox czy opis przez czat? | Test krótkiego prototypu i obserwacja, gdzie pojawia się niepewność |
| Czy siłownia jako tryb „mam dostęp do wszystkiego” wystarczy? | Test z zepsutą maszyną, zajętym stanowiskiem i potrzebą zamiany |
| Czy początkujący, średnio zaawansowani i zaawansowani oczekują różnych planów? | Testuj poziomy oddzielnie; nie zakładaj jednakowej wartości dla wszystkich |
| Czy użytkownik zaufa planowi i Safety Guard? | Sprawdź, czy rozumie uzasadnienie wyboru i ograniczenia systemu |
| Czy użytkownik zapłaci po wersji darmowej? | Pokaż konkretny, jeszcze nieustalony podział freemium i zbierz reakcje; nie traktuj deklaracji jako sprzedaży |

Nie ma jeszcze danych z wywiadów, użycia, retencji ani płatności. Liczebność testu i kryteria sukcesu powinny zostać zaproponowane jako plan badań, nie opisane jako osiągnięte wyniki.

## [RISKS]

- **Zbyt szeroki segment:** „dorośli, którzy chcą ćwiczyć” obejmuje różne cele, poziomy i zachowania. W pierwszych testach warto sprawdzić wybrany fragment ICP.
- **Nadmierna personalizacja:** suwaki, sprzęt, partia ciała, poziom, preferencje i czat mogą przeciążyć pierwsze użycie.
- **Niepełna lista sprzętu:** dodanie własnej pozycji nie gwarantuje, że katalog zawiera ćwiczenia z tym urządzeniem; aplikacja musi to jasno komunikować.
- **Bezpieczeństwo:** rozpoznanie bólu przez AI nie jest diagnozą. Wstępny Safety Guard nie będzie sprawdzony przez fizjoterapeutę ani trenera.
- **Trening do upadku:** dotyczy planów siłowych dla osób średnio zaawansowanych i zaawansowanych; początkujący są wyłączeni. Definicję upadku technicznego trzeba wyjaśniać i przetestować.
- **Niepotwierdzona gotowość do zapłaty:** planowany model freemium/subskrypcji nie potwierdza jeszcze ani zainteresowania, ani ceny.

**Kluczowe pytanie:** z którą grupą najłatwiej będzie przeprowadzić pierwsze testy — osobami początkującymi, średnio zaawansowanymi czy zaawansowanymi?
