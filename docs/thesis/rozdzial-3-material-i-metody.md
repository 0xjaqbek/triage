# Rozdział 3. Materiał i metody

## 3.1. Cel i uzasadnienie badania

Celem niniejszej pracy było porównanie efektywności cyfrowego systemu wspomagania segregacji medycznej i dokumentacji zdarzenia z dużą liczbą poszkodowanych (aplikacja TRIAGE MCI) z obowiązującą metodą papierową w warunkach symulowanego zdarzenia masowego. Badanie miało charakter dwuczęściowy: obejmowało eksperyment symulacyjny z zastosowaniem schematu crossover oraz ogólnopolską ankietę skierowaną do ratowników medycznych.

Uzasadnienie podjęcia badania wynika z przesłanek zidentyfikowanych w przeglądzie literatury (rozdział 2):

1. Algorytm START, choć ugruntowany w praktyce, charakteryzuje się znaczącymi wskaźnikami overtriage (w badaniach ok. 23–53%) i undertriage (ok. 2–6%) [Kahn i in., 2009; Hong i in., 2017], których jednym ze źródeł jest błąd ludzki wynikający ze stresu, zmęczenia i niedostatecznego doświadczenia [Risavi i in., 2001].
2. Obowiązująca *Procedura postępowania na wypadek wystąpienia zdarzenia z dużą liczbą poszkodowanych* (MZ v2.3, 2024) definiuje obowiązkowe narzędzia dokumentacyjne — Tabelę Dyslokacji Poszkodowanych, Tabelę Szpitali i Raport GDM — które funkcjonują wyłącznie w formie papierowej, co stanowi potencjalne ograniczenie operacyjne.
3. Cyfryzacja procesu segregacji i dokumentacji ma potencjał do standaryzacji, automatyzacji i usprawnienia raportowania, lecz brakuje badań porównawczych oceniających ten potencjał w kontekście polskiego systemu ratownictwa medycznego i obowiązujących regulacji.
4. Istniejące rozwiązania cyfrowe nie spełniają łącznie wszystkich wymagań praktyki polowej (kompletność funkcjonalna, praca offline, dostępność w języku polskim, bezpłatność) ani nie realizują funkcjonalności odpowiadającej narzędziom z Procedury MZ v2.3.

## 3.2. Pytania badawcze i hipotezy

### 3.2.1. Pytanie badawcze w formacie PICOT

| Element | Definicja |
|---------|-----------|
| **P** (Population) | Ratownicy medyczni i studenci ratownictwa medycznego (n=40-50) |
| **I** (Intervention) | Segregacja z użyciem aplikacji TRIAGE MCI |
| **C** (Comparison) | Segregacja i dokumentacja metodą papierową (formularze zał. 12–14 Procedury MZ v2.3) |
| **O** (Outcome) | Całkowity czas realizacji zadań KAM, trafność klasyfikacji (T1-T4), poprawność i kompletność dokumentacji zdarzenia (zał. 12–14), subiektywna ocena użyteczności |
| **T** (Time) | Jednorazowa symulacja z crossover (dwa scenariusze) |

### 3.2.2. Szczegółowe pytania badawcze

Na podstawie powyższego sformułowano następujące pytania badawcze:

**PB1:** Czy zastosowanie aplikacji TRIAGE MCI wpływa na całkowity czas realizacji zadań KAM (segregacja, dyslokacja, dokumentacja) oraz na czas poszczególnych faz w porównaniu z metodą tradycyjną?

**PB2:** Czy trafność klasyfikacji segregacyjnej (zgodność z kluczem referencyjnym) różni się między metodą cyfrową a metodą tradycyjną?

**PB3:** Czy dokumentacja zdarzenia (zał. 12–14) sporządzona z użyciem aplikacji jest poprawniejsza, tj. wierniej odzwierciedla rzeczywisty przebieg akcji, i pełniejsza niż dokumentacja papierowa?

**PB4:** Jak ratownicy medyczni i studenci ratownictwa oceniają użyteczność aplikacji TRIAGE MCI w porównaniu z metodą tradycyjną?

**PB5:** Jaki jest stosunek polskich ratowników medycznych do cyfrowych narzędzi wspomagających segregację i jakie bariery wdrożeniowe identyfikują?

### 3.2.3. Hipotezy badawcze

Na podstawie przesłanek z przeglądu literatury sformułowano następujące hipotezy:

**H1 (główna):** Średni całkowity czas realizacji zadań KAM (t_suma = t_A + t_C1 + t_C2 + t_D) różni się istotnie statystycznie między aplikacją TRIAGE MCI a metodą tradycyjną. Hipoteza ma charakter niekierunkowy (uzasadnienie w podrozdziale 1.3); czasy poszczególnych faz stanowią miary drugorzędowe.

**H2 (hipoteza dodatkowa):** Trafność klasyfikacji segregacyjnej (odsetek prawidłowo przypisanych kategorii T1-T4) jest istotnie wyższa przy zastosowaniu aplikacji niż przy metodzie tradycyjnej.

**H3:** Poprawność danych w dokumentacji zdarzenia (Wskaźnik Poprawności Dokumentacji, WPD — podrozdział 3.4.6) jest istotnie wyższa przy zastosowaniu aplikacji niż przy metodzie tradycyjnej. Kompletność dokumentacji (lista kontrolna zał. 14) stanowi miarę uzupełniającą.

**H4:** Uczestnicy badania oceniają aplikację TRIAGE MCI jako narzędzie o wysokiej użyteczności (wynik powyżej 68 punktów w skali SUS).

**Hipoteza zerowa (H0)** dla hipotez H1-H3: Nie istnieje statystycznie istotna różnica między metodą cyfrową a tradycyjną w zakresie badanej zmiennej. Wszystkie testy dla H1-H3 przeprowadzane są jako dwustronne, także tam, gdzie hipoteza badawcza wskazuje oczekiwany kierunek różnicy.

### 3.2.4. Ocena pytania badawczego według kryteriów FINER

| Kryterium | Ocena |
|-----------|-------|
| **F** (*Feasible*) | Autor ma bezpośredni dostęp do grupy 40-50 uczestników (współstudenci kierunku ratownictwo medyczne oraz współpracownicy — czynni ratownicy medyczni). Aplikacja TRIAGE MCI jest gotowa i przetestowana. Scenariusze symulacyjne są możliwe do przygotowania przy minimalnych nakładach materialnych. |
| **I** (*Interesting*) | Cyfryzacja ratownictwa medycznego jest aktualnym i dynamicznie rozwijającym się obszarem, budzącym zainteresowanie zarówno środowiska akademickiego, jak i praktyków. |
| **N** (*Novel*) | W polskiej literaturze brak badań porównawczych oceniających efektywność aplikacji mobilnych do segregacji medycznej w zdarzeniach masowych. Badanie wypełnia zidentyfikowaną lukę badawczą. |
| **E** (*Ethical*) | Badanie przeprowadzane jest w warunkach symulacyjnych, bez udziału realnych pacjentów. Udział jest dobrowolny, a dane anonimowe. Nie występują zagrożenia etyczne. |
| **R** (*Relevant*) | Wyniki badania mogą mieć bezpośrednie przełożenie na praktykę szkoleniową i operacyjną w polskim systemie ratownictwa medycznego. |

## 3.3. Schemat badania

Badanie zaprojektowano jako dwuczęściowe, z komplementarnymi źródłami danych:

**Część I — Eksperyment symulacyjny** (dane pierwotne, badanie dynamiczne)
Badanie eksperymentalne z zastosowaniem schematu crossover (krzyżowego), w którym każdy uczestnik pełnił rolę zarówno grupy eksperymentalnej, jak i kontrolnej. Schemat ten pozwolił na eliminację zmienności międzyosobniczej i uzyskanie istotnych statystycznie wyników przy relatywnie niewielkiej próbie.

**Część II — Ankieta internetowa** (dane pierwotne, badanie przekrojowe)
Anonimowa ankieta internetowa skierowana do ratowników medycznych w Polsce, mająca na celu zbadanie postaw, doświadczeń i barier związanych z cyfryzacją segregacji medycznej.

Poniższy schemat ilustruje ogólną strukturę badania:

```
BADANIE
├── Część I: Eksperyment crossover (n=40-50)
│   ├── Sekwencja 1: Tradycyjna / Scenariusz 1 → Aplikacja / Scenariusz 2
│   ├── Sekwencja 2: Aplikacja / Scenariusz 1 → Tradycyjna / Scenariusz 2
│   ├── Sekwencja 3: Tradycyjna / Scenariusz 2 → Aplikacja / Scenariusz 1
│   ├── Sekwencja 4: Aplikacja / Scenariusz 2 → Tradycyjna / Scenariusz 1
│   ├── Pomiar: czas (fazy + t_suma), trafność, poprawność i kompletność dokumentacji
│   └── Kwestionariusz SUS + preferencje
│
└── Część II: Ankieta internetowa (cel: n=100-200+)
    ├── Doświadczenie z MCI i szkolenia
    ├── Stosunek do narzędzi cyfrowych
    ├── Bariery i czynniki adopcji
    └── Procedura MZ v2.3 i dokumentacja papierowa (zał. 12–14)
```

## 3.4. Część I — Eksperyment symulacyjny

### 3.4.1. Grupa badana

Do udziału w eksperymencie zaproszono dwie grupy uczestników:

**Grupa A — studenci ratownictwa medycznego** (n=20-30): Studenci drugiego stopnia (studia magisterskie) kierunku ratownictwo medyczne, posiadający co najmniej tytuł licencjata w zakresie ratownictwa medycznego oraz ukończone szkolenie z zakresu segregacji medycznej w zdarzeniach masowych.

**Grupa B — czynni ratownicy medyczni** (n≈20): Ratownicy medyczni zatrudnieni w systemie Państwowego Ratownictwa Medycznego, posiadający co najmniej roczne doświadczenie zawodowe.

**Kryteria włączenia:**
- ukończone szkolenie z zakresu algorytmu START;
- posiadanie smartfona z systemem Android lub iOS;
- wyrażenie świadomej zgody na udział w badaniu.

**Kryteria wyłączenia:**
- wcześniejsze korzystanie z aplikacji TRIAGE MCI (aby uniknąć efektu wprawy);
- odmowa udziału lub wycofanie zgody na dowolnym etapie badania.

### 3.4.2. Randomizacja

Uczestnicy zostali losowo przydzieleni do czterech sekwencji eksperymentalnych, w których zrównoważono jednocześnie kolejność metod i kolejność scenariuszy:

| Sekwencja | Sesja 1 | Przerwa | Sesja 2 |
|---|---|---|---|
| **S1** (TA-12) | Tradycyjna — Scenariusz 1 | 15 min | Aplikacja — Scenariusz 2 |
| **S2** (AT-12) | Aplikacja — Scenariusz 1 | 15 min | Tradycyjna — Scenariusz 2 |
| **S3** (TA-21) | Tradycyjna — Scenariusz 2 | 15 min | Aplikacja — Scenariusz 1 |
| **S4** (AT-21) | Aplikacja — Scenariusz 2 | 15 min | Tradycyjna — Scenariusz 1 |

