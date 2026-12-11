# Time-Fit Builder — stress-test pomysłu

## Werdykt: PROCEED WITH CAUTION

Pomysł odpowiada na konkretną sytuację: użytkownik ma nieregularny dzień i chce dostać plan odpowiadający jego czasowi, poziomowi energii, celowi oraz faktycznie dostępnemu sprzętowi. Ważnym elementem jest możliwość dalszej rozmowy i zmiany planu bez rozpoczynania od początku.

Nie ma jeszcze wyników rozmów, testów ani płatności potwierdzających popyt. Werdykt oznacza więc „sprawdź małym prototypem”, a nie „rynek jest potwierdzony”. Trzeba też odróżnić atrakcyjną koncepcję wieloagentową od wartości, za którą użytkownik faktycznie wróci lub zapłaci.

## Pięć filtrów ryzyka

### 1. Dotarcie do klientów (Distribution Hell)

Rynek pierwszego etapu to Polska, a interfejs ma być po polsku. Odbiorcy mogą jednak korzystać już z aplikacji treningowych, filmów, trenerów i darmowych planów. Samo wykorzystanie AI nie wyjaśnia, gdzie znaleźć użytkownika ani dlaczego ma zmienić swoje obecne rozwiązanie.

**Hipotezy do sprawdzenia:**

- dorośli 18–40 lat, którzy łączą naukę lub siedzącą pracę z napiętym grafikiem, będą dostępni przez społeczności treningowe, uczelnie, trenerów i treści o krótkich treningach;
- osoby, które samodzielnie wybierają nawyki i subskrypcje, będą gotowe wypróbować generator zamiast improwizować albo użyć istniejącej aplikacji.

**Test przed rozbudową produktu:** porozmawiaj z osobami z tej grupy o ostatnim treningu, który nie pasował do dnia. Zapytaj, co zrobiły w praktyce, jakiego sprzętu wtedy nie miały i co obecnie pomaga im zmienić plan. Nie zaczynaj od pytania, czy podoba im się pomysł.

### 2. Funkcja czy produkt?

Personalizacja planów, trening w domu i dostosowanie do grafiku już pojawiają się w ofertach konkurentów. Chatbot może też podać pomysły na ćwiczenia. „AI tworzy trening” nie jest samo w sobie wyróżnikiem.

**Hipoteza:** wartością będzie połączenie kilku rzeczy w jednym, krótkim przepływie: wybór sprzętu, wygenerowanie wykonalnej sesji i wielokrotna zmiana ćwiczeń w czacie, kiedy sprzęt się zmieni, maszyna jest zajęta albo użytkownik ma konkretną preferencję.

**Test:** obserwuj, jak tester radzi sobie z trzema sytuacjami: dom bez sprzętu, dom z zaznaczonymi akcesoriami oraz siłownia z niedostępną maszyną. Sprawdź również, czy prosi o kolejne zmiany w trakcie treningu. To propozycja eksperymentu, nie wynik badania.

### 3. Pułapka obsługi i jakości

Katalog musi opisywać ćwiczenia, sprzęt, grupy mięśni, poziom trudności oraz sposób wykonania. Trzeba połączyć różne datasety, ujednolicić nazwy i sprawdzić licencje. Zgłoszenie bólu dodatkowo podnosi wymagania wobec logiki doboru.

**Hipoteza:** trzech agentów — User Proxy, Trener i Safety Guard — może współpracować nad jednym planem bez tworzenia chaosu, o ile każdy ma jasno ograniczoną rolę i korzysta z kontrolowanej bazy.

**Test:** na niewielkim zbiorze ćwiczeń sprawdź scenariusze sprzętu, preferencji i bólu. Przejrzyj wygenerowane plany ręcznie. Sprawdź, czy agent nie dopisał ćwiczenia spoza katalogu i czy aktualizacja nie zostawiła w planie ćwiczenia wymagającego niedostępnego sprzętu.

### 4. Witamina zamiast palącego problemu

Użytkownik może skrócić zapisany plan, wybrać inne ćwiczenie albo całkiem zrezygnować. Nie wiadomo jeszcze, jak często brak dopasowania sprzętu lub czasu prowadzi do tak dużej frustracji, że użytkownik będzie chciał kolejnej aplikacji.

**Hipoteza:** szybkie dostosowanie ułatwi użytkownikowi dokończenie sesji i wrócenie do aplikacji przy następnym treningu.

**Test:** prototyp może mierzyć, czy użytkownik dostał wykonalny plan, poprosił o zmianę, wykonał sesję i wrócił w późniejszym terminie. Próg sukcesu należy ustalić po pierwszych testach, a nie przedstawiać go jako istniejącą daną.

