# Time-Fit Builder — audyt konkurencji i źródła danych

## Podsumowanie

- **Rynek początkowy:** Polska; aplikacja w pierwszej wersji ma być po polsku.
- **Odbiorca:** samodzielnie ćwicząca osoba dorosła z nieregularnym dniem, która może trenować w domu lub na siłowni.
- **Wniosek:** konkurenci oferują personalizację, treningi na różny sprzęt i obszerne biblioteki. Wyróżnikiem do sprawdzenia nie może być samo AI. Potencjalną hipotezą jest szybkie dopasowanie bieżącej sesji do konkretnego wyposażenia, czasu, energii i wielokrotnych zmian przekazywanych czatem.

Porównanie wykorzystuje publiczne opisy producentów, sklepu z aplikacjami i strony datasetów. Opisy produktów są materiałem marketingowym, nie niezależnym testem. Ceny i dostępność mogą zależeć od kraju oraz platformy.

## Konkurenci i alternatywy

| Produkt | Oferta widoczna publicznie | Znaczenie dla Time-Fit Builder |
|---|---|---|
| [Fitbod](https://apps.apple.com/us/app/fitbod-workout-gym-planner/id1041517543) | Opis App Store mówi o personalizowanych treningach siłowych dopasowanych do poziomu i wyposażenia, adaptacji rekomendacji po edycjach oraz modyfikatorach sesji. Wymienia zakupy/subskrypcje w aplikacji. | Bezpośrednio konkuruje w generowaniu treningów siłowych i dopasowaniu do sprzętu. „Plan dopasowany do użytkownika” nie jest samodzielnym wyróżnikiem. |
| [Freeletics](https://www.freeletics.com/en/) | Strona opisuje wiele rodzajów ćwiczeń, cyfrowy coaching, dobór czasu i miejsca oraz dostosowanie treningu do zmiennych potrzeb. | Konkurent bliski obietnicy elastycznego treningu dla zabieganych. Warto sprawdzić, czy polscy użytkownicy chcą dodatkowo swobodnie zmieniać konkretne ćwiczenia w bieżącym planie. |
| [Nike Training Club](https://www.nike.com/ntc-app) | Nike promuje bezpłatne treningi i programy, szeroki wybór rodzajów ruchu, planowanie oraz treningi „na każdą kondycję/samopoczucie”. | Silna darmowa alternatywa dla osoby, która potrzebuje znaleźć trening, ale niekoniecznie oczekuje rozmowy i przeliczania planu po zmianie wyposażenia. To hipoteza do testu, nie potwierdzona słabość NTC. |
| Chatbot ogólny, np. [ChatGPT](https://chatgpt.com/) | Użytkownik może opisać cel lub ograniczenia i poprosić o pomysł na ćwiczenia. Zakres zależy od produktu i sposobu użycia. | Niska bariera, by poprosić o improwizowany plan. Time-Fit Builder musi wygrać uporządkowanym katalogiem, szybkim przepływem i kontrolą tego, jakie ćwiczenia mogą trafić do planu. Nie zakładaj, że chatbot zawsze udziela złych porad. |

## Przewaga do sprawdzenia

To są **hipotezy**, nie potwierdzone luki konkurentów:

1. Użytkownik chce zaznaczyć konkretne akcesoria, a nie tylko wybrać ogólne „trening w domu”.
2. W trybie siłowni przydatne jest założenie, że urządzenia są dostępne, a następnie zgłoszenie w czacie, że wybrana maszyna jest zepsuta lub zajęta.
3. Wielokrotna modyfikacja istniejącego planu może być dla użytkownika prostsza niż rozpoczęcie od nowa.
4. Jasne instrukcje, w tym objaśnienie upadku technicznego, mogą ułatwić korzystanie z planu.
5. Czytelny Safety Guard może zwiększać zaufanie — o ile nie jest przedstawiany jako diagnoza lub gwarancja bezpieczeństwa.

## Kandydaci na źródła ćwiczeń z Kaggle

Sprawdziłem strony i metadane Kaggle. Konkretnego zbioru o dokładnym tytule **„Mega Gym Dataset”** nie udało się potwierdzić w wyszukiwaniu Kaggle po tej nazwie. Poniższe zbiory są podobnymi kandydatami; sama karta Kaggle nie potwierdza jakości, medycznej poprawności ani praw do wszystkich materiałów źródłowych.

| Dataset | Co deklaruje karta Kaggle | Potencjalna przydatność | Licencja i ograniczenia |
|---|---|---|---|
| [Gym Exercise Dataset — Niharika Pandit](https://www.kaggle.com/datasets/niharika41298/gym-exercise-data) | Ponad 2500 ćwiczeń; opis podaje jeden plik, dziewięć kolumn, możliwe braki i dane surowe, zebrane ze stron internetowych. | Główny kandydat do przeglądu, bo może posłużyć jako szeroki punkt startowy dla ćwiczeń domowych i siłownianych. Trzeba sprawdzić dokładny schemat kolumn, mapowanie sprzętu i zawartość każdego rekordu. | Kaggle oznacza zbiór jako **CC0**, ale opis przyznaje, że dane są skrobane z różnych źródeł. Przed produkcyjnym użyciem sprawdź pochodzenie treści, pola zewnętrzne oraz prawa do ilustracji/mediów. |
| [Gym Exercises Dataset — Ambarish Deb](https://www.kaggle.com/datasets/ambarishdeb/gym-exercises-dataset) | 470 ćwiczeń; opis, docelowe mięśnie, wymagany sprzęt oraz linki do dodatkowych opisów. | Dodatkowe źródło do porównania nazw ćwiczeń i sprzętu. Może pomóc uzupełnić rekordy, jeśli struktura i jakość przejdą kontrolę. | Kaggle oznacza jako **CC0**, ale autor pisze, że dane pobrano z bodybuilding.com. To wymaga sprawdzenia praw do treści źródłowych przed użyciem w komercyjnej aplikacji. |
| [Gym Exercises — willianoliveiragibin](https://www.kaggle.com/datasets/willianoliveiragibin/gym-exercises) | Zbiór skupiony na ćwiczeniach maszynowych; opis deklaruje opis ruchu, typ maszyny, wskazówki wykonania i grupy mięśni. | Kandydat uzupełniający dla trybu siłowni, szczególnie wyciągów i maszyn. Należy pobrać i sprawdzić, czy faktyczne pliki zawierają wszystkie deklarowane pola. | Karta Kaggle pokazuje **CC0**. Pochodzenie opisów i ich rzetelność nadal wymagają sprawdzenia. |
| [Free Exercise Database with Images — RepDB](https://www.kaggle.com/datasets/sergeiargutin/exercise-dataset) | 708 ćwiczeń, w tym 581 siłowych, 88 rozciągających, 19 cardio; 217 nie wymaga sprzętu. Karta opisuje 64 typy sprzętu, mięśnie, poziomy trudności, instrukcje krok po kroku oraz statyczne ilustracje. Dane są w CSV i JSON, z tekstem EN/DE/ES. | Najlepszy kandydat do prototypu, bo obejmuje zarówno ćwiczenia siłowe i stretching, jak i brak sprzętu, wiele akcesoriów oraz instrukcje/ilustracje. Polski interfejs wymaga tłumaczenia lub własnych opisów. | Karta podaje licencję **RepDB Free Tier**: użycie wewnątrz aplikacji, także komercyjnej, z widocznym kredytem; zakaz redystrybucji zbioru jako osobnego datasetu/API. Nie wolno używać ilustracji jako wejścia/treningu generatywnego AI. Przed przekazaniem tekstowych rekordów agentowi AI sprawdź dokładny zakres licencji. Animacje premium nie należą do darmowego wariantu. |
| [Free Exercise Animations — RepDB](https://www.kaggle.com/datasets/sergeiargutin/exercise-animations) | 30 animacji ćwiczeń; na karcie widnieje **CC BY-NC 4.0**. | Może służyć wyłącznie do oceny/demo niewykorzystywanego komercyjnie wariantu, jeśli warunki attribution i pozostałe warunki są spełnione. | Licencja zawiera ograniczenie **NC (non-commercial)**; nie zakładaj, że wolno użyć tych animacji w przyszłym freemium/subskrypcji. |
| [Vital Animations — Fitness Exercise Dataset](https://www.kaggle.com/datasets/megprith/exercisedb-pro-fitness-exercise-dataset) | Karta promuje ponad 1500 animacji i metadane ćwiczeń. Pliki na Kaggle są opisane jako próbki do oceny; pełny zbiór dostępny jest osobno. | Możliwy kierunek dla demonstracji animacji i materiałów wizualnych po MVP. | Karta pokazuje MIT dla próbek, ale opis ogranicza je do preview/evaluation i wskazuje osobną licencję komercyjną dla pełnego produktu. Nie traktuj próbki jako prawa do komercyjnego użycia pełnej biblioteki. |
| [600K+ Fitness Exercise & Workout Program Dataset](https://www.kaggle.com/datasets/adnanelouardi/600k-fitness-exercise-and-workout-program-dataset) | Karta deklaruje ponad 605 tys. wpisów ćwiczeń i 2598 podsumowań programów, ze strukturą tygodni, celami, poziomami, sprzętem, seriami i powtórzeniami. Dane opisano jako zebrane ze stron platform treningowych. | Może być przydatny do analizy programów w badaniu szkolnym, ale nie jest automatycznie dobrym katalogiem ćwiczeń do bezpośredniej rekomendacji użytkownikom. | Licencja: **ODbL dla bazy, treści © oryginalnych autorów**. Opis zaleca użycie niekomercyjne i edukacyjne oraz poszanowanie warunków źródła. Nie rekomenduję do komercyjnego MVP bez osobnej analizy prawnej. |

### Wniosek dotyczący danych

Do prototypu porównaj przede wszystkim RepDB, Gym Exercise Dataset Nihariki i zbiór maszynowy Williana. Sprawdź ręcznie przykładowe rekordy, brakujące pola, zdublowane ćwiczenia, nazwy sprzętu i poziom instrukcji. Nie łącz zbiorów w jedną bazę bez normalizacji i kontroli źródeł. Żaden dataset nie jest sam w sobie zatwierdzonym planem treningowym ani źródłem reguł Safety Guard.

Statyczne ilustracje mogą ułatwić zrozumienie ruchu. Gify, filmy i animacje są dodatkiem, którego użycie zależy od odrębnych praw. Nie trenować modelu na materiałach z datasetów bez sprawdzenia, czy licencja na to pozwala.

## Zalecenia

1. Porównaj wykonanie tego samego zadania: krótkie FBW w domu bez sprzętu, z hantlami oraz na siłowni; następnie poproś o zmianę jednego ćwiczenia.
2. Pytaj użytkowników, z jakich obecnych aplikacji korzystają i co robią, gdy sprzęt jest zajęty.
3. Dla źródeł ćwiczeń oddziel licencję samego zbioru, prawa do skopiowanych opisów/mediów i prawa do komercyjnego użycia.
4. Nie traktuj „danych na Kaggle” jako zgody na trenowanie AI ani publikowanie ich treści.
5. Nie przypisuj konkurentom niewidocznych wad i nie porównuj cen bez bieżącego sprawdzenia polskiej oferty.

## Źródła konkurencji

- [Fitbod — Apple App Store](https://apps.apple.com/us/app/fitbod-workout-gym-planner/id1041517543)
- [Freeletics — strona produktu](https://www.freeletics.com/en/)
- [Nike Training Club — strona aplikacji](https://www.nike.com/ntc-app)
- [ChatGPT](https://chatgpt.com/) — alternatywa ogólna; nie przypisano stronie funkcji specjalistycznego coachingu fitness.
- Źródła datasetów są podlinkowane w tabeli powyżej.

## [RISKS]

- **Ryzyko konkurencji:** personalizacja treningu, dobór sprzętu i elastyczny grafik są już elementami istniejących aplikacji.
- **Ryzyko wiarygodności:** źródła produktowe są marketingowe, a datasetowe opisy są deklaracjami ich autorów, nie niezależnymi testami.
- **Ryzyko prawne:** część zbiorów pochodzi ze skrobania serwisów zewnętrznych; deklarowana licencja Kaggle może nie rozstrzygać praw do materiału pierwotnego.
- **Ryzyko komercyjne:** zbiory oznaczone NC, licencje ODbL/„© original authors” oraz płatne animacje nie mogą być użyte jak dane bez ograniczeń w subskrypcyjnej aplikacji.
- **Ryzyko AI:** licencja RepDB ogranicza wykorzystanie ilustracji w generatywnym AI; należy osobno zweryfikować użycie opisów jako kontekstu dla agentów.
- **Ryzyko medyczne:** opisy ćwiczeń i tagi „knee-safe” nie zastępują eksperckiej walidacji ani diagnozy.

**Kluczowe pytanie:** który z kandydatów na katalog ćwiczeń przechodzi przegląd licencji i ręczną kontrolę jakości przed użyciem w prototypie?