Zastosowano randomizację blokową z blokami o długości 4 (każdy blok zawiera po jednym przydziale do każdej sekwencji, w losowej kolejności), z warstwowaniem według grupy uczestników (studenci / czynni ratownicy). Listę randomizacyjną wygenerowano generatorem liczb losowych przed rozpoczęciem badania. Zapewnia to równą liczebność sekwencji oraz zrównoważenie podgrup.

Zrównoważenie kolejności metod kontroluje efekt uczenia się (*period effect*) — gdyby wszyscy uczestnicy zaczynali od tej samej metody, wynik drugiej sesji mógłby być zawyżony ze względu na nabyte doświadczenie. Zrównoważenie kolejności scenariuszy pozwala dodatkowo oddzielić ewentualną różnicę trudności scenariuszy od efektu okresu: w schemacie dwusekwencyjnym (scenariusz 1 zawsze jako pierwszy) oba te efekty byłyby ze sobą nierozerwalnie splecione.

### 3.4.3. Scenariusze symulacyjne

Przygotowano dwa scenariusze zdarzenia masowego o zbliżonej trudności i strukturze. Każdy scenariusz obejmował 12 poszkodowanych z następującym rozkładem kategorii segregacyjnych:

| Kategoria | Scenariusz 1 | Scenariusz 2 |
|-----------|-------------|-------------|
| T1 (czerwony) | 3 | 3 |
| T2 (żółty) | 3 | 3 |
| T3 (zielony) | 4 | 4 |
| T4 (czarny) | 2 | 2 |
| **Razem** | **12** | **12** |

**Scenariusz 1: Wypadek autobusu na drodze krajowej**
Autobus miejski zderzył się z samochodem ciężarowym. Na miejscu 12 poszkodowanych o zróżnicowanym stopniu obrażeń. Każdy poszkodowany został opisany na indywidualnej karcie zawierającej: płeć, przybliżony wiek, opis obrażeń widocznych, stan świadomości, obecność oddechu, zdolność chodzenia oraz dodatkowe informacje kliniczne (np. masywne krwawienie z kończyny, siniaki na klatce piersiowej, widoczna deformacja kończyny).

**Scenariusz 2: Wybuch gazu w budynku wielorodzinnym**
Eksplozja gazu w czteropiętrowym bloku mieszkalnym. Na miejscu 12 poszkodowanych. Analogiczna struktura kart pacjentów jak w scenariuszu 1, z odmiennym mechanizmem urazowym (oparzenia, urazy od odłamków, urazy inhalacyjne, przysypanie gruzem).

Scenariusze zaprojektowano tak, aby:
- zawierały porównywalny rozkład kategorii segregacyjnych;
- każdy krok algorytmu START był testowany co najmniej dwukrotnie;
- obejmowały przypadki jednoznaczne i niejednoznaczne (graniczne między kategoriami);
- były realistyczne i klinicznie wiarygodne;
- różniły się kontekstem i mechanizmem urazu, aby zminimalizować efekt pamięciowy.

Aby ograniczyć efekt sufitu w ocenie trafności (H2), karty nie podają gotowych wartości progowych dla wszystkich pacjentów. W każdym scenariuszu cztery karty zawierają surowe obserwacje, które uczestnik musi sam zinterpretować: liczbę oddechów policzoną w ciągu 15 lub 30 sekund (w tym jeden przypadek z wartością dokładnie na progu 30/min), opis nawrotu kapilarnego zamiast liczby sekund oraz brak tętna promieniowego przy wyczuwalnym tętnie na tętnicy szyjnej. Część kart opisuje pacjentów, których wygląd sugeruje cięższą kategorię, niż wynika z algorytmu (np. rozległe oparzenia lub porażenie kończyn przy prawidłowych parametrach), oraz pacjentów chodzących mimo niepokojących objawów. Na kartach nie wyróżniono pogrubieniem wartości nieprawidłowych. Pełną listę przypadków granicznych zawiera klucz referencyjny w aneksie.

Prawidłowość kategoryzacji każdego przypadku (klucz referencyjny) została ustalona niezależnie przez dwóch doświadczonych ratowników medycznych. W przypadku rozbieżności przeprowadzono dyskusję i osiągnięto konsensus. Ponieważ każdy scenariusz występuje w badaniu zarówno w pierwszej, jak i w drugiej sesji, oraz z każdą z metod (podrozdział 3.4.2), ewentualna różnica trudności scenariuszy jest szacowana w analizie statystycznej i nie wpływa na porównanie metod.

### 3.4.4. Przebieg eksperymentu

Eksperyment przeprowadzono według następującego protokołu:

**Faza 0: Przygotowanie (przed dniem eksperymentu)**
- Przygotowanie urządzeń z aplikacją TRIAGE MCI v2.6.0 w trybie eksperymentalnym (`experiment.html`) — urządzenia prowadzącego lub smartfony uczestników; przed każdą sesją z urządzenia usuwane są zdarzenia zapisane przez poprzednich uczestników;
- Przygotowanie kart pacjentów, wydrukowanych formularzy zał. nr 12–14, Kart przebiegu sesji, zegarów, identyfikatorów;
- Wygenerowanie listy randomizacyjnej przydzielającej uczestników do sekwencji S1–S4 (podrozdział 3.4.2).

**Faza 1: Wprowadzenie (15 minut)**
- Wyjaśnienie celu badania i uzyskanie pisemnej zgody uczestników;
- Krótka instrukcja dotycząca aplikacji TRIAGE MCI (5 minut) — standaryzowana prezentacja interfejsu obejmująca: (1) ekran startowy z polami nazwy zdarzenia i danych KAM, (2) kreator START z opcjonalnym oznaczeniem płci i wieku, (3) listę pacjentów z możliwością zmiany kategorii (retriage z potwierdzeniem), (4) moduł DYSPONOWANIE z dodawaniem szpitali (z pojemnością RED/YELLOW) i ZRM, przyciskiem zmiany szpitala oraz modalem GDM, (5) moduł RAPORT z przyciskiem ZAKOŃCZ ZDARZENIE oraz przyciskiem „Generuj dokumenty MZ — Zał. 12, 13, 14” (okno uzupełnienia danych i pobranie dokumentów). Instrukcja ograniczała się do opisu funkcji, bez wartościowania ani porównywania z metodą tradycyjną;
- Krótka instrukcja dotycząca formularzy papierowych (standaryzowana, o porównywalnym czasie trwania) — prezentacja wydrukowanych wzorów Tabeli Dyslokacji Poszkodowanych, Tabeli Szpitali i Raportu z przebiegu zdarzenia (zał. nr 12–14 Procedury MZ v2.3);
- Prowadzący informował uczestników, że w trakcie sesji będzie pełnił rolę Dyspozytora Medycznego (DM) / Głównego Dyspozytora Medycznego (GDM) i krótko opisywał protokół komunikacji KAM–DM (kiedy uczestnik powinien się spodziewać kontaktu ze strony DM i kiedy sam powinien inicjować komunikację);
- Wyjaśnienie zasad oceny i dokumentacji wyników.

**Faza 2: Sesja 1 (bez limitu czasu)**
Każdy uczestnik indywidualnie realizował uproszczony zakres zadań Kierującego Akcją Medyczną (KAM) zgodnie z Procedurą MZ v2.3, w interakcji z prowadzącym pełniącym rolę Dyspozytora Medycznego (DM). Model ten odpowiada początkowej fazie akcji, w której kierownik pierwszego zespołu na miejscu zdarzenia pełni funkcję KAM i sam prowadzi rozpoznanie, segregację oraz pierwszą dokumentację do czasu przybycia kolejnych sił [Ministerstwo Zdrowia, 2024; UWAGA: wskazać rozdział Procedury]. W dalszej fazie akcji zadania te są rozdzielane między kilka osób, czego badanie nie odtwarza (podrozdział 3.9). Sesja składała się z czterech podfaz:

**Podfaza A: Segregacja pierwotna.** Uczestnik samodzielnie przeprowadzał segregację 12 poszkodowanych (na kartach) algorytmem START. W sesji z aplikacją uczestnik najpierw wpisywał nazwę zdarzenia i swoje dane jako KAM na ekranie startowym, a przy każdym pacjencie oznaczał płeć (M/K/?), wiek oraz obrażenia na interaktywnym diagramie ciała (wybierając strefy anatomiczne i typy obrażeń). W sesji tradycyjnej uczestnik zaznaczał obrażenia na papierowym diagramie ciała i wpisywał opis tekstowy. Prowadzący (DM) nie inicjował kontaktu w tej podfazie. Czas mierzony od momentu otwarcia koperty z kartami.

**Podfaza B: Raport z rozpoznania wstępnego i przygotowanie danych.** Po zakończeniu segregacji uczestnik przekazywał prowadzącemu (DM) ustny raport z rozpoznania wstępnego: liczba poszkodowanych w poszczególnych grupach segregacyjnych. Prowadzący potwierdzał odbiór raportu i przekazywał informacje o zadysponowanych ZRM (4 zespoły) oraz szczegółowe dane o możliwościach szpitali, w tym pojemność wyrażoną liczbą miejsc dla grupy czerwonej i żółtej. W sesji tradycyjnej prowadzący podawał te dane słownie (wg standaryzowanej karty informacyjnej, identycznej dla wszystkich uczestników). W sesji z aplikacją prowadzący wysyłał na urządzenie uczestnika SMS z linkiem zawierającym zakodowane dane scenariuszowe (nazwy ZRM, szpitale z pojemnością RED/YELLOW), przygotowany wcześniej za pomocą strony dyspozytora (`/dyspozytor/`). Uczestnik tapał link, dane importowały się automatycznie do aplikacji — eliminując konieczność ręcznego wpisywania. Krok ten odzwierciedlał realistyczny przepływ informacji DM-W → KAM, w którym dane logistyczne przekazywane są kanałem komunikacyjnym (w praktyce: łączność radiowa; w eksperymencie: SMS). Krok importu **nie był mierzony** — stanowił stałą procedurę wejściową, analogiczną do zapoznania się z wydrukowaną kartą informacyjną w sesji tradycyjnej. Następnie prowadzący wydawał polecenie rozpoczęcia dyslokacji.

