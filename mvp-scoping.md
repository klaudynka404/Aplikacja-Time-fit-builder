# Time-Fit Builder — zakres MVP

## Cel MVP

Sprawdzić, czy dorosły użytkownik z nieregularnym grafikiem potrafi w krótkim czasie otrzymać plan siłowy albo mobilności dopasowany do jego dostępnego sprzętu, czasu i energii, a następnie zmienić go w czacie bez przeładowania strony.

MVP jest internetowym prototypem na zajęcia. Wieloagentowa architektura i działające AI są wymaganiem projektu. Historia, konto i płatności mogą poczekać; model biznesowy docelowo ma łączyć wersję freemium z miesięczną subskrypcją, ale podział funkcji i cena są hipotezami.

## Zakres treningowy

### W MVP

- **Siła:** dla początkujących, średnio zaawansowanych i zaawansowanych; w domu bez sprzętu, w domu z akcesoriami i na siłowni.
- **Stretching/mobilność:** krótkie plany dopasowane do czasu, celu i dostępnych warunków.
- **Cardio:** bez rozbudowanego generatora. Jeśli użytkownik o nie poprosi, aplikacja może zasugerować aktywność taką jak spacer, rolki, rower, bieżnia, łyżwy lub Zumba. Lista aktywności nie jest programem treningowym.

### Cel szerszej wizji

W dalszym rozwoju mogą dojść cele takie jak kondycja, redukcja, budowanie masy i priorytet konkretnych partii ciała. Użytkownik może już w MVP doprecyzować cel lub partię w czacie, ale pełna logika wszystkich celów wymaga osobnego zakresu i walidacji.

## Sprzęt i parametry

### Wybór sprzętu

Użytkownik wybiera jeden z trybów:

1. **Dom bez sprzętu** — generator używa ćwiczeń z masą ciała.
2. **Dom z akcesoriami** — użytkownik może zaznaczyć kilka pozycji, m.in. hantle, sztangę, talerze, ławkę, piłkę gimnastyczną i kettlebell; przez opcję „dodaj inny sprzęt” może opisać dodatkowy przedmiot.
3. **Siłownia** — aplikacja zakłada dostęp do obsługiwanego katalogu urządzeń i akcesoriów, bez osobnej checklisty pełnego wyposażenia. Jeżeli maszyna jest zepsuta, zajęta lub niedostępna, użytkownik zgłasza to w czacie. W pierwszym katalogu mogą być m.in. wyciąg górny, dolny lub oba oraz urządzenia/maszyny oznaczone jako siłowniane.

Przy własnym, nieznanym systemowi sprzęcie agent nie może udawać, że zna jego parametry. Jeśli nie potrafi dopasować go do istniejącego rekordu, ma poprosić o doprecyzowanie lub ułożyć plan bez tego elementu.

### Pozostałe wejścia

- **Suwaki/kontrolki:** dostępny czas, energia/zmęczenie oraz główny cel/rodzaj sesji i obszar ciała (np. góra, dół, FBW).
- **Czat:** poziom zaawansowania, priorytet partii (np. pośladki lub plecy), preferencje, ograniczenia i zmiany warunków.
- Użytkownik może ponawiać prośby o modyfikację. System ma aktualizować istniejący plan i pokazywać zmianę bez przeładowania strony.

## Plan i zasady wysiłku

Plan ma zawierać kolejność ćwiczeń, rozgrzewkę, serie rozgrzewkowe i robocze, przerwy, czas szacunkowy oraz zrozumiałe instrukcje. Trening siłowy dla osób średnio zaawansowanych i zaawansowanych ma uwzględniać **upadek techniczny**: serię kończy się, kiedy nie da się wykonać kolejnego powtórzenia z prawidłową techniką. Instrukcja ma jasno wyjaśniać tę zasadę; liczba wykonanych powtórzeń wynika z serii, a nie z uniwersalnej liczby narzuconej z góry.

Początkujący są wyłączeni z pracy do upadku. Dokładny zakres powtórzeń lub inny sposób określenia wysiłku dla początkujących **nie został jeszcze ustalony** i nie powinien być przedstawiany jako decyzja autorki.

Plan mobilności/stretchingu powinien określać czas lub liczbę powtórzeń oraz wskazówki wykonania. Gify i filmy byłyby przydatne, ale nie są warunkiem działania pierwszego MVP; ich użycie zależy od praw do konkretnego materiału.

