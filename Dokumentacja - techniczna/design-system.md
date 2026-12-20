# Time-Fit Builder — design system

## Cel i status

To propozycja systemu wizualnego dla polskojęzycznego MVP. Ma wspierać szybkie przygotowanie treningu, czytelność parametrów i spokojny odbiór informacji o bezpieczeństwie — bez krzykliwych kolorów ani wizualnego przeciążenia.

Podgląd kierunku: [design-system-preview.svg](./design-system-preview.svg). To plansza referencyjna dla projektanta lub agenta implementującego UI, a nie gotowy ekran ani dodatkowy wymóg produktowy.

![Plansza referencyjna design systemu Time-Fit Builder](./design-system-preview.svg)

## Zasady projektowe

1. **Jedno główne zadanie na ekran:** dopasuj parametry → wybierz sprzęt → pokaż plan → pozwól go zmienić.
2. **Czytelność przed ozdobnikami:** priorytetem są nazwy ćwiczeń, czas, serie, przerwy i wymagany sprzęt.
3. **Przewidywalność:** te same akcje i stany wyglądają tak samo w całej aplikacji.
4. **Spokojny ton:** zieleń i neutralne tła tworzą łagodny charakter; kolor nie zastępuje tekstowego wyjaśnienia.
5. **Dostępność:** czytelny kontrast, widoczne etykiety, obsługa klawiaturą i cele dotykowe odpowiednie dla telefonu.
6. **Bezpieczna komunikacja:** ostrzeżenia są konkretne i neutralne; interfejs nigdy nie sugeruje diagnozy ani gwarancji bezpieczeństwa treningu.

## Typografia

Maksymalnie dwa kroje:

| Rola | Krój | Użycie |
|---|---|---|
| Nagłówki | **Manrope**, fallback: `Arial, sans-serif` | Tytuły stron i sekcji, krótkie wyróżnione wartości. Używać oszczędnie, w wadze 600–700. |
| Tekst i UI | **Inter**, fallback: `Arial, sans-serif` | Tekst główny, etykiety, formularze, nawigacja, przyciski i dłuższe instrukcje. Wagi 400–600. |

Jeśli fonty nie są dostępne lokalnie lub nie zostały dodane do projektu, interfejs ma działać na fallbackach bez zdalnego pobierania na siłę. Nie dodawać trzeciego kroju. Rozmiary bazowe:

- tekst główny: 16 px / 24 px;
- tekst pomocniczy: 14 px / 20 px — nie używać do kluczowych instrukcji;
- podpisy i metadane: minimum 12 px / 16 px, tylko dla informacji drugorzędnych;
- H1: 32 px / 40 px desktop, 28 px / 36 px mobile;
- H2: 24 px / 32 px;
- H3: 18 px / 26 px.

Ważne liczby (np. czas sesji) mogą być większe, ale nie powinny zmieniać kroju ani utrudniać odczytu.

## Paleta kolorów

| Token | HEX | Zastosowanie |
|---|---|---|
| `canvas` | `#F5F7F5` | Główne tło strony — neutralne, lekko zielonkawe. |
| `surface` | `#FFFFFF` | Karty, formularze i powierzchnie nad tłem. |
| `text-primary` | `#202A25` | Nagłówki i podstawowy tekst. |
| `text-secondary` | `#586760` | Opisy, etykiety pomocnicze i metadane. |
| `border` | `#DCE5DF` | Subtelne obramowania i separatory. |
| `primary` | `#2F6654` | Główne przyciski, aktywne wybory i akcenty interaktywne. |
| `primary-hover` | `#255441` | Stan hover/focus przycisku głównego. |
| `primary-soft` | `#E7F0EA` | Delikatne tło zaznaczenia i paneli pomocniczych. |
| `accent` | `#A8783E` | Rzadki, dekoracyjny akcent; nie stosować jako tekst na białym tle bez weryfikacji kontrastu. |
| `success-text` / `success-bg` | `#286044` / `#EAF3ED` | Sukces lub stan zweryfikowany, zawsze z etykietą tekstową. |
| `warning-text` / `warning-bg` | `#76531F` / `#FBF3E3` | Uwaga wymagająca namysłu; nie oznacza diagnozy. |
| `danger-text` / `danger-bg` | `#943B36` / `#F8EBE9` | Błąd lub ważna blokada, z jasnym wyjaśnieniem tekstowym. |

Nie używać czystej czerni, jaskrawych neonów ani dużych powierzchni nasyconych czerwienią/żółcią. Kolor ostrzegawczy nie może być jedynym nośnikiem znaczenia. Dla tekstu i komponentów sprawdzać kontrast WCAG 2.2 AA na rzeczywistym tle (co najmniej 4.5:1 dla zwykłego tekstu, 3:1 dla dużego tekstu i istotnych elementów UI).

## Odstępy i geometria

Bazowa jednostka odstępu: **4 px**. Używać spójnej skali:

`4, 8, 12, 16, 24, 32, 48, 64 px`

- Wewnątrz małych kontrolek: 8–12 px.
- Odstęp między etykietą a polem: 8 px.
- Odstęp między elementami tej samej grupy: 12–16 px.
- Wewnętrzny padding karty: 20–24 px.
- Odstęp między sekcjami: 32–48 px.
- Maksymalna szerokość głównej treści: około 1200 px; dłuższy tekst utrzymywać w wygodnej szerokości czytania.