**Podfaza C: Dyslokacja (dwie tury).** Dyslokacja przebiegała w dwóch turach, odzwierciedlających realistyczny cykl dysponowania ZRM. W Turze 1 uczestnik dysponował poszkodowanych przy użyciu 4 dostępnych zespołów ZRM (priorytetyzując grupę czerwoną). W sesji z aplikacją przy pierwszym wejściu w moduł DYSPONOWANIE wyświetlało się okno modalne z polem na imię i nazwisko Głównego Dyspozytora Medycznego (GDM) — uczestnik mógł je wypełnić lub pominąć. Aplikacja dynamicznie wyświetlała informacje o zajętości szpitali i ostrzeżenia „BRAK MIEJSC" w przypadku przekroczenia zadeklarowanej pojemności (ostrzeżenia informacyjne — wybór szpitala pozostawał zawsze możliwy). Po wyczerpaniu ZRM prowadzący (DM) odczytywał standaryzowany komunikat o powrocie wszystkich 4 zespołów (ZRM P-01, ZRM P-02, ZRM S-01, LZRM), po czym w Turze 2 uczestnik dysponował pozostałych poszkodowanych z grupy żółtej — wybierając spośród 4 dostępnych ZRM. W sesji z aplikacją dostępny był przycisk zmiany szpitala docelowego w trakcie transportu, z rejestracją historii zmian. Metodą tradycyjną: wypełnianie Tabeli Dyslokacji. Z aplikacją: moduł DYSPONOWANIE. Prowadzący (DM) był dostępny do udzielania odpowiedzi na pytania logistyczne (wg standaryzowanej biblioteki odpowiedzi). Komunikat o powrocie ZRM był odczytywany natychmiast (bez symulacji czasu przejazdu), standaryzowany i identyczny dla każdego uczestnika.

W obu metodach uczestnik przekazywał DM ustnie każdą decyzję dyslokacyjną (numer poszkodowanego, kategoria, ZRM, szpital docelowy), tak jak w realnej akcji KAM uzgadnia dyslokację z DM-W drogą radiową. DM powtarzał i potwierdzał każdą decyzję, a obserwator zapisywał ją na **Karcie przebiegu sesji** (protokół referencyjny). Przed rozpoczęciem dyslokacji obserwator odnotowywał również kategorię segregacyjną nadaną każdej karcie pacjenta (oznaczenie na karcie — odpowiednik opaski segregacyjnej). Karta przebiegu sesji stanowi niezależny od dokumentacji uczestnika zapis rzeczywistego przebiegu akcji i jest podstawą oceny poprawności dokumentacji (H3, podrozdział 3.4.6).

**Podfaza D: Dokumentacja zdarzenia.** Na polecenie prowadzącego (DM) uczestnik kompletował dokumentację zdarzenia odpowiadającą zał. nr 12–14 Procedury MZ v2.3. Metodą tradycyjną: uzupełnienie Tabeli Dyslokacji Poszkodowanych (zał. 12) i Tabeli Szpitali (zał. 13) oraz wypełnienie wydrukowanego formularza Raportu z przebiegu zdarzenia (zał. 14). Z aplikacją: przejście do modułu RAPORT, kliknięcie ZAKOŃCZ ZDARZENIE (rejestracja godziny zakończenia akcji), a następnie „Generuj dokumenty MZ — Zał. 12, 13, 14”, uzupełnienie danych niedostępnych w aplikacji (m.in. dysponent, typy ZRM, rola KAM, autor raportu) i pobranie dokumentów. Dane potrzebne do wypełnienia pól ręcznych (np. nazwa dyspozytorni, typy ZRM) były w obu metodach dostępne na identycznej karcie informacyjnej. Pola, dla których scenariusz nie dostarcza danych (np. numery telefonów i obłożenie oddziałów szpitalnych), były w obu metodach wyłączone z oceny.

Metoda realizacji zależała od przypisanej sekwencji: tradycyjnie (papierowe formularze zał. 12–14) lub z aplikacją TRIAGE MCI.

Czas sesji mierzono w podziale na podfazy (A, C1, C2, D) za pomocą timera z funkcją międzyczasów, co umożliwiało analizę, w której fazie metoda cyfrowa lub papierowa wykazuje przewagę. Wymiany DM (podfaza B, komunikat o powrocie ZRM) nie wchodziły do t_suma, ponieważ ich treść i długość były identyczne w obu metodach (skrypt DM). Krok B.5 (import danych z SMS do aplikacji) występuje tylko w sesji z aplikacją, dlatego mierzono go osobnym stoperem jako t_B5 i raportowano w analizie wrażliwości (t_suma + t_B5), aby wykazać, że wyłączenie tego kroku nie zmienia wniosku dla H1. Odpowiednikiem importu w sesji tradycyjnej jest wręczenie wydrukowanej Karty informacyjnej szpitali; oba sposoby przekazania danych są uproszczeniem względem realnej łączności radiowej (podrozdział 3.9).

Zakres zadań w podfazie A był w obu metodach taki sam: uczestnik oznaczał obrażenia na diagramie ciała (interaktywnym lub papierowym) oraz płeć i wiek. Elementy te wykraczają poza minimum wymagane przez Procedurę MZ v2.3, ale ponieważ występują w obu metodach, nie zaburzają porównania; wydłużają natomiast t_A, co uwzględniono przy interpretacji czasów faz.

**Faza 3: Przerwa (15 minut)**
Czas na odpoczynek i neutralizację efektu zmęczenia.

**Faza 4: Sesja 2 (bez limitu czasu)**
Analogicznie do sesji 1, ale z drugim scenariuszem i drugą metodą (zgodnie z przypisaną sekwencją).

**Faza 5: Kwestionariusz (10 minut)**
Po zakończeniu obu sesji każdy uczestnik wypełniał kwestionariusz obejmujący:
- skalę SUS (System Usability Scale) dla aplikacji TRIAGE MCI;
- pytania o preferencje (którą metodę wybrałby na realnym zdarzeniu i dlaczego);
- dane demograficzne i zawodowe.

### 3.4.5. Zmienne badawcze

**Zmienna niezależna:**
Metoda segregacji (dwa poziomy: tradycyjna vs. aplikacja TRIAGE MCI).

**Zmienne zależne:**

| Zmienna | Typ | Jednostka/Skala | Sposób pomiaru |
|---------|-----|-----------------|----------------|
| t_A — czas segregacji | Ilościowa ciągła | Sekundy | Stoper [A] + logger eksperymentalny*: od otwarcia koperty do deklaracji zakończenia segregacji |
| t_C1 — czas dyslokacji Tura 1 | Ilościowa ciągła | Sekundy | Stoper [C1] + logger*: od polecenia dyslokacji (B.6) do zadysponowania 4 poszkodowanych |
| t_C2 — czas dyslokacji Tura 2 | Ilościowa ciągła | Sekundy | Stoper [C2] + logger*: od komunikatu DM o powrocie ZRM do deklaracji zakończenia dyslokacji |
| t_D — czas dokumentacji | Ilościowa ciągła | Sekundy | Stoper [D] + logger*: od polecenia DM do deklaracji ukończenia dokumentacji (zał. 12–14) |
| **t_suma — czas łączny (miara główna H1)** | Ilościowa ciągła | Sekundy | t_A + t_C1 + t_C2 + t_D (wymiany DM wyłączone — identyczne w obu metodach) |
| t_B5 — czas importu danych z SMS | Ilościowa ciągła | Sekundy | Stoper [B5]: od wysłania SMS do potwierdzenia importu (tylko sesja z aplikacją; analiza wrażliwości t_suma + t_B5) |
| t_pacjent — czas per pacjent | Ilościowa ciągła | Sekundy | Logger*: od rozpoczęcia kreatora START do potwierdzenia pacjenta (dostępne wyłącznie w sesji z aplikacją) |
| Trafność klasyfikacji | Ilościowa dyskretna | Odsetek (0-100%) | Zgodność z kluczem: liczba prawidłowych / 12 × 100% |
| Ścieżka decyzyjna | Jakościowa | Sekwencja kroków | Logger*: pełna sekwencja odpowiedzi TAK/NIE w kreatorze START per pacjent (dostępne wyłącznie w sesji z aplikacją) |
| **WPD — poprawność dokumentacji (miara główna H3)** | Ilościowa | Odsetek (0-100%) | Audyt dokumentacji względem Karty przebiegu sesji (podrozdział 3.4.6) |
| Kompletność dokumentacji (miara uzupełniająca H3) | Ilościowa dyskretna | Punkty (0-10) | Standaryzowana lista kontrolna Raportu z przebiegu zdarzenia [zał. 14] |
| Jakość dyslokacji | Ilościowa dyskretna | Punkty (0-12) | Kompletność (0-6 pkt) + zgodność z pojemnością szpitali (0-6 pkt) |
| Ocena użyteczności (SUS) | Ilościowa ciągła | Punkty (0-100) | Kwestionariusz SUS |
| Preferencja metody | Jakościowa nominalna | Tradycyjna / Cyfrowa | Pytanie zamknięte |

**Zmienne kontrolowane:**
- Kolejność metod i kolejność scenariuszy (randomizacja do czterech sekwencji, podrozdział 3.4.2);
- Trudność scenariuszy (identyczny rozkład kategorii, walidacja przez ekspertów, zrównoważenie scenariusza względem metody i okresu);
- Czas instruktażu (standaryzowany, 5 minut);
- Warunki przeprowadzenia (to samo pomieszczenie, te same warunki dla wszystkich uczestników).

**Zmienne zakłócające potencjalne:**
- Doświadczenie zawodowe (staż pracy, liczba zdarzeń masowych);
- Biegłość w obsłudze smartfona;
- Poziom znajomości algorytmu START przed badaniem.

Zmienne zakłócające kontrolowano poprzez: (a) schemat crossover (każdy uczestnik jest swoją własną kontrolą), (b) rejestrację zmiennych demograficznych i zawodowych umożliwiającą analizę podgrup, (c) randomizację kolejności metod i scenariuszy.

*\*Logger eksperymentalny:* W sesjach z aplikacją wykorzystano wbudowany tryb eksperymentalny (`experiment.html`) — osobną wersję aplikacji z loggerem rejestrującym każdą akcję uczestnika ze znacznikiem czasowym o precyzji milisekundowej (Unix timestamp). Logger rejestruje m.in.: rozpoczęcie kreatora START, każdą odpowiedź TAK/NIE z identyfikatorem kroku algorytmu, wynik triażu, potwierdzenie pacjenta (z kategorią, płcią, wiekiem, ścieżką decyzyjną), przejścia między zakładkami, wysyłkę transportu, dostarczenie pacjenta, zamknięcie zdarzenia, otwarcie okna dokumentów MZ i pobranie dokumentów. Po zakończeniu sesji dane eksportowane są jako plik JSON zawierający: metadane (identyfikator uczestnika, scenariusz, czas), pełny chronologiczny log akcji oraz snapshot końcowego stanu aplikacji (pacjenci, transporty, zespoły, szpitale). Logger działa w tle i nie wpływa na interfejs ani przepływ pracy uczestnika (jedynym widocznym elementem jest mały wskaźnik REC w rogu ekranu). Tryb eksperymentalny aktywowany jest przez prowadzącego przed rozpoczęciem sesji. Dane z loggera stanowią uzupełnienie pomiarów stoperem — umożliwiają precyzyjną analizę czasu per pacjent (t_pacjent) oraz rekonstrukcję pełnej ścieżki decyzyjnej, co nie jest dostępne w sesji tradycyjnej. Stoper pozostaje podstawowym narzędziem pomiarowym dla porównywalności między metodami, a logger dostarcza dodatkowych danych analitycznych wyłącznie dla sesji z aplikacją.

