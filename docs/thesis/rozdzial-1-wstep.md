# Rozdział 1. Wstęp

## 1.1. Wprowadzenie

Zdarzenia masowe stanowią jedno z największych wyzwań współczesnego ratownictwa medycznego. Sytuacja, w której liczba poszkodowanych przekracza bieżące możliwości ratownicze, wymaga od personelu medycznego nie tylko wiedzy i umiejętności klinicznych, ale przede wszystkim zdolności do szybkiego podejmowania decyzji w warunkach ekstremalnego stresu, deficytu czasu i ograniczonych zasobów. W takich okolicznościach kluczowym elementem łańcucha ratunkowego staje się segregacja medyczna — triage — czyli proces systematycznej klasyfikacji poszkodowanych według priorytetów leczenia i transportu [Koenig i Schultz, 2016].

Algorytm START (*Simple Triage and Rapid Treatment*), opracowany w 1983 roku w Stanach Zjednoczonych, jest obecnie najszerzej stosowanym narzędziem segregacji medycznej na świecie, w tym w polskim systemie Państwowego Ratownictwa Medycznego [Benson i in., 1996]. Jego konstrukcja opiera się na sekwencyjnej ocenie czterech podstawowych parametrów fizjologicznych: zdolności chodzenia, oddechu, krążenia i stanu neurologicznego. Dzięki prostocie i szybkości wykonania algorytm START może być stosowany przez personel o różnym poziomie doświadczenia, co stanowi jego niekwestionowaną zaletę.

Jednocześnie badania walidacyjne wskazują na istotne ograniczenia tego algorytmu. Odsetek overtriage (nadklasyfikacji) wynosił w badaniach od ok. 23% do 53%, co oznacza, że znaczna część poszkodowanych otrzymuje wyższy priorytet niż wynika to z ich rzeczywistego stanu klinicznego. Undertriage (niedoklasyfikacja) dotyczył 2–6% przypadków i niesie ze sobą poważniejsze konsekwencje — pacjent zakwalifikowany zbyt nisko może nie otrzymać pomocy na czas [Kahn i in., 2009; Hong i in., 2017]. Źródłem tych błędów jest nie tyle sam algorytm, ile czynnik ludzki: stres, zmęczenie, niedostateczne doświadczenie, pominięcie kroków procedury lub błędna interpretacja parametrów klinicznych [Risavi i in., 2001].

Równolegle do wyzwań stojących przed ratownictwem medycznym dynamicznie rozwija się cyfryzacja ochrony zdrowia. Smartfony stały się powszechnym narzędziem pracy personelu medycznego, a aplikacje mobilne wspierające podejmowanie decyzji klinicznych zyskują coraz szersze zastosowanie w medycynie ratunkowej [Boulos i in., 2011]. Postęp technologiczny — w szczególności rozwój progresywnych aplikacji internetowych (PWA), zdolnych do pełnego funkcjonowania bez dostępu do sieci — otwiera nowe możliwości w zakresie cyfrowego wspomagania procedur ratowniczych, w tym segregacji medycznej.

W polskim systemie ratownictwa medycznego obowiązuje *Procedura postępowania na wypadek wystąpienia zdarzenia z dużą liczbą poszkodowanych* (Ministerstwo Zdrowia, wersja 2.3, 2024), która definiuje obowiązkowe narzędzia dokumentacyjne — Tabelę Dyslokacji Poszkodowanych, Tabelę Szpitali oraz Raport GDM — funkcjonujące wyłącznie w formie papierowej. Cyfryzacja tych narzędzi mogłaby usprawnić pracę personelu ratowniczego w warunkach zdarzenia masowego, jednak w polskiej literaturze naukowej brakuje badań empirycznych oceniających efektywność takiego podejścia. Niniejsza praca stanowi próbę wypełnienia tej luki badawczej.

## 1.2. Cel pracy