## Przebieg użytkownika

1. Otwiera stronę po polsku; konto i historia nie są wymagane w MVP.
2. Ustawia czas, energię/zmęczenie, cel lub partię ciała.
3. Wybiera dom bez sprzętu, dom z akcesoriami albo siłownię.
4. Dostaje jeden czytelny plan siłowy lub mobilności, który mieści się w dostępnym czasie i używa właściwego sprzętu.
5. W czacie zgłasza preferencję, brak sprzętu, zepsutą maszynę albo ograniczenie.
6. Agenci aktualizują plan wielokrotnie, bez przeładowania widoku.
7. Jeśli zgłasza ból, Safety Guard odrzuca ćwiczenia obciążające wskazany obszar i wybiera zamiennik tylko z kontrolowanego katalogu. Aplikacja nie kończy automatycznie całej sesji, jeśli może zaproponować dozwolone ćwiczenia dla innych obszarów. Przy poważnym urazie, ostrym/silnym bólu lub braku możliwej zamiany odsyła do specjalisty i wstrzymuje dobór w danej sytuacji.

## Wymagane agenty AI

### Agent UI / User Proxy

- Zbiera stan suwaków, wybór trybu i akcesoria.
- Przekazuje czat i kontekst bieżącego planu do pozostałych agentów.
- Pokazuje status pracy i aktualizuje widok bez przeładowania.

### Agent Trener / logika treningowa

- Interpretuje cel, czas, energię, poziom, preferencje i dostępny sprzęt.
- Wybiera ćwiczenia z zatwierdzonego katalogu i układa sesję.
- Po każdej prośbie może modyfikować tylko pozostałą część lub wskazane ćwiczenie; dokładny UX należy ustalić w prototypie.
- Nie może dopisywać ćwiczeń spoza bazy ani wymagać niezaznaczonego sprzętu.

### Agent Walidacji i Bezpieczeństwa / Safety Guard

- Analizuje wiadomości o bólu, urazie, zmęczeniu i przeciwwskazaniach.
- Blokuje ćwiczenia oznaczone jako obciążające zgłoszony obszar.
- Dopuszcza zamiennik wyłącznie z kontrolowanego zbioru zgodnych opcji; przy silnym lub niejasnym zagrożeniu wstrzymuje dobór i zaleca konsultację ze specjalistą.
- Ma uprawnienie do odrzucenia planu lub propozycji Trenera; nie może być jedynie warstwą potwierdzającą wygenerowaną odpowiedź.

Agent Safety Guard jest częścią wymaganego prototypu AI, ale na początku nie będzie konsultowany ani zweryfikowany przez trenera/fizjoterapeutę. Dlatego nie wolno obiecywać, że gwarantuje bezpieczeństwo, diagnozuje ani zastępuje specjalistę. Przed rzeczywistym komercyjnym wdrożeniem reguły i zamienniki powinny przejść ekspercką weryfikację.

## Wymagane w MVP

| Funkcja | Minimalny rezultat |
|---|---|
| Kontrolki sesji | Czas, energia/zmęczenie, cel/rodzaj sesji i partia ciała |
| Wybór miejsca i sprzętu | Dom bez sprzętu, dom z wieloma zaznaczonymi akcesoriami lub siłownia |
| Baza ćwiczeń | Rekordy z wymaganym wyposażeniem, grupą mięśni, poziomem i instrukcją; pochodzenie i licencja sprawdzone przed użyciem |
| Generowanie planu | Siła lub mobilność/stretching; orientacyjny czas dopasowany do wybranego limitu |
| Współpraca agentów | UI/User Proxy, Trener oraz Safety Guard wymieniają kontekst, a wynikająca z tego aktualizacja jest widoczna |
| Modyfikacja w czacie | Prosta zamiana ćwiczenia lub sprzętu; możliwość kolejnych poprawek |
| Safety Guard | Podstawowe reguły bólu/urazu, blokada ruchów oznaczonych jako ryzykowne dla wskazanego obszaru, zachowanie przy braku zamiennika i ciężkim urazie |
| Instrukcje | Kolejność, rozgrzewka, serie, przerwy i opis techniki; dla niepoczątkujących pojęcie upadku technicznego |
| Interfejs na żywo | Plan odświeża się bez przeładowania strony |
| Obsługa braku dopasowania | Jasny komunikat, gdy katalog nie ma pasującego ćwiczenia/sprzętu; brak fikcyjnego ćwiczenia |