### 3.4.6. Ocena dokumentacji zdarzenia: poprawność (WPD) i kompletność

Dokumentację zdarzenia oceniano w dwóch wymiarach. Miarą główną dla H3 jest **poprawność danych**, a miarą uzupełniającą — **kompletność**. Takie rozwiązanie przyjęto, ponieważ kompletność dokumentów generowanych przez aplikację jest w dużej mierze zapewniona konstrukcyjnie (większość pól wypełniana jest automatycznie), więc porównanie samej kompletności faworyzowałoby aplikację niezależnie od pracy uczestnika. Poprawność danych zależy natomiast od tego, czy uczestnik rzetelnie odnotował decyzje, które faktycznie podjął.

**A. Wskaźnik Poprawności Dokumentacji (WPD) — miara główna H3**

Punktem odniesienia jest Karta przebiegu sesji prowadzona przez obserwatora (podrozdział 3.4.4): kategoria nadana każdej karcie pacjenta oraz każda decyzja dyslokacyjna przekazana DM (ZRM, szpital docelowy), a także fakty scenariuszowe (liczba poszkodowanych, nazwy i liczba ZRM, pojemność szpitali). Oceniający porównywał z nią dokumentację uczestnika (zał. 12–14) według listy elementów audytu. Każdy element oceniano binarnie (1 — dane zgodne z Kartą przebiegu sesji, 0 — dane błędne, sprzeczne lub brakujące):

*Poziom poszkodowanego (dla każdego z 12 poszkodowanych):*
1. Poszkodowany ujęty w Tabeli Dyslokacji (zał. 12) dokładnie jeden raz.
2. Kategoria segregacyjna w dokumentacji zgodna z kategorią nadaną na karcie.
3. ZRM w dokumentacji zgodny z decyzją przekazaną DM (dla poszkodowanych zadysponowanych) lub poprawne oznaczenie „pozostaje na miejscu” (dla pozostałych).
4. Szpital docelowy w dokumentacji zgodny z decyzją przekazaną DM (dla poszkodowanych zadysponowanych) lub jego brak (dla pozostałych).

*Poziom zdarzenia:*
5. Liczba poszkodowanych ogółem w Raporcie (zał. 14) zgodna z faktyczną.
6. Liczebności grup segregacyjnych w Raporcie zgodne z Tabelą Dyslokacji (spójność wewnętrzna, 4 elementy — po jednym na grupę).
7. Liczba poszkodowanych przyjętych przez każdy szpital w Tabeli Szpitali (zał. 13) zgodna z Tabelą Dyslokacji (po jednym elemencie na szpital).
8. Liczba i oznaczenia ZRM w Raporcie zgodne z faktycznie użytymi.
9. Godzina rozpoczęcia i zakończenia akcji zgodne z arkuszem czasów prowadzącego (tolerancja ±2 min; 2 elementy).

WPD = liczba elementów ocenionych jako zgodne / liczba wszystkich elementów audytu × 100%. Elementy 1–4 dają 48 punktów audytu, elementy 5–9 — od 8 do kilkunastu (zależnie od liczby szpitali w scenariuszu); dokładna liczba elementów jest stała dla danego scenariusza i identyczna dla obu metod.

Ze względu na to, że część elementów (zwłaszcza spójność wewnętrzna: elementy 6–7) jest w aplikacji spełniona automatycznie, w analizie drugorzędowej obliczono osobno **WPD-ręczny**, obejmujący wyłącznie elementy, które w obu metodach wymagają działania uczestnika (elementy 2–4: czy uczestnik odnotował w narzędziu tę samą decyzję, którą przekazał DM). Porównanie WPD-ręcznego pozwala ocenić, czy przewaga jednej z metod wynika z pracy uczestnika, czy wyłącznie z automatyzacji.

Oceny dokonywało dwóch niezależnych oceniających; zgodność między oceniającymi raportowano współczynnikiem kappa Cohena (dla elementów binarnych) oraz ICC (dla wyniku WPD). Rozbieżności rozstrzygano przez konsensus.

**B. Kompletność dokumentacji — miara uzupełniająca**

Kompletność oceniano za pomocą standaryzowanej listy kontrolnej opartej na wymaganiach **Raportu z przebiegu zdarzenia** zdefiniowanego w *Procedurze postępowania na wypadek wystąpienia zdarzenia z dużą liczbą poszkodowanych* [Ministerstwo Zdrowia, 2024, zał. nr 14]. Lista obejmuje 10 elementów odpowiadających obowiązkowym składnikom raportu, z których każdy oceniano binarnie (0 — brak, 1 — obecny):

1. Oznaczenie dyspozytorni medycznej / identyfikacja zdarzenia
2. Data i godzina rozpoczęcia akcji ratowniczej
3. Data i godzina zakończenia akcji ratowniczej
4. Dane kierującego akcją medyczną (KAM)
5. Liczba, rodzaj i oznaczenie ZRM biorących udział w akcji
6. Zestawienie liczby poszkodowanych z podziałem na grupy segregacyjne (czerwona, żółta, zielona, czarna)
7. Zestawienie danych poszkodowanych (numer, kategoria, obrażenia)
8. Przypisanie ZRM do poszkodowanych (dyslokacja)
9. Zestawienie szpitali docelowych z przypisanymi poszkodowanymi
10. Dane osoby sporządzającej raport / czas sporządzenia

Maksymalny wynik: 10 punktów. Lista została opracowana bezpośrednio na podstawie wymagań zał. nr 14 Procedury MZ v2.3, co zapewnia zgodność mierzonej kompletności z obowiązującym standardem regulacyjnym. Autor zakłada, że w sesjach z aplikacją wynik kompletności będzie bliski maksimum (efekt sufitowy), dlatego kompletność traktowana jest jako opis praktycznej przewagi narzędzia, a nie jako test niepewnej hipotezy.

### 3.4.7. Kwestionariusz SUS (System Usability Scale)

Do oceny użyteczności aplikacji TRIAGE MCI zastosowano kwestionariusz SUS (*System Usability Scale*) opracowany przez Brooke'a [1996]. SUS jest jednym z najszerzej stosowanych standaryzowanych narzędzi oceny użyteczności systemów informatycznych, o dobrze udokumentowanej rzetelności i trafności [Bangor i in., 2008; Lewis i Sauro, 2018].

Kwestionariusz składa się z 10 stwierdzeń ocenianych na pięciostopniowej skali Likerta (1 — zdecydowanie się nie zgadzam, 5 — zdecydowanie się zgadzam). Stwierdzenia naprzemiennie sformułowane są pozytywnie i negatywnie, co zapobiega tendencji do automatycznego zaznaczania skrajnych odpowiedzi.

Wynik SUS mieści się w zakresie 0-100 punktów i interpretowany jest następująco [Bangor i in., 2008; Lewis i Sauro, 2018]:
- poniżej 50: niska użyteczność (nieakceptowalna);
- 50-68: marginalna użyteczność (poniżej średniej);
- 68-80: dobra użyteczność (powyżej średniej, która w bazach porównawczych wynosi ok. 68 punktów);
- powyżej 80: wysoka użyteczność (górne ok. 10% wyników).

Na potrzeby badania kwestionariusz SUS przetłumaczono na język polski, zachowując oryginalną strukturę 10 stwierdzeń.

### 3.4.8. Adaptacja Kart ocen z Procedury MZ v2.3

Jako dodatkowe narzędzie ewaluacyjne zastosowano adaptację **Kart ocen** zdefiniowanych w Procedurze postępowania na wypadek wystąpienia zdarzenia z dużą liczbą poszkodowanych [Ministerstwo Zdrowia, 2024, zał. nr 15-26]. W oryginale Karty ocen stanowią ustrukturyzowany formularz wypełniany przez uczestników akcji ratowniczej po jej zakończeniu, służący identyfikacji obszarów wymagających poprawy.

Na potrzeby niniejszego badania zaadaptowano format Kart ocen, stosując oryginalną trzystopniową skalę:

| Ocena | Znaczenie |
|-------|-----------|
| **Prawidłowa** | Zadanie zrealizowane poprawnie, bez istotnych uchybień |
| **Nieoptymalna** | Zadanie zrealizowane, ale z uchybieniami wpływającymi na efektywność |
| **Wymaga poprawy** | Zadanie zrealizowane z istotnymi brakami lub niezrealizowane |

Ocenie podlegały trzy obszary, odpowiadające wymiarom ocenianym w oryginalnych Kartach ocen:

1. **Przepływ informacji** — czy dane o poszkodowanych (kategoria, numer, obrażenia) były rejestrowane w sposób umożliwiający szybki dostęp i odczyt?
2. **Podejmowanie decyzji** — czy klasyfikacja segregacyjna i dyslokacja poszkodowanych były realizowane w sposób systematyczny i zgodny z algorytmem START?
3. **Dokumentacja i raportowanie** — czy raport końcowy zawierał elementy wymagane przez Raport GDM [zał. nr 14] i był sporządzony w sposób czytelny?

Oceny dokonywał obserwator (autor badania lub wyznaczony asystent) na podstawie obserwacji przebiegu sesji eksperymentalnej oraz analizy wytworzonej dokumentacji (tradycyjnej lub cyfrowej). Każdy uczestnik otrzymywał odrębną ocenę dla sesji tradycyjnej i sesji z aplikacją, co umożliwiało porównanie jakości realizacji zadań KAM między obiema metodami w ramach schematu crossover.

Zastosowanie adaptacji oficjalnego narzędzia ewaluacyjnego z Procedury MZ v2.3 wzmacnia ekologiczną trafność badania — uczestnik jest oceniany według kryteriów, które obowiązują w realnej praktyce ratowniczej.

### 3.4.9. Rola Dyspozytora Medycznego (DM) w eksperymencie

W celu zwiększenia ekologicznej trafności badania i odwzorowania realistycznego przepływu informacji zdefiniowanego w Procedurze MZ v2.3, prowadzący eksperyment pełnił jednocześnie rolę Dyspozytora Medycznego (DM) — uproszczoną, łączącą funkcje DM-W i GDM.

**Uzasadnienie wprowadzenia roli DM:**
W warunkach realnego zdarzenia masowego KAM nie działa w izolacji — prowadzi ciągłą wymianę informacji z DM-W, przekazując raporty z rozpoznania i segregacji, odbierając informacje o zadysponowanych ZRM i możliwościach szpitali, wspólnie planując dyslokację poszkodowanych [Ministerstwo Zdrowia, 2024, rozdziały 8 i 13]. Eksperyment bez tego elementu testowałby jedynie umiejętność wypełniania formularzy, a nie realizację zadań KAM w kontekście procedury.