Głównym celem niniejszej pracy jest porównanie efektywności cyfrowego systemu wspomagania segregacji medycznej i dokumentacji zdarzenia z dużą liczbą poszkodowanych — aplikacji TRIAGE MCI — z obowiązującą metodą papierową (Tabela Dyslokacji Poszkodowanych, Tabela Szpitali, Raport GDM) zdefiniowaną w *Procedurze postępowania na wypadek wystąpienia zdarzenia z dużą liczbą poszkodowanych* [Ministerstwo Zdrowia, 2024, v2.3] w warunkach symulowanego zdarzenia masowego.

Cele szczegółowe obejmują:

1. Porównanie całkowitego czasu realizacji zadań KAM (segregacja, dyslokacja i sporządzenie dokumentacji zdarzenia) oraz czasu poszczególnych faz przy zastosowaniu aplikacji TRIAGE MCI i metody papierowej.

2. Porównanie trafności klasyfikacji segregacyjnej (zgodności z kluczem referencyjnym) między obiema metodami.

3. Porównanie jakości dokumentacji zdarzenia (Tabela Dyslokacji Poszkodowanych, Tabela Szpitali, Raport z przebiegu zdarzenia — zał. nr 12–14 Procedury MZ v2.3), mierzonej przede wszystkim poprawnością danych, czyli ich zgodnością z rzeczywistym przebiegiem sesji, a uzupełniająco kompletnością, przy zastosowaniu aplikacji i metody papierowej.

4. Porównanie użyteczności aplikacji TRIAGE MCI i metody papierowej z perspektywy użytkowników (ratowników medycznych i studentów ratownictwa) z wykorzystaniem standaryzowanego kwestionariusza SUS, wypełnianego po każdej sesji.

5. Zbadanie postaw, doświadczeń i barier polskich ratowników medycznych wobec cyfryzacji narzędzi dokumentacyjnych zdefiniowanych w Procedurze MZ v2.3, w tym znajomości obowiązującej procedury i doświadczeń z papierowymi narzędziami dokumentacyjnymi.

## 1.3. Hipotezy badawcze

Na podstawie przesłanek wynikających z przeglądu literatury sformułowano następujące hipotezy:

**H1 (hipoteza główna):** Całkowity czas realizacji zadań KAM (t_suma: segregacja, dyslokacja i sporządzenie dokumentacji zdarzenia) różni się istotnie między aplikacją TRIAGE MCI a metodą papierową.

Uzasadnienie: Na czas pracy z aplikacją działają dwa przeciwne mechanizmy. Z jednej strony kreator START prowadzi użytkownika krok po kroku, klasyfikacja następuje automatycznie, a dokumenty zdarzenia (zał. nr 12–14) są generowane z danych zebranych w trakcie akcji, co eliminuje ręczne przepisywanie. Z drugiej strony uczestnicy używają aplikacji po raz pierwszy, po krótkim instruktażu, a obsługa ekranu dotykowego i bardziej szczegółowa dokumentacja pacjenta (diagram obrażeń, płeć, wiek) mogą wydłużać fazę segregacji. W symulacyjnym badaniu porównującym elektroniczną i ręczną segregację START nie stwierdzono różnicy trafności (83% vs 80%), a ratownicy medyczni segregowali metodą ręczną średnio o 8,4 s szybciej [Bolduc i in., 2018]. Ponieważ kierunek wypadkowego efektu nie jest oczywisty, hipotezę sformułowano jako niekierunkową. Miarą główną jest czas całkowity, a czasy poszczególnych faz (segregacja, dyslokacja, dokumentacja) analizowane są jako miary drugorzędowe, co pozwala ustalić, w której fazie każda z metod ma przewagę.

**H2 (hipoteza dodatkowa):** Trafność klasyfikacji segregacyjnej jest istotnie wyższa przy zastosowaniu aplikacji niż przy metodzie tradycyjnej.