Promienie narożników:

- pola i przyciski: 10–12 px;
- karty i panele: 16 px;
- pigułki/chipy: pełne zaokrąglenie.

Obramowania mają być subtelne (`border`); cień może delikatnie oddzielać modal lub podniesioną kartę, ale nie powinien zastępować hierarchii ani obramowania.

## Komponenty i interakcje

- **Przycisk główny:** pełne tło `primary`, biały tekst, wyraźna nazwa akcji, wysokość minimum 44 px. Na jednym widoku tylko jedna dominująca akcja.
- **Przycisk drugorzędny:** biała/przezroczysta powierzchnia, obramowanie `border`, tekst `text-primary`.
- **Tryb treningu:** trzy jawnie opisane opcje: „Dom bez sprzętu”, „Dom z akcesoriami”, „Siłownia”. Aktywny wybór wyróżniać obramowaniem i tekstem/ikoną, nie wyłącznie kolorem.
- **Sprzęt:** checkboxy z nazwą i widocznym stanem; „dodaj inny sprzęt” nie może sugerować, że katalog na pewno obsługuje nowy przedmiot.
- **Suwaki/kontrolki:** zawsze z etykietą, aktualną wartością i zrozumiałymi krańcami skali. Działają z klawiatury; nie polegać wyłącznie na przeciąganiu.
- **Karta ćwiczenia:** nazwa, obszar/grupa mięśni zgodna z katalogiem, wymagany sprzęt, serie/powtórzenia lub czas, przerwa oraz instrukcja. Nie ukrywać wymaganego sprzętu.
- **Czat:** widoczne pole tekstowe z podpowiedzią przykładowej prośby; odpowiedzi asystenta odróżniać od planu i od komunikatów bezpieczeństwa.
- **Stan ładowania:** krótko informować, że plan jest przygotowywany lub aktualizowany; nie sugerować, że wynik jest już zweryfikowany.
- **Komunikaty Safety Guard:** tekstowy powód, następny krok i spokojny ton. W przypadku braku bezpiecznego dopasowania pokazać wstrzymanie i zalecenie specjalisty zgodne z zakresem MVP.

## Układ responsywny

Poniższe breakpointy są propozycją implementacyjną, nie ograniczeniem produktu:

- **poniżej 640 px:** jedna kolumna, kontrolki i karty na pełną szerokość, przyciski wygodne do dotyku; czat i podsumowanie nie mogą zasłaniać planu;
- **640–1023 px:** układ elastyczny, dwie kolumny tylko dla krótkich kontrolek, pełna szerokość dla planu;
- **od 1024 px:** czytelna kolumna treści, opcjonalny panel kontekstowy; nie rozciągać tekstu i kart ćwiczeń na całą szerokość ekranu.

Przy szerokości 320 px nie powinien pojawiać się poziomy scroll dla podstawowego przepływu. Zmiana układu nie może zmieniać kolejności logicznej formularza.

## Dostępność

- Stosować semantyczne nagłówki, etykiety formularzy i przyciski z nazwami opisującymi działanie.
- Widoczny focus klawiatury ma kontrastować z tłem; nie usuwać outline bez równoważnego zamiennika.
- Zachować obsługę klawiaturą oraz czytelne stany hover, focus, active, disabled i error.
- Informacje o błędach i bezpieczeństwie podawać tekstem; nie sygnalizować ich wyłącznie kolorem, ikoną ani pozycją.
- Użyć minimalnego celu dotykowego 44 × 44 px dla kluczowych kontrolek.
- Obsłużyć preferencję ograniczenia animacji; animacje nie mogą opóźniać odczytu planu.
- Sprawdzać kontrast WCAG 2.2 AA na gotowych kombinacjach tekstu i tła.

## Brief dla agenta implementującego UI

> Zbuduj spokojny, polskojęzyczny interfejs Time-Fit Builder dla osoby, której zmienił się plan dnia. Użyj design systemu z tego dokumentu i planszy SVG jako kierunku wizualnego. Zachowaj maksymalnie dwa kroje (Manrope dla nagłówków, Inter dla UI, z systemowymi fallbackami), stonowaną zieleń, jasne neutralne tła i skalę odstępów opartą na 4 px. Prowadź użytkownika przez wybór czasu/energii, typu sesji i trybu sprzętu; następnie pokaż czytelny plan oraz możliwość jego modyfikacji w czacie. Używaj jawnych etykiet, widocznych stanów klawiatury i komunikatów tekstowych. Nie wymyślaj ćwiczeń ani możliwości backendu, nie przedstawiaj AI jako diagnozy lub gwarancji bezpieczeństwa i nie dodawaj nieustalonych funkcji (kont, historii, płatności). Jeśli implementacja wymaga decyzji technicznej, oznacz ją jako otwartą zamiast zgadywać.

## Otwarte punkty

- Fonty mogą zostać dostarczone lokalnie po wyborze stosu; do tego czasu używać fallbacków bez zewnętrznego importu.
- Konkretne wartości suwaków, formularzy i stany pustego ekranu należy doprecyzować w prototypie UX.
- Ilustracje ćwiczeń, filmy i animacje wymagają osobnego sprawdzenia licencji; plansza design systemu nie zakłada użycia zewnętrznych mediów treningowych.