**Poziom wierności symulacji:**
Przyjęto umiarkowany poziom wierności (*moderate fidelity*): DM uczestniczył w ustrukturyzowanej wymianie informacji na granicach faz (po segregacji, przed dyslokacją, przed raportem), ale nie symulował ciągłej korespondencji radiowej ani wielostronnnej koordynacji. Takie podejście zapewnia realizm w kluczowych momentach decyzyjnych bez wprowadzania niekontrolowanej zmienności.

**Standaryzacja roli DM:**
Wszystkie wypowiedzi DM były skryptowane — prowadzący odczytywał standaryzowane komunikaty z protokołu eksperymentu. Dla pytań uczestników spoza skryptu opracowano bibliotekę standaryzowanych odpowiedzi. DM nigdy nie udzielał wskazówek dotyczących klasyfikacji segregacyjnej ani dyslokacji — jedynie przekazywał informacje i potwierdzał odbiór raportów. Identyczność komunikatów DM we wszystkich sesjach (niezależnie od metody i scenariusza) zapewniała, że rola DM stanowiła kontrolowaną stałą, a nie zmienną.

## 3.5. Część II — Ankieta internetowa

### 3.5.1. Cel i charakter ankiety

Ankieta stanowiła komplementarne źródło danych, rozszerzające zakres badania poza grupę eksperymentalną. O ile eksperyment crossover dostarczał obiektywnych danych pomiarowych na temat efektywności aplikacji, ankieta miała na celu zbadanie szerszego kontekstu: postaw, doświadczeń i barier związanych z cyfryzacją segregacji medycznej wśród polskich ratowników.

Ankieta miała charakter badania przekrojowego (*cross-sectional*) — dane zbierano jednorazowo, uzyskując migawkowy obraz badanego zjawiska w określonym punkcie czasowym.

Ankieta łączy się z eksperymentem przez sekcję E, poświęconą Procedurze MZ v2.3 i papierowym dokumentom zdarzenia (zał. nr 12–14). Eksperyment sprawdza, czy aplikacja zmienia czas i poprawność tej dokumentacji w warunkach kontrolowanych, a ankieta pokazuje, jak te same dokumenty wyglądają w praktyce: kto je prowadzi, czy ratownicy je znają i co sprawia im trudność. Dla ankiety sformułowano a priori dwie hipotezy (H5 i H6, podrozdział 1.3), a pozostałe analizy mają charakter opisowy i eksploracyjny.

Ankietę rozpowszechniano przez internet, z wykorzystaniem doboru celowego i metody kuli śnieżnej (podrozdział 3.5.2). Próba nie jest reprezentatywna dla populacji ratowników medycznych w Polsce, dlatego wyniki opisują badaną grupę respondentów i nie są uogólniane na całą populację.

### 3.5.2. Populacja i próba

**Populacja docelowa:** Ratownicy medyczni zatrudnieni w systemie Państwowego Ratownictwa Medycznego w Polsce oraz studenci ratownictwa medycznego na studiach licencjackich i magisterskich.

**Metoda doboru próby:** Dobór celowy z elementami kuli śnieżnej (*snowball sampling*). Ankietę dystrybuowano poprzez:
- zamknięte grupy ratowników medycznych w mediach społecznościowych (Facebook);
- fora branżowe i grupy dyskusyjne;
- kontakty zawodowe autora w środowisku ratowniczym;
- prośby o dalsze udostępnianie (efekt kuli śnieżnej).

**Planowana wielkość próby:** Minimum 100 respondentów, cel optymalny 200+. Wielkość próby ustalono na podstawie analizy mocy testu [Cohen, 1992; Faul i in., 2007]. Dla testu chi-kwadrat w tabeli 2×2, przy średnim rozmiarze efektu w=0,3, α=0,05 i mocy 0,80, potrzeba n≈88. Dla H5 (test U Manna-Whitneya, średni efekt d=0,5, α=0,05, moc 0,80) potrzeba ok. 67 osób w każdej z porównywanych grup, czyli przy nierównych grupach łącznie zwykle 150–200 respondentów. [UWAGA: potwierdzić w G*Power po pilotażu, gdy znany będzie odsetek osób, które wypełniały formularze.]

**Kryteria włączenia:**
- posiadanie kwalifikacji ratownika medycznego (dyplom licencjata lub magistra ratownictwa medycznego) LUB status studenta ratownictwa medycznego (co najmniej II rok studiów);
- wyrażenie zgody na udział przez rozpoczęcie wypełniania ankiety.

### 3.5.3. Narzędzie badawcze — kwestionariusz ankiety

Ankieta została opracowana przez autora na potrzeby niniejszego badania. Kwestionariusz składał się z następujących sekcji:

**Sekcja A: Dane demograficzne i zawodowe (7 pytań)**
1. Wiek (przedziały: 20-25, 26-30, 31-35, 36-40, 41-45, powyżej 45 lat)
2. Płeć (kobieta, mężczyzna, nie chcę podawać)
3. Wykształcenie (licencjat ratownictwa medycznego, magister ratownictwa medycznego, inne — jakie?)
4. Status zawodowy (student ratownictwa, czynny ratownik medyczny, oba, inny)
5. Staż pracy w ratownictwie medycznym (brak, poniżej 1 roku, 1-3 lata, 4-7 lat, 8-15 lat, powyżej 15 lat)
6. Miejsce pracy (zespół podstawowy „P", zespół specjalistyczny „S", SOR/IP, LPR, inne, nie dotyczy)
7. Wielkość miejscowości pracy (do 10 tys., 10-50 tys., 50-100 tys., 100-500 tys., powyżej 500 tys.)

**Sekcja B: Doświadczenie ze zdarzeniami masowymi (5 pytań)**
8. Czy uczestniczył/a Pan/Pani w szkoleniu z zakresu segregacji medycznej w zdarzeniach masowych? (Tak / Nie)
9. Jaki system segregacji był omawiany na szkoleniu? (START, JumpSTART, SALT, Sieve/Sort, inny, nie pamiętam) — możliwość wielokrotnego wyboru
10. Czy uczestniczył/a Pan/Pani w realnym zdarzeniu masowym (>5 poszkodowanych)? (Tak — ile razy? / Nie)
11. Czy uczestniczył/a Pan/Pani w ćwiczeniach/symulacjach zdarzenia masowego? (Tak — ile razy? / Nie)
12. Jak ocenia Pan/Pani swoje przygotowanie do działania w zdarzeniu masowym? (skala Likerta 1-5: 1 — zdecydowanie nieprzygotowany, 5 — w pełni przygotowany)

**Sekcja C: Stosunek do narzędzi cyfrowych (5 pytań)**
13. Czy korzysta Pan/Pani z aplikacji medycznych w pracy zawodowej? (Tak — regularnie / Tak — sporadycznie / Nie)
14. Czy słyszał/a Pan/Pani o aplikacjach mobilnych do segregacji medycznej w zdarzeniach masowych? (Tak / Nie)
15. Jak ocenia Pan/Pani przydatność aplikacji mobilnej wspierającej segregację START w zdarzeniu masowym? (skala Likerta 1-5: 1 — zdecydowanie nieprzydatna, 5 — zdecydowanie przydatna)
16. Czy chciałby/chciałaby Pan/Pani korzystać z takiej aplikacji na realnym zdarzeniu? (Zdecydowanie tak / Raczej tak / Trudno powiedzieć / Raczej nie / Zdecydowanie nie)
17. Jakie wymagania powinna spełniać taka aplikacja, aby była przydatna w praktyce? (pytanie otwarte)

**Sekcja D: Bariery i obawy (3 pytania)**
18. Jakie dostrzega Pan/Pani przeszkody w stosowaniu aplikacji mobilnych podczas zdarzeń masowych? (wielokrotny wybór):
    - Ryzyko awarii/rozładowania telefonu
    - Trudności z obsługą w rękawiczkach
    - Brak czasu na obsługę aplikacji
    - Problemy z łącznością/internetem
    - Brak zaufania do technologii w sytuacjach krytycznych
    - Brak oficjalnego zatwierdzenia/rekomendacji
    - Przyzwyczajenie do metod tradycyjnych
    - Obawy dotyczące ochrony danych pacjentów
    - Brak szkoleń z obsługi takich narzędzi
    - Inne (jakie?)
19. Które z powyższych barier uważa Pan/Pani za najpoważniejszą? (jedna odpowiedź)
20. Co mogłoby przekonać Pana/Panią do stosowania takiej aplikacji? (wielokrotny wybór):
    - Oficjalna rekomendacja Konsultanta Krajowego lub KG PSP
    - Szkolenie z obsługi aplikacji
    - Możliwość pracy offline
    - Pozytywne wyniki badań naukowych
    - Rekomendacja kolegów z zespołu
    - Przetestowanie aplikacji na ćwiczeniach
    - Certyfikacja jako wyrób medyczny
    - Nic — nie chcę korzystać z takich narzędzi
    - Inne (jakie?)

**Sekcja E: Procedura MZ v2.3 i dokumentacja papierowa (6 pytań)**
21. Czy zna Pan/Pani aktualną *Procedurę postępowania na wypadek wystąpienia zdarzenia z dużą liczbą poszkodowanych* (MZ v2.3, 2024)? (Tak, znam ją dobrze / Słyszałem/am o niej, ale nie znam szczegółów / Nie znam)
22. Czy wypełniał/a Pan/Pani Tabelę Dyslokacji Poszkodowanych (zał. nr 12), Tabelę Szpitali (zał. nr 13) i Raport z przebiegu zdarzenia (zał. nr 14)? (siatka: dla każdego dokumentu — Tak, podczas realnego zdarzenia / Tak, tylko na szkoleniu lub ćwiczeniach / Nie, nigdy)
23. Kto w Pana/Pani rejonie operacyjnym najczęściej prowadzi Tabelę Dyslokacji Poszkodowanych podczas zdarzenia masowego lub ćwiczeń? (KAM osobiście / członek zespołu wyznaczony przez KAM / Dyspozytor Medyczny / inna osoba / nie wiem)
24. Jak ocenia Pan/Pani praktyczność papierowych dokumentów z Procedury MZ (zał. nr 12–14) w warunkach zdarzenia masowego? (skala Likerta 1-5: 1 — zdecydowanie niepraktyczne, 5 — w pełni praktyczne)
25. Co sprawia lub mogłoby sprawiać największą trudność przy prowadzeniu papierowej dokumentacji zdarzenia masowego? (wielokrotny wybór):
    - Brak czasu na wypełnianie formularzy w trakcie akcji
    - Przepisywanie tych samych danych do kilku dokumentów
    - Niezgodność liczby poszkodowanych między dokumentami
    - Nieczytelne lub niekompletne zapisy
    - Brak formularzy na miejscu zdarzenia
    - Warunki atmosferyczne (deszcz, wiatr, ciemność)
    - Uzgadnianie danych z Dyspozytorem Medycznym
    - Śledzenie wolnych miejsc w wielu szpitalach
    - Inne (jakie?)