### 5. Brak trwałej przewagi (Zero-Moat)

UI, katalog ćwiczeń i proste generowanie można skopiować. Zespół wieloagentowy jest elementem wymaganym w projekcie, ale niekoniecznie powodem, dla którego użytkownik wybierze produkt.

**Hipoteza:** z czasem przewagę może tworzyć sprawdzona taksonomia sprzętu, dobre dopasowanie ćwiczeń do dostępności i poziomu, czytelna obsługa modyfikacji oraz wiarygodne źródła danych.

**Test:** poproś użytkownika o porównanie wykonania konkretnego zadania z aplikacją, której już używa. Zapisz, co było szybsze, łatwiejsze lub bardziej zrozumiałe; nie traktuj samej obecności agentów jako dowodu przewagi.

## Realistyczny scenariusz porażki

Projekt buduje trzy agentowe role, obsługuje wiele akcesoriów i prezentuje długą listę ćwiczeń, ale nie ma spójnego katalogu ani przekonującego planu. Agent proponuje sprzęt niedostępny w danym miejscu lub niejasny zamiennik po zgłoszeniu bólu. Testujący traktują narzędzie jak jednorazową ciekawostkę, a nie wracają ani nie płacą. Zespół dodaje rankingi, integracje i kolejne funkcje, zamiast poprawić dopasowanie planu i dotarcie do użytkowników.

## Walidacja przed większą inwestycją

Nie podano dotąd wyników wywiadów, testów prototypu, retencji ani płatności. Poniższe punkty są **propozycjami testów**, a nie pomiarami lub potwierdzonymi progami:

| Założenie | Jak sprawdzić |
|---|---|
| Problem występuje w życiu odbiorców | Rozmowy o ostatnich przypadkach, kiedy zmienił się czas, energia albo dostępny sprzęt |
| Plan odpowiada wyposażeniu | Testować dom bez sprzętu, listę akcesoriów domowych i siłownię; odnotować każdy błędny wymóg sprzętowy |
| Modyfikowanie planu jest użyteczne | Dać testerom możliwość wielokrotnych próśb o zmianę w czacie |
| Plan jest zrozumiały i wykonalny | Obserwować, czy użytkownik rozumie serie, przerwy, poziom wysiłku i instrukcje |
| Safety Guard zachowuje ostrożność | Sprawdzić scenariusze bólu i urazów na kontrolowanym zestawie przypadków; nie mylić testu z kliniczną walidacją |
| Istnieje gotowość do zapłaty | Dopiero po dostarczeniu wartości przetestować freemium, konkretną granicę planu darmowego i płatnego oraz cenę |

## Najbliższy krok

Przygotuj prototyp jednego przebiegu: wybór czasu, zmęczenia i celu; tryb „dom bez sprzętu”, „dom z akcesoriami” lub „siłownia”; generowanie planu siłowego albo mobilności; jedna lub więcej zmian przez czat; Safety Guard sprawdzający ograniczenia. Po testach z odbiorcami zdecyduj, które funkcje i progi warto rozbudować.

## [RISKS]

- **Ryzyko rynku:** dotychczas nie przedstawiono dowodów, że problem występuje wystarczająco często lub uzasadnia subskrypcję.
- **Ryzyko zakresu:** wiele celów, poziomów i rodzajów sprzętu może rozciągnąć MVP poza możliwości projektu.
- **Ryzyko bezpieczeństwa:** wczesny Safety Guard nie będzie zweryfikowany przez specjalistę. Nie może być reklamowany jako gwarancja bezpiecznego planu ani narzędzie medyczne.
- **Ryzyko treningu do upadku:** praca do upadku technicznego dla poziomu średnio zaawansowanego i zaawansowanego wymaga jasnych instrukcji oraz osobnej walidacji; nie należy stosować jej wobec początkujących.
- **Ryzyko datasetów:** Kaggle nie jest automatycznie źródłem danych o zweryfikowanej jakości ani licencji. Część zbiorów pochodzi ze skrobania stron lub ogranicza komercyjne użycie.
- **Ryzyko AI:** model może błędnie zinterpretować prośbę albo ominąć granice katalogu. Safety Guard powinien mieć twarde ograniczenia i móc zablokować wynik.
- **Ryzyko przychodów:** model freemium i miesięczna subskrypcja są kierunkiem, ale darmowy/płatny podział i cena nie są jeszcze ustalone.

**Kluczowe pytanie:** czy użytkownicy wybiorą zmianę planu przez czat zamiast samodzielnie szukać zamiennika w swojej obecnej aplikacji?