Uzasadnienie: Algorytm w aplikacji jest realizowany zawsze w pełnej, prawidłowej sekwencji, co eliminuje ryzyko pominięcia kroków, błędnej interpretacji kryteriów i subiektywnych odstępstw od procedury. Badania wskazują, że nawet przeszkolony personel popełnia błędy segregacyjne pod wpływem stresu [Risavi i in., 2001], a standaryzacja procesu cyfrowego ma potencjał do redukcji tych błędów. H2 ma charakter hipotezy dodatkowej: w symulacji z kartami pacjentów przeszkoleni uczestnicy mogą osiągać trafność bliską 100% w obu metodach (efekt sufitu). Aby temu przeciwdziałać, w każdym scenariuszu cztery karty zawierają surowe obserwacje wymagające interpretacji (np. liczbę oddechów policzoną w 15 lub 30 sekund zamiast gotowej częstości, wartość graniczną dokładnie 30/min, brak tętna promieniowego zamiast podanego czasu nawrotu kapilarnego) oraz przypadki, których wygląd sugeruje inną kategorię niż wynika z algorytmu (podrozdział 3.4.3). Aplikacja prowadzi przez kolejne pytania algorytmu, ale nie interpretuje obserwacji za uczestnika, dlatego błędy przeliczenia i oceny są możliwe w obu metodach.

**H3:** Poprawność danych w dokumentacji zdarzenia (zgodność Tabeli Dyslokacji, Tabeli Szpitali i Raportu z przebiegu zdarzenia z rzeczywistym przebiegiem sesji) jest istotnie wyższa przy zastosowaniu aplikacji niż przy metodzie tradycyjnej.

Uzasadnienie: Aplikacja zapisuje każdą decyzję KAM (kategoria, zespół, szpital, czas) w chwili jej podjęcia i z tych samych danych tworzy wszystkie trzy dokumenty, co eliminuje błędy przepisywania i rozbieżności między dokumentami. Przy metodzie tradycyjnej dane są zapisywane ręcznie w kilku miejscach, co sprzyja pominięciom, pomyłkom i niespójnościom. Autor ma świadomość, że sama kompletność dokumentu wygenerowanego przez aplikację jest w dużej mierze zapewniona konstrukcyjnie (większość pól dokumentów wypełniana jest automatycznie), dlatego miarą główną dla H3 nie jest kompletność, lecz poprawność danych, czyli to, czy dokumentacja wiernie odzwierciedla decyzje faktycznie podjęte i przekazane Dyspozytorowi Medycznemu. Kompletność (lista kontrolna Raportu z przebiegu zdarzenia, zał. nr 14) raportowana jest jako miara uzupełniająca.

**H4:** Użyteczność aplikacji TRIAGE MCI oceniana kwestionariuszem SUS jest istotnie wyższa niż użyteczność metody papierowej (formularze zał. nr 12–14) ocenianej tym samym kwestionariuszem przez tych samych uczestników.

Uzasadnienie: Aplikacja została zaprojektowana z myślą o prostym interfejsie i prowadzeniu użytkownika krok po kroku, a dokumenty zdarzenia tworzy automatycznie. Sam wynik SUS aplikacji, oceniany bez punktu odniesienia, mówi niewiele: po krótkim użyciu nowe narzędzia często uzyskują wyniki powyżej średniej. Dlatego hipoteza porównuje obie metody ocenione przez tych samych uczestników. Uzupełniająco wynik aplikacji odniesiono do średniej wartości SUS w bazach porównawczych, wynoszącej ok. 68 punktów [Bangor i in., 2008; Lewis i Sauro, 2018].

**H5:** Ocena praktyczności papierowych dokumentów z Procedury MZ v2.3 (zał. nr 12–14) różni się istotnie między respondentami, którzy wypełniali co najmniej jeden z tych dokumentów (na realnym zdarzeniu lub na ćwiczeniach), a respondentami, którzy ich nie wypełniali.

Uzasadnienie: Ocena osób, które pracowały z formularzami, opiera się na doświadczeniu, a ocena pozostałych na wyobrażeniu. Kierunek różnicy nie jest oczywisty: praktyka może ujawniać trudności, ale może też budować wprawę. Dlatego hipotezę sformułowano jako niekierunkową.