26. Jak ocenia Pan/Pani przydatność aplikacji, która z danych zebranych podczas segregacji i dyslokacji automatycznie tworzy zał. nr 12–14? (skala Likerta 1-5: 1 — zdecydowanie nieprzydatna, 5 — zdecydowanie przydatna)

Pytanie 23 dostarcza także informacji kontekstowej dla eksperymentu: pokazuje, czy w praktyce dokumentację prowadzi KAM osobiście, czy inna osoba (por. ograniczenia w podrozdziale 3.9).

Łączna liczba pytań: 26. Szacowany czas wypełniania: 10-12 minut.

### 3.5.4. Pilotaż ankiety

Przed właściwym badaniem przeprowadzono pilotaż kwestionariusza na grupie 5-10 osób (ratownicy medyczni niezaangażowani w badanie główne) w celu:
- weryfikacji zrozumiałości pytań;
- oceny czasu wypełniania;
- identyfikacji błędów technicznych formularza elektronicznego;
- zbierania uwag o brakujących opcjach odpowiedzi.

Na podstawie wyników pilotażu wprowadzono ewentualne korekty w treści i kolejności pytań.

### 3.5.5. Platforma i dystrybucja

Ankietę przygotowano w formie elektronicznej za pomocą narzędzia Google Forms (bezpłatne, RODO-kompatybilne przy odpowiedniej konfiguracji). Formularz skonfigurowano tak, aby:
- nie zbierał adresów e-mail (anonimowość);
- wymagał odpowiedzi na pytania kluczowe (pola obowiązkowe);
- uniemożliwiał wielokrotne wypełnienie z tego samego urządzenia;
- zawierał klauzulę informacyjną o przetwarzaniu danych na pierwszej stronie.

Okres zbierania odpowiedzi zaplanowano na 4-6 tygodni.

## 3.6. Opis narzędzia badawczego — aplikacja TRIAGE MCI

### 3.6.1. Charakterystyka techniczna

Aplikacja TRIAGE MCI jest progresywną aplikacją internetową (PWA — *Progressive Web App*) opracowaną przez autora niniejszej pracy. Główne cechy techniczne:

- **Technologia:** HTML5, CSS3, JavaScript (Vanilla JS) — jednoplikowa aplikacja;
- **Instalacja:** Możliwość instalacji na ekranie głównym smartfona (Android, iOS) lub komputera (Windows, macOS) bez konieczności pobierania ze sklepu z aplikacjami;
- **Praca offline:** Pełna funkcjonalność bez dostępu do internetu dzięki mechanizmowi Service Worker;
- **Przechowywanie danych:** Lokalnie na urządzeniu użytkownika (localStorage), bez transmisji na zewnętrzne serwery. Każde zdarzenie zapisywane jest automatycznie jako osobna sesja, a ekran startowy zawiera listę zapisanych zdarzeń z możliwością wznowienia lub usunięcia (od v2.6.0). Tryb eksperymentalny przechowuje swoje sesje oddzielnie od wersji produkcyjnej;
- **Wielojęzyczność:** Interfejs dostępny w 7 językach (polski, angielski, włoski, francuski, niemiecki, czeski, portugalski);
- **Strona dyspozytora:** Osobna strona (`/dyspozytor/`) umożliwiająca operatorowi centrali przygotowanie i wysyłkę danych scenariuszowych (ZRM, szpitale z pojemnością) do urządzenia KAM w terenie za pomocą linku SMS zakodowanego w Base64 (kompatybilnego z GSM-7);
- **Instalacja offline:** Oprócz standardowej instalacji PWA z przeglądarki, dostępny jest przenośny serwer HTTP (`triage-server.exe`, napisany w Go), umożliwiający instalację aplikacji na urządzeniach bez dostępu do internetu;
- **Instrukcja obsługi:** Wbudowana strona instrukcji (`/instrukcja/`) dostępna z panelu informacyjnego, zawierająca pełny podręcznik użytkownika w 7 językach;
- **Tryb eksperymentalny:** Osobna wersja aplikacji (`experiment.html`) z wbudowanym loggerem akcji rejestrującym każdą czynność uczestnika ze znacznikiem czasowym o precyzji milisekundowej — szczegółowy opis w sekcji 3.4.5;
- **Licencja:** Otwarte oprogramowanie (GPLv3), bezpłatne;
- **Wersja użyta w badaniu:** v2.6.0 (wersja zamrożona na cały okres zbierania danych — wszyscy uczestnicy pracowali na identycznej wersji aplikacji i trybu eksperymentalnego).

### 3.6.2. Funkcjonalność i odpowiedniość z Procedurą MZ v2.3

Aplikacja realizuje trzy główne funkcje, z których każda odpowiada konkretnemu narzędziu dokumentacyjnemu zdefiniowanemu w obowiązującej *Procedurze postępowania na wypadek wystąpienia zdarzenia z dużą liczbą poszkodowanych* [Ministerstwo Zdrowia, 2024]:

**Moduł segregacji (SEGREGACJA)** — odpowiednik: **Tabela Dyslokacji Poszkodowanych** [zał. nr 12]
Interaktywny kreator prowadzący użytkownika krok po kroku przez algorytm START. Na każdym etapie wyświetlane jest pytanie kliniczne z podpowiedzią. Użytkownik odpowiada TAK/NIE, a aplikacja automatycznie klasyfikuje pacjenta do odpowiedniej kategorii (T1-T4). Każdy pacjent otrzymuje automatyczny numer indywidualny (P-001, P-002...), analogicznie do numeracji w Tabeli Dyslokacji. Po zakończeniu segregacji możliwe jest dodanie notatek o obrażeniach, opcjonalne oznaczenie płci (M/K/?) i wieku (stepper ±1/±5) oraz ręczna korekta kategorii (override). Ścieżka decyzyjna jest automatycznie rejestrowana. Podział pacjentów na grupy kolorystyczne (czerwona, żółta, zielona, czarna) odpowiada grupom zdefiniowanym w procedurze. Zmiana kategorii pacjenta (retriage) wymaga potwierdzenia w oknie modalnym i jest rejestrowana z historią zmian (z → na, czas).

**Diagram obrażeń ciała** — uzupełnienie dokumentacji pacjenta w module segregacji.
Interaktywny diagram SVG ciała ludzkiego z widokiem przód i tył, obejmujący 9 stref anatomicznych (głowa, klatka piersiowa, brzuch, ramiona lewe/prawe, nogi lewe/prawe, górna/dolna część pleców). Dla każdej strefy dostępnych jest 7 typów obrażeń do zaznaczenia: złamanie, krwotok, oparzenie, rana, obrzęk, ból, amputacja. Zaznaczone obrażenia są widoczne w karcie pacjenta jako skrócone podsumowanie oraz w raporcie końcowym. Diagram stanowi cyfrowy odpowiednik pola „Obrażenia" na papierowej karcie segregacyjnej, umożliwiając ustrukturyzowaną dokumentację obrażeń w miejsce opisu tekstowego.

**Ekran startowy** — odpowiednik: nagłówek **Raportu GDM** [zał. nr 14]
Przed rozpoczęciem triage użytkownik wpisuje nazwę zdarzenia oraz imię i nazwisko Kierującego Akcją Medyczną (KAM). Dane te są automatycznie uwzględniane w generowanym raporcie.

**Moduł dysponowania (DYSPONOWANIE)** — odpowiednik: **Tabela Szpitali** [zał. nr 13] + część dyslokacyjna **Tabeli Dyslokacji** [zał. nr 12]
Umożliwia przypisanie pacjenta do zespołu ratownictwa medycznego (ZRM) i wskazanie szpitala docelowego — realizując funkcję dyslokacji poszkodowanych, którą Procedura MZ v2.3 definiuje jako wspólne zadanie KAM i DM-W. Zawiera edytowalną listę zespołów i szpitali z możliwością definiowania pojemności szpitali (liczba miejsc RED i YELLOW). Aplikacja dynamicznie oblicza zajętość i wyświetla ostrzeżenia „BRAK MIEJSC" w przypadku przekroczenia zadeklarowanej pojemności (ostrzeżenie jest informacyjne — wybór szpitala jest zawsze możliwy). Przy pierwszym wejściu w moduł wyświetla się okno modalne z polem na imię i nazwisko Głównego Dyspozytora Medycznego (GDM), które można wypełnić lub pominąć. W trakcie transportu dostępny jest przycisk „zmień" umożliwiający zmianę szpitala docelowego z rejestracją historii zmian. Wyświetla statusy transportów (w trakcie / dostarczony) i historię dysponowania.

**Import danych od dyspozytora** — cyfrowy odpowiednik przekazywania informacji słownych przez DM-W.
Aplikacja umożliwia import danych scenariuszowych (nazwa zdarzenia, GDM, lista ZRM, szpitale z pojemnością RED/YELLOW) za pośrednictwem linku SMS. Dane są kodowane w formacie Base64 kompatybilnym z GSM-7 (do ~1530 znaków w 10 segmentach SMS, co pozwala na przesłanie danych ok. 20 szpitali i 20 zespołów). Po tapnięciu linku przez KAM w terenie aplikacja otwiera się z zaimportowanymi danymi — eliminując konieczność ręcznego wpisywania nazw zespołów i szpitali. Do przygotowania i wysyłki danych służy osobna strona dyspozytora (`/dyspozytor/`). Mechanizm ten odzwierciedla realistyczny przepływ informacji DM-W → KAM zdefiniowany w Procedurze MZ v2.3, przy czym kanałem komunikacji jest SMS zamiast łączności radiowej.

**Moduł raportowania (RAPORT)** — odpowiednik: **Raport GDM z przebiegu zdarzenia** [zał. nr 14]
Automatyczne generowanie raportu ze zdarzenia zawierającego elementy wymagane przez Procedurę MZ v2.3: dane KAM i GDM, zestawienie liczbowe poszkodowanych z podziałem na grupy segregacyjne (z opcjonalnymi danymi demograficznymi: płeć, wiek), rozkład pacjentów wg szpitali docelowych z informacją o zajętości pojemności, przypisanie ZRM do pacjentów, statusy transportów, historię retriaży i zmian szpitali, listę pacjentów pozostających na miejscu. Raport dostępny w formie wizualnej (w aplikacji) i tekstowej (do skopiowania do schowka lub wysłania). Moduł zawiera odwracalny przycisk ZAKOŃCZ ZDARZENIE rejestrujący godzinę zakończenia akcji.