## Poza pierwszym MVP

- Konto użytkownika, historia i zapisywanie planu jako podstawy kolejnych treningów.
- Subskrypcja, płatności i ostateczny podział funkcji darmowych/płatnych. Freemium plus opłata miesięczna jest hipotezą modelu, nie ustalonym cennikiem.
- Rankingi znajomych, odznaki, grywalizacja i zaawansowane statystyki roczne.
- Integracja z Apple Watch, Garminem i innymi urządzeniami; analiza tętna na żywo.
- Generowanie animacji 3D dla każdego ruchu.
- Rozbudowany generator cardio. Możliwe są proste sugestie aktywności, ale nie pełne plany cardio.
- Wersje językowe poza polską; angielski i inne języki są kierunkiem dalszego rozwoju.
- Duży panel dla trenerów, rozbudowany B2B i automatyczna diagnoza/rehabilitacja.

## Zbiory danych do prototypu

Kaggle jest źródłem kandydatów, nie automatycznym potwierdzeniem jakości ani praw. Najlepszy obecnie dopasowany kandydat to RepDB Free Exercise Database, lecz jego ograniczenia licencyjne wymagają osobnego sprawdzenia. Inne źródła oraz ryzyka są opisane w [audycie konkurencji](./competitor-audit.md).

Przed włączeniem danych do programu należy ujednolicić nazwy ćwiczeń, ekwipunek, poziomy i grupy mięśni, sprawdzić braki/duplikaty oraz ustalić, czy licencja dopuszcza użycie przez agentów AI. Dane same w sobie nie zatwierdzają treningu, instrukcji technicznej ani zamienników po bólu.

## Testy i metryki

Nie podano jeszcze żadnych wyników testów użytkowników. Poniższe pomiary to plan walidacji, nie benchmarki ani kryteria już spełnione:

- czy plan respektuje wybrany tryb sprzętu;
- czas od ustawienia parametrów do pierwszego planu;
- czy użytkownik rozumie i potrafi wykonać instrukcje;
- ile razy prosi o modyfikację i czy agent poprawnie aktualizuje plan;
- czy trening mieści się w dostępnych minutach;
- czy Safety Guard odrzuca wcześniej przygotowane przypadki testowe z bólem/urazem;
- czy użytkownik wraca i czy rozważa płatną wersję po użyciu darmowej.

Przykładowa mała próba (np. kilka–kilkanaście osób) może pomóc zebrać obserwacje, ale konkretne progi procentowe należy ustalić po pierwszym pilotażu i nie przedstawiać jako wyników badań.

## [RISKS]

- **Ryzyko Safety Guard:** nie będzie początkowo weryfikowany przez specjalistę; błędna zamiana może nie ochronić przed nasileniem bólu.
- **Ryzyko technicznego upadku:** użytkownicy mogą rozumieć to pojęcie różnie; instrukcje muszą mówić o końcu poprawnej techniki, a nie wymuszać niekontrolowanego powtórzenia.
- **Ryzyko początkujących:** dokładny schemat powtórzeń/wysiłku dla początkujących pozostaje do ustalenia.
- **Ryzyko katalogu:** sprzęt dodany ręcznie może nie mieć przypisanych ćwiczeń; tryb „siłownia” może zakładać urządzenie, które w danej placówce jest niedostępne.
- **Ryzyko prawne i danych:** część Kaggle data jest skrobana, ograniczona niekomercyjnie lub ma oddzielne warunki dla mediów i AI.
- **Ryzyko zbyt dużego MVP:** siła, mobilność, różne poziomy, pełna siłownia, domowe akcesoria, czat i trzy agenty to już ambitny zakres dla projektu na zajęcia.
- **Ryzyko monetyzacji:** nie wiadomo jeszcze, które funkcje powinny być darmowe ani jaka cena byłaby akceptowalna.

**Kluczowe pytanie:** jaki schemat intensywności i liczby powtórzeń ma stosować plan dla początkujących, skoro nie mają ćwiczyć do upadku technicznego?
