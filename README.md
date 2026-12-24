# Planista CPU — wizualizator algorytmów szeregowania procesów

Aplikacja webowa pokazująca, jak procesor dzieli czas między procesy przy różnych algorytmach planisty (ang. *CPU scheduling*). Napisana w czystym HTML/CSS/JavaScript (jeden plik, bez bibliotek). Projekt na zajęcia z **Architektury systemów komputerowych**.

## Opis

Użytkownik definiuje zestaw procesów (czas przybycia, czas CPU, priorytet), wybiera algorytm, a aplikacja na bieżąco:

- rysuje **wykres Gantta** — oś czasu z kolejnością wykonywania procesów,
- liczy **metryki** dla każdego procesu i ich średnie,
- **porównuje** wszystkie algorytmy na tym samym zestawie procesów,
- pozwala **odtworzyć** przebieg krok po kroku (kursor czasu + wskazanie aktualnego procesu).

Wszystko liczone jest **lokalnie w przeglądarce** — bez serwera i bez instalacji.

## Jak uruchomić

Otwórz plik `index.html` dwuklikiem w dowolnej przeglądarce. Działa od razu, również offline.

## Algorytmy

Planista decyduje, który z gotowych procesów ma dostać procesor. Zaimplementowano pięć klasycznych algorytmów:

| Algorytm | Wywłaszczanie | Zasada wyboru |
|----------|---------------|---------------|
| **FCFS** (First-Come, First-Served) | nie | najwcześniej przybyły |
| **SJF** (Shortest Job First) | nie | najkrótszy czas CPU spośród przybyłych |
| **SRTF** (Shortest Remaining Time First) | tak | najkrótszy **pozostały** czas (preempcyjny SJF) |
| **Round Robin** | tak | kolejka FIFO z równym **kwantem czasu** |
| **Priorytetowy** | nie | najwyższy priorytet (mniejsza liczba = wyższy) |

- **Bez wywłaszczania** — proces raz uruchomiony działa do końca.
- **Z wywłaszczaniem** — procesor może zostać odebrany procesowi (np. gdy przyjdzie krótsze zadanie w SRTF albo skończy się kwant w Round Robin).

Algorytm **priorytetowy** ma dodatkowo przełącznik **„Wariant wywłaszczający"**: w trybie wywłaszczającym przybycie procesu o wyższym priorytecie przerywa aktualnie działający proces.

## Założenia i konwencje

Aby wyniki były jednoznaczne (ważne na egzaminie), przyjęto następujące zasady:

- **Priorytet:** mniejsza liczba = wyższy priorytet (konwencja UNIX/POSIX).
- **Remisy (tie-breaking):** przy równym czasie przybycia lub równym priorytecie decyduje najpierw wcześniejszy czas przybycia, a następnie niższy numer procesu (PID).
- **Bezczynność CPU (idle):** jeśli w danej chwili żaden proces nie przybył, na wykresie Gantta pojawia się zakreskowane „puste okno" (np. gdy pierwszy proces ma czas przybycia `AT = 3`).
- **Średnie** są zaokrąglane do dwóch miejsc po przecinku; czasy to liczby całkowite (jednostki umowne).
- Walidacja danych: czas CPU i kwant czasu są wymuszane na wartości `≥ 1`, a czas przybycia `≥ 0`; nie można usunąć ostatniego procesu.

## Metryki

Dla każdego procesu liczone są cztery wielkości:

```
CT  (czas zakończenia)  — chwila, w której proces się kończy
TAT (czas obrotu)       = CT − AT
WT  (czas oczekiwania)  = TAT − BT
RT  (czas odpowiedzi)   = pierwsze uruchomienie − AT
```

gdzie `AT` to czas przybycia, a `BT` to czas CPU (ang. *burst time*). Aplikacja pokazuje też **średnie** tych wartości — im niższe, tym sprawniej działa planista dla danego zestawu procesów.

## Porównanie algorytmów

Osobna tabela uruchamia **wszystkie pięć algorytmów naraz** na aktualnym zestawie procesów i zestawia ich średnie czasy. Algorytm o najniższym średnim czasie oczekiwania jest wyróżniony — dzięki temu widać, że nie ma jednego „najlepszego" planisty: wynik zależy od procesów (np. SRTF zwykle minimalizuje oczekiwanie, a Round Robin — czas odpowiedzi).

## Odtwarzanie krok po kroku

Przycisk „Odtwórz krok po kroku" przesuwa po wykresie **kursor czasu**, odsłaniając przebieg jednostka po jednostce i pokazując, który proces korzysta w danej chwili z procesora (albo że procesor jest bezczynny). Ułatwia prześledzenie wywłaszczeń w SRTF i Round Robin.

## Gotowe scenariusze (presety)

Trzy przyciski ładują zestawy procesów ilustrujące klasyczne zjawiska, przydatne przy omawianiu projektu:

- **Efekt konwoju (FCFS)** — jeden długi proces na początku sprawia, że krótkie procesy długo czekają (wysoki średni czas oczekiwania).
- **Głodzenie (priorytety)** — proces o niskim priorytecie jest spychany na koniec przez procesy o wyższym priorytecie.
- **Dobór kwantu (RR)** — trzy równe procesy pokazują, jak Round Robin przeplata ich wykonanie w zależności od kwantu czasu.

## Przykład (dane domyślne)

| Proces | AT | BT | Priorytet |
|--------|----|----|-----------|
| P1 | 0 | 5 | 2 |
| P2 | 1 | 3 | 1 |
| P3 | 2 | 8 | 4 |
| P4 | 3 | 6 | 3 |

Średni czas oczekiwania dla tych danych: FCFS 5,75 · SJF 5,25 · **SRTF 5,00** · Priorytetowy 5,25 · Round Robin 9,75 (kwant 2). Potwierdza to teorię — SRTF minimalizuje średni czas oczekiwania.

## Ograniczenia i uproszczenia

- Model zakłada **jeden rdzeń** procesora (jeden proces naraz).
- Pomijany jest **czas przełączania kontekstu** (ang. *context switch*) — w rzeczywistości każda zmiana procesu kosztuje trochę czasu.
- Priorytet jest statyczny; nie ma mechanizmów typu *aging* (podnoszenia priorytetu czekających procesów), więc w algorytmie priorytetowym proces o niskim priorytecie może teoretycznie głodować.
- Czasy są liczbami całkowitymi (jednostki umowne).

## Struktura projektu

```
.
├── index.html        # cała aplikacja (HTML + CSS + JS)
├── README.md         # ten plik
└── zrzut-ekranu.png  # zrzut ekranu z działania aplikacji
```