**Generator dokumentów MZ (od v2.5.0)** — odpowiednik: formularze **zał. nr 12, 13 i 14** w układzie wzorów z Procedury MZ v2.3
Przycisk „Generuj dokumenty MZ — Zał. 12, 13, 14” w module RAPORT otwiera okno uzupełnienia danych, których aplikacja nie gromadzi w trakcie akcji. Okno składa się z pięciu sekcji: dane ogólne (dysponent, WKRM, informacja o przekazaniu raportu do WKRM, autor raportu), typy ZRM (P / S / LZRM dla każdego zespołu), szczegóły KAM (imię i nazwisko, rola, czas pełnienia funkcji — wstępnie wypełnione danymi z aplikacji), sposoby transportu (liczby poszkodowanych przetransportowanych i pozostałych na miejscu obliczane automatycznie, pozostałe kategorie uzupełniane ręcznie) oraz dane szpitali (oddziały, numery telefonów). Po zatwierdzeniu aplikacja tworzy jeden plik HTML zawierający trzy dokumenty: Tabelę Dyslokacji Poszkodowanych (zał. 12), Tabelę Szpitali (zał. 13) i Raport z przebiegu zdarzenia (zał. 14), gotowe do wydruku lub przekazania. Dokumenty te mają ten sam zakres co papierowe formularze wypełniane w sesji tradycyjnej, co czyni porównanie dokumentacji obu metod bezpośrednim.

Poniższa tabela zestawia odpowiedniość funkcjonalną:

| Narzędzie z Procedury MZ v2.3 | Załącznik | Moduł TRIAGE MCI | Forma w procedurze | Forma w aplikacji |
|---|---|---|---|---|
| Tabela Dyslokacji Poszkodowanych | zał. 12 | Segregacja + Dysponowanie + Generator dokumentów MZ | Papierowa | Cyfrowa (automatyczna) + dokument zał. 12 do wydruku |
| Tabela Szpitali (pojemność) | zał. 13 | Dysponowanie + Generator dokumentów MZ | Papierowa | Cyfrowa (edytowalna, dynamiczne obliczanie zajętości) + dokument zał. 13 do wydruku |
| Raport z przebiegu zdarzenia | zał. 14 | Ekran startowy + Raport + Generator dokumentów MZ | Papierowa | Cyfrowa (auto-generowana, dane KAM/GDM z ekranu startowego i modalu, uzupełnienie ręczne) + dokument zał. 14 do wydruku |

**Dodatkowe funkcje wspomagające:**

- **Dymki pomocy kontekstowej** — 15 podpowiedzi rozmieszczonych na wszystkich ekranach aplikacji, aktywowanych przełącznikiem na ekranie startowym. Wyjaśniają znaczenie poszczególnych elementów interfejsu i kroków algorytmu START. Przydatne przy pierwszym kontakcie z aplikacją.
- **Raport tekstowy z wysyłką** — oprócz wizualnej prezentacji raportu w aplikacji, dostępna jest wersja tekstowa z możliwością skopiowania do schowka lub wysłania przez SMS/email za pomocą natywnych aplikacji urządzenia.

### 3.6.3. Uzasadnienie wyboru technologii PWA

Decyzja o zastosowaniu technologii PWA (zamiast aplikacji natywnej) była podyktowana następującymi przesłankami:

- **Niezależność od platformy** — jedna wersja aplikacji działa na Androidzie, iOS i Windows;
- **Brak konieczności instalacji ze sklepu** — eliminacja bariery wejścia (konieczność posiadania konta Google/Apple, zgody organizacji);
- **Natychmiastowa aktualizacja** — użytkownik zawsze korzysta z najnowszej wersji;
- **Pełna funkcjonalność offline** — dzięki mechanizmowi Service Worker aplikacja po pierwszym otwarciu działa bez internetu;
- **Prywatność danych** — brak konieczności tworzenia konta, logowania ani przesyłania danych na serwer.

## 3.7. Analiza statystyczna

### 3.7.1. Oprogramowanie

Analizę statystyczną przeprowadzono z użyciem oprogramowania [UWAGA: uzupełnić — np. Statistica 13.3, IBM SPSS Statistics 29, R 4.3 lub inne dostępne dla autora].

### 3.7.2. Statystyki opisowe

Dla zmiennych ilościowych obliczono: średnią arytmetyczną, odchylenie standardowe, medianę, wartości minimalne i maksymalne oraz kwartyle (Q1, Q3). Dla zmiennych jakościowych obliczono częstości bezwzględne i względne (odsetki).

### 3.7.3. Weryfikacja normalności rozkładu

Normalność rozkładu zmiennych ilościowych weryfikowano testem Shapiro-Wilka (dla prób n<50). Za kryterium normalności przyjęto poziom istotności p>0,05.

### 3.7.4. Testy hipotez — eksperyment crossover

Dla porównania wyników między metodami (w schemacie crossover) zastosowano:

- **Test t-Studenta dla prób zależnych** (*paired t-test*) — w przypadku spełnienia założenia o normalności rozkładu różnic. Test ten porównuje średnie wartości dwóch pomiarów wykonanych na tych samych uczestnikach, co odpowiada schematowi crossover.
- **Test Wilcoxona** (*Wilcoxon signed-rank test*) — nieparametryczny odpowiednik testu t, stosowany w przypadku niespełnienia założenia normalności.

Trafność klasyfikacji (H2) i poprawność dokumentacji (H3, WPD) wyrażone są jako odsetek na uczestnika w każdej sesji, dlatego porównywano je tymi samymi testami dla prób zależnych (test t lub Wilcoxona), a nie testem McNemara, który dotyczy pojedynczej dychotomicznej obserwacji na osobę. Uzupełniająco, dla analizy błędów na poziomie pojedynczych przypadków, zastosowano uogólniony liniowy model mieszany (regresja logistyczna z losowym efektem uczestnika), uwzględniający to, że 12 przypadków od jednej osoby nie jest niezależnych.

Dodatkowo obliczono:
- **Rozmiar efektu** (d Cohena dla prób zależnych, d_z; dla testu Wilcoxona r = Z/√N) — w celu oceny praktycznego znaczenia różnic;
- **95% przedział ufności** dla różnicy średnich.

**Analiza wrażliwości.** Dla miar głównych (t_suma, trafność, WPD) wyniki testu dla prób zależnych potwierdzono liniowym modelem mieszanym z efektami stałymi metody, okresu (sesja 1 / sesja 2) i scenariusza (1 / 2) oraz losowym efektem uczestnika. Model ten wykorzystuje zrównoważenie czterech sekwencji (podrozdział 3.4.2) i pozwala oszacować efekt metody po uwzględnieniu efektu uczenia się i różnicy trudności scenariuszy.

**Miary drugorzędowe.** Czasy poszczególnych faz (t_A, t_C1, t_C2, t_D), WPD-ręczny i kompletność dokumentacji analizowano jako miary drugorzędowe. Aby ograniczyć ryzyko fałszywie dodatnich wyników przy wielu porównaniach, w obrębie rodziny czasów faz zastosowano poprawkę Holma.

### 3.7.5. Testy hipotez — ankieta

Dla danych ankietowych zastosowano:
- **Test chi-kwadrat** (χ²) — dla porównania rozkładów zmiennych jakościowych między podgrupami (np. stosunek do cyfryzacji wg stażu pracy);
- **Test U Manna-Whitneya** — dla porównania zmiennych porządkowych (skala Likerta) między dwiema grupami;
- **Test Kruskala-Wallisa** — dla porównania zmiennych porządkowych między trzema lub więcej grupami;
- **Korelacja Spearmana** — dla oceny związku między zmiennymi porządkowymi.

Hipotezy ankietowe weryfikowano następująco:
- **H5:** test U Manna-Whitneya — porównanie oceny praktyczności papierowych dokumentów (pytanie 24) między respondentami, którzy wypełniali co najmniej jeden z dokumentów zał. nr 12–14 (pytanie 22), a pozostałymi; wielkość efektu jako r = Z/√N.
- **H6:** test Kruskala-Wallisa — porównanie gotowości do użycia aplikacji (pytanie 16) między trzema grupami korzystania z aplikacji medycznych (pytanie 13), z porównaniami post hoc testem Dunna z poprawką Holma; uzupełniająco korelacja Spearmana.

Pozostałe zależności w danych ankietowych (np. z wiekiem, stażem i miejscem pracy) traktowano jako eksploracyjne i raportowano z poprawką Holma na liczbę porównań.

### 3.7.6. Poziom istotności

We wszystkich testach przyjęto poziom istotności α=0,05. Wyniki o wartości p<0,05 uznawano za statystycznie istotne.

### 3.7.7. Analiza efektu kolejności (carry-over)

W schemacie crossover istnieje ryzyko efektu przenoszenia (*carry-over effect*) — doświadczenie z pierwszej sesji może wpływać na wyniki w drugiej. W celu weryfikacji tego efektu przeprowadzono:

- Test efektu sekwencji według Grizzle'a: porównanie sumy (lub średniej) wyników obu sesji między uczestnikami, którzy zaczynali od metody tradycyjnej (sekwencje S1 i S3), a tymi, którzy zaczynali od aplikacji (S2 i S4) — test t dla prób niezależnych lub test U Manna-Whitneya. Ze względu na niską moc tego testu przyjęto dla niego poziom istotności α=0,10;
- Analizę interakcji metoda × okres w modelu mieszanym (podrozdział 3.7.4) — istotna interakcja wskazywałaby na asymetryczny efekt przenoszenia (np. doświadczenie z aplikacją ułatwia późniejszą pracę na papierze, ale nie odwrotnie);
- Oszacowanie efektu okresu i efektu scenariusza w tym samym modelu — możliwe dzięki zrównoważeniu kolejności scenariuszy.

W razie istotnego efektu przenoszenia jako analizę wrażliwości przedstawiono porównanie metod wyłącznie na danych z pierwszej sesji (porównanie międzygrupowe), z zastrzeżeniem jego mniejszej mocy.

### 3.7.8. Analiza mocy testu dla eksperymentu crossover

Wielkość próby dla eksperymentu crossover ustalono na podstawie a priori analizy mocy testu (*power analysis*) dla testu t-Studenta dla prób zależnych (paired t-test), który stanowi podstawowy test statystyczny w schemacie crossover.

**Założenia:**
- Poziom istotności: α = 0,05 (test dwustronny)
- Moc testu: 1 − β = 0,80
- Zakładany rozmiar efektu: d = 0,50 (efekt średni wg klasyfikacji Cohena [1992])
- Korelacja między pomiarami: r = 0,50 (konserwatywne założenie)

**Obliczenie minimalnej wielkości próby:**

Dla testu t dla prób zależnych minimalna wielkość próby obliczana jest ze wzoru:

n = (Z_α/2 + Z_β)² / d² × (1 − r) × 2

Przy powyższych założeniach:
- Z_α/2 = 1,96 (dla α = 0,05, test dwustronny)
- Z_β = 0,84 (dla mocy 0,80)

n = (1,96 + 0,84)² / 0,50² × (1 − 0,50) × 2 ≈ **34 osoby**