**H6:** Gotowość do użycia aplikacji do segregacji na realnym zdarzeniu jest istotnie wyższa wśród respondentów regularnie korzystających z aplikacji medycznych niż wśród korzystających sporadycznie lub niekorzystających.

Uzasadnienie: Zgodnie z teorią dyfuzji innowacji wcześniejsze doświadczenie z podobną technologią obniża postrzeganą złożoność nowego narzędzia i zwiększa skłonność do jego przyjęcia [Rogers, 2003].

Hipotezy H1–H4 dotyczą eksperymentu symulacyjnego, a H5 i H6 ankiety.

## 1.4. Uzasadnienie wyboru tematu

Wybór tematu niniejszej pracy podyktowany był zarówno przesłankami naukowymi, jak i praktycznymi.

### Przesłanki naukowe

Przegląd literatury (rozdział 2) ujawnił istotną lukę badawczą: o ile cyfryzacja segregacji medycznej jest coraz szerzej dyskutowana w literaturze światowej, o tyle badania empiryczne — a w szczególności badania porównawcze z użyciem schematu eksperymentalnego — pozostają nieliczne. W polskiej literaturze naukowej autor nie zidentyfikował ani jednego badania porównującego efektywność cyfrowego narzędzia segregacji z metodą tradycyjną. Niniejsza praca stanowi zatem wkład w rozwój polskiej bazy dowodowej w tym zakresie.

### Przesłanki praktyczne

Autor niniejszej pracy jest czynnym ratownikiem medycznym z doświadczeniem w systemie Państwowego Ratownictwa Medycznego. Motywacją do opracowania aplikacji TRIAGE MCI było osobiste doświadczenie zawodowe i obserwacja, że:

- szkolenia z zakresu segregacji medycznej, choć obowiązkowe, są sporadyczne i nie zawsze skutkują trwałym utrwaleniem algorytmu;
- w warunkach realnego zdarzenia masowego ratownicy nierzadko mają trudności z prawidłową realizacją pełnej sekwencji algorytmu START;
- dokumentacja zdarzenia masowego prowadzona ręcznie — w tym papierowa Tabela Dyslokacji Poszkodowanych i Raport GDM wymagane przez Procedurę MZ v2.3 — jest czasochłonna, niepełna i podatna na błędy, szczególnie w warunkach stresu i presji czasu;
- istniejące rozwiązania cyfrowe nie spełniają potrzeb polskiego ratownictwa medycznego (brak języka polskiego, brak pracy offline, niekompletna funkcjonalność) ani nie realizują zakresu dokumentacji wymaganego przez obowiązującą procedurę.

Aplikacja TRIAGE MCI powstała jako odpowiedź na te obserwacje — nie jako produkt komercyjny, lecz jako narzędzie o otwartym kodzie źródłowym, bezpłatne i dostępne dla każdego ratownika medycznego. Jej funkcjonalność została zaprojektowana tak, aby realizować cyfrowo zakres narzędzi dokumentacyjnych zdefiniowanych w Procedurze MZ v2.3 (Tabela Dyslokacji Poszkodowanych, Tabela Szpitali, Raport GDM). Niniejsze badanie stanowi próbę naukowej weryfikacji, czy cyfrowa realizacja tych narzędzi poprawia efektywność segregacji, dyslokacji i raportowania w porównaniu z obowiązującą metodą papierową.

### Przesłanki społeczne

Zdarzenia masowe, choć stosunkowo rzadkie, mają ogromny wpływ na zdrowie publiczne i bezpieczeństwo obywateli. Każda poprawa efektywności procesu segregacji — nawet o kilka procent — może przełożyć się na szybsze udzielenie pomocy pacjentom w stanie bezpośredniego zagrożenia życia, a w konsekwencji na zmniejszenie śmiertelności i powikłań. Jeśli badanie wykaże, że narzędzia cyfrowe mogą wspierać ratowników w podejmowaniu trafniejszych i szybszych decyzji segregacyjnych, wyniki te mogą stanowić podstawę do rekomendacji włączenia takich narzędzi do standardowego wyposażenia ratownika medycznego.