Alternatywnie, stosując standardowy wzór G*Power dla paired t-test z d = 0,50 i mocą 0,80, minimalna wymagana próba wynosi n = 34 [Faul i in., 2007].

**Uzasadnienie planowanej wielkości próby:**

Planowana próba n = 40-48 uczestników (wielokrotność 4, aby każda z czterech sekwencji miała równą liczebność) przekracza minimalną wymaganą wielkość o 18-41%, co zapewnia:
- zapas na ewentualne wykluczenia (np. nieprawidłowo wypełnione formularze, wycofanie zgody);
- wystarczającą moc statystyczną do wykrycia efektu średniego (d ≥ 0,50) we wszystkich hipotezach H1-H3;
- możliwość przeprowadzenia eksploracyjnej analizy podgrup (studenci vs. czynni ratownicy), choć taka analiza będzie miała ograniczoną moc statystyczną przy podziale na dwie podgrupy.

W przypadku uzyskania efektu mniejszego niż zakładany (d < 0,50), próba n = 40-48 zapewnia moc testu dwustronnego odpowiednio: ok. 0,69-0,77 dla d = 0,40 oraz ok. 0,45-0,52 dla d = 0,30 [UWAGA: potwierdzić w G*Power przed oddaniem pracy]. Ograniczenie to zostanie uwzględnione w dyskusji wyników.

## 3.8. Aspekty etyczne

### 3.8.1. Zgoda uczestników

Wszyscy uczestnicy eksperymentu wyrazili pisemną, świadomą zgodę na udział w badaniu po zapoznaniu się z informacją obejmującą: cel badania, przebieg, dobrowolność udziału, prawo do wycofania się na każdym etapie bez podania przyczyny oraz sposób przetwarzania danych.

Uczestnicy ankiety wyrażali zgodę przez rozpoczęcie wypełniania kwestionariusza, po zapoznaniu się z klauzulą informacyjną na pierwszej stronie formularza.

### 3.8.2. Anonimowość i ochrona danych

Dane eksperymentalne gromadzono z użyciem kodów identyfikacyjnych (np. U01, U02...), bez rejestrowania danych osobowych. Kwestionariusze papierowe (zgody) przechowywano oddzielnie od danych pomiarowych, uniemożliwiając powiązanie wyników z tożsamością uczestnika.

Ankieta internetowa nie zbierała adresów e-mail ani adresów IP. Dane przechowywano na serwerach Google (Google Forms) zgodnie z polityką prywatności Google Workspace i przepisami RODO.

### 3.8.3. Bezpieczeństwo uczestników

Badanie przeprowadzono w warunkach symulacyjnych, bez udziału realnych pacjentów. Uczestnicy nie byli narażeni na żadne ryzyko fizyczne ani psychologiczne wykraczające poza standardowe warunki szkolenia.

Badanie nie stanowiło eksperymentu medycznego w rozumieniu art. 21 ustawy z dnia 5 grudnia 1996 r. o zawodach lekarza i lekarza dentysty, ponieważ nie obejmowało żadnej interwencji wobec pacjentów. Mimo to przed rozpoczęciem zbierania danych projekt badania został przedłożony Komisji Bioetycznej [UWAGA: uzupełnić nazwę komisji i uczelni], która [UWAGA: uzupełnić — wydała opinię, że badanie nie wymaga jej zgody / wydała pozytywną opinię] (uchwała / pismo nr [__] z dnia [__]).

### 3.8.4. Konflikt interesów i potencjalne źródła stronniczości

Autor niniejszej pracy jest jednocześnie twórcą i deweloperem aplikacji TRIAGE MCI, która stanowi przedmiot interwencji eksperymentalnej. Ta podwójna rola — badacza i twórcy narzędzia — stanowi potencjalne źródło stronniczości (*bias*), które należy jawnie zidentyfikować i kontrolować. Poniżej przedstawiono analizę potencjalnych zagrożeń oraz zastosowane mechanizmy mitygacji:

**1. Stronniczość w projektowaniu badania (*design bias*)**
- *Zagrożenie:* Badanie mogło zostać zaprojektowane w sposób faworyzujący aplikację (np. zbyt łatwe scenariusze, zbyt krótki czas na metodę tradycyjną).
- *Mitygacja:* Scenariusze symulacyjne zostały zwalidowane przez dwóch niezależnych, doświadczonych ratowników medycznych niebędących współtwórcami aplikacji. Rozkład kategorii segregacyjnych (T1:3, T2:3, T3:4, T4:2) jest identyczny w obu scenariuszach. Schemat crossover eliminuje zmienność międzyosobniczą — każdy uczestnik jest swoją własną kontrolą, co utrudnia systemowe faworyzowanie jednej metody.

**2. Stronniczość w ocenie wyników (*assessment bias*)**
- *Zagrożenie:* Autor mógłby nieświadomie oceniać wyniki korzystniej dla sesji z aplikacją.
- *Mitygacja:* Trafność segregacji oceniana jest na podstawie obiektywnego klucza referencyjnego (zgodność/niezgodność z kluczem — pomiar binarny, niemożliwy do subiektywnej interpretacji). Poprawność dokumentacji (WPD) oceniana jest przez porównanie z Kartą przebiegu sesji prowadzoną w trakcie sesji, element po elemencie (pomiar binarny: zgodne / niezgodne), a kompletność — standaryzowaną listą kontrolną opartą na zał. nr 14 Procedury MZ v2.3 (element obecny / brak). Dokumentację ocenia dwóch niezależnych oceniających, a zgodność między nimi raportowana jest współczynnikami kappa i ICC (podrozdział 3.4.6). Czas mierzony stoperem przez obserwatora i niezależnie (w sesji z aplikacją) przez logger. Wynik SUS obliczany jest algorytmicznie ze standaryzowanego kwestionariusza.

**3. Stronniczość w prezentacji wyników (*reporting bias*)**
- *Zagrożenie:* Autor mógłby selektywnie przedstawiać wyniki korzystne dla aplikacji.
- *Mitygacja:* Wszystkie hipotezy (H1-H4) zostały sformułowane a priori, przed przeprowadzeniem badania. Wyniki zostaną przedstawione w pełni, niezależnie od tego, czy potwierdzają, czy obalają postawione hipotezy. Dane surowe zostaną udostępnione w aneksie pracy.

**4. Efekt entuzjazmu (*enthusiasm effect*)**
- *Zagrożenie:* Autor, prezentując aplikację uczestnikom, mógłby nieświadomie wzbudzać pozytywne nastawienie do narzędzia.
- *Mitygacja:* Instrukcja dotycząca aplikacji jest standaryzowana (5 minut, identyczna treść dla wszystkich uczestników) i ogranicza się do opisu funkcji, bez wartościowania ani porównywania z metodą tradycyjną.

Powyższe mechanizmy nie eliminują ryzyka stronniczości w sposób absolutny — całkowite wyeliminowanie tego ryzyka wymagałoby przeprowadzenia badania przez niezależny zespół badawczy, co wykracza poza możliwości pracy magisterskiej. Transparentne ujawnienie potencjalnego konfliktu interesów oraz zastosowanie opisanych mechanizmów mitygacji stanowią standardową praktykę w badaniach, w których twórca narzędzia jest jednocześnie badaczem [Ioannidis, 2005].

## 3.9. Ograniczenia metodologiczne

Zaprojektowane badanie obarczone jest następującymi ograniczeniami, które należy uwzględnić przy interpretacji wyników:

1. **Warunki symulacyjne vs. realne zdarzenie.** Symulacja z kartami pacjentów nie odwzorowuje w pełni warunków realnego zdarzenia masowego (stres, hałas, wielozadaniowość, warunki atmosferyczne, kontakt z poszkodowanymi). Wyniki mogą nie być w pełni transferowalne do sytuacji realnej.

2. **Efekt uczenia się w crossover.** Mimo randomizacji kolejności metod i scenariuszy do czterech sekwencji, nie można całkowicie wykluczyć wpływu doświadczenia z pierwszej sesji na wyniki drugiej, w szczególności asymetrycznego (np. struktura aplikacji może porządkować późniejszą pracę na papierze). Efekt ten jest szacowany w analizie (podrozdział 3.7.7), ale nie jest eliminowany.

3. **Dobór próby w ankiecie.** Metoda kuli śnieżnej i dystrybucja przez media społecznościowe mogą prowadzić do nadreprezentacji osób aktywnych w mediach społecznościowych i potencjalnie bardziej otwartych na nowe technologie, co może zawyżać pozytywne oceny narzędzi cyfrowych.

4. **Brak zaślepienia.** Ze względu na charakter interwencji (widoczna różnica między kartką a smartfonem) zaślepienie uczestników nie było możliwe. Świadomość uczestników, że ich wyniki są mierzone, mogła wpływać na ich zachowanie (efekt Hawthorne'a).

5. **Jednorazowy pomiar.** Badanie nie uwzględnia krzywej uczenia się — wyniki mogłyby być inne po dłuższym okresie korzystania z aplikacji. Badanie podłużne (longitudinalne) stanowiłoby wartościowe uzupełnienie w przyszłości.

6. **Specyficzność narzędzia.** Wyniki dotyczą konkretnej aplikacji (TRIAGE MCI) i nie mogą być automatycznie uogólniane na inne rozwiązania cyfrowe do segregacji medycznej.

7. **Automatyzacja części mierzonych elementów.** Część elementów dokumentacji (zwłaszcza spójność liczebności między dokumentami i kompletność pól) jest w aplikacji zapewniona automatycznie. Dlatego miarą główną H3 jest poprawność danych, a dodatkowo raportowany jest WPD-ręczny, obejmujący wyłącznie elementy zależne od uczestnika (podrozdział 3.4.6). Przewagi aplikacji w kompletności nie należy interpretować jako lepszej pracy uczestnika, lecz jako cechę narzędzia.

8. **Jednoosobowa realizacja zadań i jedno urządzenie.** W badaniu jeden uczestnik segregował, dysponował i dokumentował zdarzenie na jednym urządzeniu. W realnej akcji zadania te są rozłożone na kilka osób, a jedną z zalet aplikacji mógłby być wspólny obraz sytuacji dla KAM i Dyspozytora Medycznego. Ta funkcja nie była przedmiotem badania. Wyniki dotyczą więc osoby prowadzącej segregację i dokumentację w początkowej fazie akcji. Informację, kto w praktyce prowadzi dokumentację, dostarcza ankieta (pytanie 23).

9. **Konflikt interesów.** Autor jest twórcą badanego narzędzia, co stanowi potencjalne źródło stronniczości. Zastosowane mechanizmy mitygacji (klucz referencyjny, standaryzowane narzędzia pomiarowe, schemat crossover, transparentne raportowanie) ograniczają, ale nie eliminują tego ryzyka (patrz 3.8.4).

Powyższe ograniczenia zostały szczegółowo omówione w rozdziale 6 (Dyskusja).