## 1.5. Zakres i struktura pracy

Niniejsza praca ma charakter badawczy i składa się z ośmiu rozdziałów.

**Rozdział 1 (Wstęp)** przedstawia tło problemu, cele pracy, hipotezy badawcze oraz uzasadnienie wyboru tematu.

**Rozdział 2 (Przegląd literatury)** zawiera systematyczny przegląd piśmiennictwa obejmujący: definicje i epidemiologię zdarzeń masowych, historię i zasady segregacji medycznej, szczegółowy opis algorytmu START i jego wariantów, przegląd innych systemów segregacyjnych, cyfryzację w medycynie ratunkowej oraz analizę istniejących rozwiązań cyfrowych do segregacji.

**Rozdział 3 (Materiał i metody)** opisuje schemat badania, w tym eksperyment crossover (grupa badana, randomizacja, scenariusze symulacyjne, zmienne, protokół) oraz ankietę ogólnopolską (narzędzie badawcze, dystrybucja, próba). Przedstawia również opis techniczny aplikacji TRIAGE MCI, plan analizy statystycznej oraz aspekty etyczne.

**Rozdział 4 (Wyniki — eksperyment crossover)** prezentuje wyniki badania eksperymentalnego: porównanie czasu realizacji zadań KAM, trafności klasyfikacji, poprawności i kompletności dokumentacji oraz oceny użyteczności (SUS) między metodą cyfrową a tradycyjną. Zawiera analizę statystyczną z weryfikacją hipotez H1-H4.

**Rozdział 5 (Wyniki — ankieta internetowa)** prezentuje wyniki ankiety skierowanej do polskich ratowników medycznych: doświadczenie ze zdarzeniami masowymi, stosunek do narzędzi cyfrowych, gotowość do adopcji i zidentyfikowane bariery wdrożeniowe.

**Rozdział 6 (Dyskusja)** interpretuje uzyskane wyniki w kontekście istniejącej literatury, omawia implikacje praktyczne dla polskiego ratownictwa medycznego, analizuje ograniczenia badania oraz proponuje kierunki przyszłych badań.

**Rozdział 7 (Wnioski)** formułuje syntetyczne wnioski wynikające z przeprowadzonego badania.

**Rozdział 8 (Streszczenie)** zawiera streszczenie pracy w języku polskim i angielskim.

Pracę uzupełniają: bibliografia, spis tabel, spis rycin oraz aneksy (kwestionariusz ankiety, scenariusze symulacyjne, formularz zgody, kwestionariusz SUS w wersji polskiej).

**Zakres funkcjonalny badania eksperymentalnego:** Badanie obejmuje ocenę głównego przepływu pracy KAM: segregacja algorytmem START (z dokumentacją obrażeń na diagramie ciała, oznaczeniem płci i wieku) → dyslokacja poszkodowanych (z wykorzystaniem importu danych od dyspozytora przez SMS) → dokumentacja zdarzenia (raport w aplikacji oraz wygenerowanie dokumentów odpowiadających zał. nr 12, 13 i 14 Procedury MZ v2.3). W badaniu użyto aplikacji TRIAGE MCI w wersji v2.6.0, zamrożonej na cały okres zbierania danych. Aplikacja zawiera również funkcje nieobjęte oceną eksperymentalną: moduł strony dyspozytora, retriaż z potwierdzeniem i historią zmian, zmiana szpitala docelowego w trakcie transportu, automatyczny zapis i lista zapisanych zdarzeń, dymki pomocy kontekstowej, wielojęzyczność interfejsu (7 języków) oraz wbudowana instrukcja obsługi. Funkcje te stanowią kompletne narzędzie operacyjne, lecz ich formalna ewaluacja wykracza poza zakres niniejszej pracy i została wskazana jako kierunek przyszłych badań (rozdział 6).
