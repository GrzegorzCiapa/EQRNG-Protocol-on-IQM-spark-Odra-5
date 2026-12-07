# Splątany Kwantowy Generator Liczb Losowych (EQRNG) na procesorze IQM Odra 5 (3, 4 i 5 kubitów)

*English version below / Wersja angielska poniżej.*

Kompleksowa implementacja i eksperymentalna walidacja **Splątanego Kwantowego Generatora Liczb Losowych (EQRNG – Entangled Quantum Random Number Generator)** z publiczną certyfikacją losowości na nadprzewodzącym procesorze kwantowym **IQM Odra 5 (`ODRA5 IQM Spark`)** należącym do Politechniki Wrocławskiej. Projekt obejmuje zarówno wariant **zoptymalizowany pod fizyczną topologię gwiazdy (`HUB+Peryferyjne`, 0 bramek SWAP)**, jak i eksperyment porównawczy weryfikujący **koszt braku dopasowania topologicznego (`Peryferyjne`, 1 bramka SWAP)**. Projekt został zrealizowany w ramach pracy inżynierskiej dotyczącej hybrydowych architektur bezpieczeństwa łączących technologie kwantowe (QRNG/EQRNG, QKD, QSDC) z kryptografią post-kwantową (PQC).

Podstawę teoretyczną stanowi protokół zaproponowany przez zespół prof. Janusza Jacaka:
> J. E. Jacak, W. A. Jacak, W. A. Donderowicz, L. Jacak, *"Quantum random number generators with entanglement for public randomness testing"*, **Scientific Reports** 10, 164 (2020).

---

## Spis treści (PL)
1. [Idea protokołu EQRNG i dopasowanie do topologii IQM Odra 5](#1-idea-protokołu-eqrng-i-dopasowanie-do-topologii-iqm-odra-5)
2. [Struktura repozytorium i architektura projektu](#2-struktura-repozytorium-i-architektura-projektu)
3. [Etap 1: Generacja kwantowa, filtracja XOR i akwizycja odporna na awarie](#3-etap-1-generacja-kwantowa-filtracja-xor-i-akwizycja-odporna-na-awarie)
4. [Etap 2: Walidacja entropii, post-processing i certyfikacja statystyczna](#4-etap-2-walidacja-entropii-post-processing-i-certyfikacja-statystyczna)
5. [Szczegółowy opis zaimplementowanych testów NIST SP 800-22](#5-szczegółowy-opis-zaimplementowanych-testów-nist-sp-800-22)
6. [Wyniki eksperymentalne dla 3, 4 i 5 kubitów (HUB+Peryferyjne vs Peryferyjne)](#6-wyniki-eksperymentalne-dla-3-4-i-5-kubitów-hubperyferyjne-vs-peryferyjne)
7. [Struktura plików wyjściowych i eksport kluczy do PQC / AES](#7-struktura-plików-wyjściowych-i-eksport-kluczy-do-pqc--aes)

---

## 1. Idea protokołu EQRNG i dopasowanie do topologii IQM Odra 5

Klasyczne kwantowe generatory liczb losowych (QRNG) stoją przed fundamentalnym dylematem: aby udowodnić przed zewnętrznym audytorem lub odbiorcą, że wygenerowany klucz ma pełną entropię i przechodzi rygorystyczne testy statystyczne (np. NIST SP 800-22), trzeba ujawnić badany ciąg bitów, co automatycznie niszczy jego tajność.

Protokół **EQRNG** rozwiązuje ten problem za pomocą wielokubitowego splątania kwantowego:
1. Przygotowujemy rejestr $n = k + 1$ kubitów ($n \in \{3, 4, 5\}$), w którym $n-1$ kubitów informacyjnych wprowadzamy w równomierną superpozycję bramkami Hadamarda ($H$), a następnie splątujemy je za pomocą $n-1$ bramek $\text{CNOT}$ ($\text{CX}$) z jednym wspólnym **kubitem kontrolnym (docelowym)**.
2. Powstaje wielokubitowy stan splątany będący superpozycją $2^{n-1}$ stanów bazowych o parzystej sumie bitów:
   $$\vert\Psi_n\rangle = \frac{1}{2^{(n-1)/2}} \sum_{x_1 \oplus x_2 \oplus \dots \oplus x_n = 0} \vert x_1 x_2 \dots x_n\rangle$$
3. Po wykonaniu serii pomiarów otrzymujemy $n$ ciągów bitowych $(S_{Q_1}, S_{Q_2}, \dots, S_{Q_n})$, które są ze sobą nierozerwalnie związane wielokubitową regułą parzystości XOR:
   $$S_{Q_{ctrl}} = \bigoplus_{i \neq ctrl} S_{Q_i}$$
4. **Podział ról po weryfikacji parzystości XOR:**
   - **Ciąg publiczny ($S_{Q_1}$):** zostaje opublikowany i poddany pełnej baterii testów statystycznych NIST SP 800-22 przez dowolnego zewnętrznego weryfikatora.
   - **Ciąg kontrolny ($S_{Q_{ctrl}}$):** po lokalnym sprawdzeniu reguły XOR i odrzuceniu przekłamań sprzętowych zostaje **bezpowrotnie wyzerowany i skasowany z pamięci** (`del`).
   - **Tajne ciągi klucza ($n-2$ niezależnych ciągów):** pozostałe ciągi stanowią gotowy, tajny materiał kryptograficzny. Dzięki skasowaniu ciągu kontrolnego znajomość publicznego ciągu $S_{Q_1}$ nie zdradza ani jednego bitu informacji o tajnych kluczach ($I(S_{Q_1}; S_{Q_{sec}}) = 0$), natomiast splątanie kwantowe gwarantuje, że dzielą one tę samą wysoką entropię. Co więcej, w układzie $n$-kubitowym pojedynczy test ciągu $S_{Q_1}$ certyfikuje jednocześnie aż **$n-2$ tajnych ciągów** (1 dla 3 kubitów, 2 dla 4 kubitów oraz 3 dla 5 kubitów), redukując średni czas testowania przypadający na jeden ciąg tajny do $T_{\text{śr}} = T_0 / (n - 2)$.

### Dopasowanie do topologii gwiazdy procesora IQM Odra 5 (`HUB+Peryferyjne` vs `Peryferyjne`)
Fizyczna matryca procesora **IQM Odra 5** składa się z 9 nadprzewodzących elementów transmonowych: **5 kubitów obliczeniowych** (`QB1`–`QB5`, indeksowanych `0`–`4`) oraz **4 przestrajalnych kubitów sprzęgających** (*tunable couplers*), połączonych w **topologię gwiazdy**. Kubitem centralnym (HUB) jest **`QB3` (indeks fizyczny `2`)**, posiadający bezpośrednie połączenia dwukubitowe z czterema kubitami peryferyjnymi: `QB1 (0)`, `QB2 (1)`, `QB4 (3)` oraz `QB5 (4)`.

<img width="526" height="509" alt="image" src="https://github.com/user-attachments/assets/3ea366b7-4f36-4d0b-a787-1551f3c4bfc5" />

- **Wariant `HUB+Peryferyjne` (dopasowany do topologii, `0 SWAP`):** Graf oddziaływań dwukubitowych obwodu EQRNG jest izomorficzny z topologią gwiazdy procesora Odra 5. Przypisując kubit kontrolny na stałe do centralnego kubitu `QB3` (indeks `2`), każdy obwód (3-, 4- i 5-kubitowy) kompiluje się na natywne bramki procesora (`r`/`prx` oraz `cz`) z **zerowym narzutem bramek `SWAP` (`0 SWAP`)**, minimalizując głębokość obwodu (5–7) i błędy dekoherencji.
- **Wariant `Peryferyjne` (brak dopasowania topologicznego, `1 SWAP`):** Wymuszenie startowej alokacji kubitu kontrolnego na jednym z kubitów peryferyjnych (`QB1`, `QB2`, `QB4` lub `QB5`) w czterech konfiguracjach `P1–P4` powoduje, że transpilator (`SabreSwap`) musi wstawić **1 fizyczną bramkę `SWAP` (+3 natywne bramki `cz`)**, aby przetransportować stan kubitu kontrolnego do centralnego węzła `QB3`. Wydłuża to obwód niemal dwukrotnie (głębokość 11–14) i pozwala eksperymentalnie zmierzyć wpływ routingu na wzrost QBER.

---

## 2. Struktura repozytorium i architektura projektu

```text
EQRNG/
├── HUB+Peryferyjne/               # Wariant zoptymalizowany pod topologię gwiazdy (0 SWAP, cel na QB3)
│   ├── 3Qbits/                    # Skrypty, checkpointy, wykresy i wyniki NIST dla 3 kubitów (k=2)
│   ├── 4Qbits/                    # Skrypty, checkpointy, wykresy i wyniki NIST dla 4 kubitów (k=3)
│   ├── 5Qbits/                    # Skrypty, checkpointy, wykresy i wyniki NIST dla 5 kubitów (k=4)
│   ├── FeatureMap.ipynb           # Wizualizacja mapy połączeń Odra 5 oraz obwodów 3Q / 4Q / 5Q
│   ├── odra5_topology_map.png     # Mapa połączeń (Coupling Map) procesora IQM Odra 5
│   ├── 3Qbits_Topologia.png       # Schemat obwodu EQRNG dla 3 kubitów (Q2 = QB3 w centrum)
│   ├── 4Qbits_Topologia.png       # Schemat obwodu EQRNG dla 4 kubitów (Q2 = QB3 w centrum)
│   └── 5Qbits_Topologia.png       # Schemat obwodu EQRNG dla 5 kubitów (Q2 = QB3 w centrum)
└── Peryferyjne/                   # Eksperyment porównawczy bez dopasowania topologii (1 SWAP, P1–P4)
    ├── 3Qbits/                    # 4 konfiguracje peryferyjne P1–P4 dla 3 kubitów (po 1,3 mln shots)
    ├── 4Qbits/                    # 4 konfiguracje peryferyjne P1–P4 dla 4 kubitów (po 1,3 mln shots)
    └── 5Qbits/                    # 4 konfiguracje peryferyjne P1–P4 dla 5 kubitów (po 1,3 mln shots)
```

Projekt opiera się na trzech głównych komponentach programowych:

- **`FeatureMap.ipynb` / wizualizator topologii** – notatnik generujący mapę połączeń (*Coupling Map*) procesora IQM Odra 5 (`odra5_topology_map.png`) oraz schematy obwodów logicznych i transpilowanych dla $n \in \{3, 4, 5\}$ kubitów z kubitem `QB3` w centrum.
- **`eqrng_stage1.py` (Etap 1 – Akwizycja kwantowa na QPU)** – skrypt łączący się z serwerem IQM Odra 5, wykonujący obwody w paczkach po `10 000` strzałów (*shots*) aż do zebrania `1 300 000` surowych pomiarów (zarówno w wariancie `HUB+Peryferyjne`, jak i w konfiguracjach `Peryferyjne` z wymuszonym `initial_layout`), przeprowadzający lokalną post-selekcję XOR (obliczenie QBER) i zapisujący czyste strumienie bitowe na dysku.
- **`eqrng_stage2.py` (Etap 2 – Walidacja, post-processing i certyfikacja NIST)** – wektorowy silnik analityczny weryfikujący niezależność informacyjną ciągów, obliczający entropię wzorców $m$-bitowych, realizujący ekstrakcję entropii (Von Neumann, XOR-folding, SHA-256), uruchamiający baterię 12 testów NIST SP 800-22 i eksportujący certyfikowane ziarna dla algorytmów PQC (ML-KEM) oraz AES-256.

---

## 3. Etap 1: Generacja kwantowa, filtracja XOR i akwizycja odporna na awarie

Ze względu na ograniczenia czasowe kolejek QPU oraz zjawisko dryfu kalibracji kubitów nadprzewodzących, akwizycja ponad miliona pomiarów w Etapie 1 została zaprojektowana w architekturze odpornej na błędy (*Fault-Tolerant Batching*):

1. **Autoryzacja i transpilacja:** Skrypt pobiera token dostępowy z pliku `token.env`, łączy się z backendem `ODRA5 IQM Spark` poprzez bibliotekę `qiskit-iqm` i transpiluje obwód:
   - w folderze **`HUB+Peryferyjne/`** z `optimization_level=3` i przypisaniem kubitu docelowego do centralnego `QB3` (`0 SWAP`),
   - w folderze **`Peryferyjne/`** z `layout_method='trivial'`, `routing_method='sabre'` oraz `optimization_level=1`, wymuszając startową alokację kubitu docelowego na obrzeżu gwiazdy (`1 SWAP`).
2. **Podział na paczki i kolejkowanie (*Polling & Retry*):** Zadanie główne (`1 300 000` strzałów na przebieg) dzielone jest na 130 paczek po `10 000` *shots*. Każda paczka jest monitorowana w kolejce serwera (`job.status()`). W razie chwilowego zaniku połączenia internetowego lub błędu serwera skrypt automatycznie odnawia sesję i ponawia paczkę bez utraty danych.
3. **Odzyskiwanie stanu (*Checkpointing & State Recovery*):** Po każdej paczce bity są natychmiast dopisywane do plików z wymuszeniem zrzutu buforów dyskowych (`os.fsync`), a stan eksperymentu (liczba ukończonych paczek, słownik zliczeń `counts`, `calibration_set_id`, skumulowany QBER) trafia atomowo do pliku `eqrng_checkpoint.json`. W przypadku przerwania pracy skrypt po ponownym uruchomieniu wyrównuje długość plików i wznawia obliczenia dokładnie od następnej paczki.
4. **Dekodowanie *little-endian* i lokalna post-selekcja XOR:** Dla każdego pojedynczego pomiaru z pamięci QPU (`job_result.get_memory()`) sprawdzany jest warunek parzystości XOR:
   - **Stany poprawne** ($2^{n-1}$ stanów spełniających regułę XOR, np. dla 3 kubitów: `000`, `011`, `101`, `110`) są akceptowane i dopisywane do odpowiednich plików bitowych (`sq1_public.txt`, `sq2_secret.txt`, ...).
   - **Stany zakazane** ($2^{n-1}$ stanów nieparzystych łamiących regułę XOR wskutek błędów bramek `CZ`, relaksacji podłużnej $T_1$ lub błędów odczytu detektora) są odrzucane, a ich odsetek definiuje sprzętowy wskaźnik błędów **QBER (Quantum Bit Error Rate)**.

---

## 4. Etap 2: Walidacja entropii, post-processing i certyfikacja statystyczna

Skrypt `eqrng_stage2.py` przetwarza wygenerowane w Etapie 1 pliki bitowe (ponad `1,14–1,21 mln` bitów na ciąg) w czasie ~6 sekund dzięki pełnej wektoryzacji w bibliotece `NumPy`. Analiza przebiega w 6 modułach:

### Moduł 1: Weryfikacja reguły XOR, niezależność par ciągów i kasowanie ciągu kontrolnego
- Wektorowe sprawdzenie tożsamości XOR we wszystkich $n$ kombinacjach (wymagane `0` niezgodności na całej długości ponad 1,1 mln bitów).
- Obliczenie dla wszystkich par ciągów $(S_{Q_i}, S_{Q_j})$:
  1. **Znormalizowanej odległości Hamminga** (oczekiwana wartość idealna: `0,50000`, oznaczająca różnicę na dokładnie połowie pozycji bitowych).
  2. **Współczynnika korelacji liniowej Pearsona $r$** (oczekiwana wartość: `0,00000`).
  3. **Informacji wzajemnej Shannona $I(X;Y)$** wyrażonej w bitach oraz statystyki $G$-testu niezależności.
- **Krok bezpieczeństwa protokołu:** Wyzerowanie ciągu kontrolnego w pamięci RAM (`sq_ctrl.fill(0)`, `del sq_ctrl`) oraz – przy fladze `--shred-sq3` – nadpisanie zerami i usunięcie pliku kontrolnego z dysku.

### Moduł 2: Analiza entropii i rozkładu wzorców $m$-bitowych
- Podział ciągów $S_{Q_1}$ oraz $S_{Q_2}$ na nienachodzące bloki o długości $m \in \{1, 2, 3, 4, 8\}$ bitów.
- Wyznaczenie empirycznych prawdopodobieństw $p_i$ każdego z $2^m$ wzorców oraz obliczenie:
  - **Entropii Shannona na 1 bit:** $H_1 = -\frac{1}{m} \sum_{i=0}^{2^m-1} p_i \log_2(p_i)$ (ideał: `1,000000`).
  - **Min-entropii na 1 bit:** $H_\infty = -\frac{1}{m} \log_2(\max_i p_i)$ – miary określającej nieprzewidywalność najbardziej prawdopodobnego wzorca.
- Błędu średniokwadratowego (**RMSE**) względem rozkładu idealnego ($1/2^m$) oraz pomiędzy ciągiem publicznym a tajnym.

### Moduł 3: Post-processing (Debiasing / Ekstrakcja entropii)
W nadprzewodzących kubitach transmonowych naturalny proces relaksacji energetycznej (czas $T_1$) powoduje niewielką asymetrię (bias) faworyzującą stan `00...0`. Skrypt implementuje trzy metody post-processingu:

1. **Korektor von Neumanna (*Von Neumann Debiasing*):** Dzieli ciąg na nienachodzące pary; zamienia `01` $\to$ `0`, `10` $\to$ `1`, a `00` i `11` odrzuca. Eliminuje asymetrię pierwszego rzędu, redukując długość ciągu do ~25% (~285–303 tys. bitów).
2. **Ekstraktor XOR-folding (2:1):** Wykonuje operację XOR na sąsiednich parach bitów. Skraca ciąg o połowę (~572–606 tys. bitów), zachowując liniową regułę parzystości XOR i kwadratowo tłumiąc początkowy bias ($\epsilon_{\text{out}} = 2\epsilon^2$).
3. **Kryptograficzny kondycjoner SHA-256 (512 → 256 bitów):** Kompresuje surowe bloki 512-bitowe do 256-bitowych bloków klucza o pełnej entropii (funkcja `sha256_condition`). W Module 3 raportowane są wyłącznie jego podstawowe metryki entropii (wariant ten jest celowo pomijany w testach NIST SP 800-22 w Module 5), natomiast w Module 6 (`export_key`) służy do wygenerowania finalnych plików `eqrng_certified_key.bin` oraz `eqrng_seed_pqc.hex`.
---

## 5. Szczegółowy opis zaimplementowanych testów NIST SP 800-22

W Module 4 i 5 zaimplementowano wektorowo **12 testów statystycznych ze standardu NIST SP 800-22** przy poziomie istotności $\alpha = 0,01$ (poziom ufności 99%).

| Nr | Nazwa testu NIST SP 800-22 | Na czym polega test i jaką wadę wykrywa? | Warunek zaliczenia |
| --- | --- | --- | --- |
| **1** | **Frequency (Monobit) Test** | Bada proporcję zer i jedynek w całym ciągu. Wykrywa globalny bias (np. sprzętowy defekt faworyzujący dany stan). | $p \ge 0,01$ |
| **2** | **Frequency Test within a Block** | Bada lokalne proporcje w blokach 128-bitowych. Wykrywa dryf kalibracji procesora w czasie. | $p \ge 0,01$ |
| **3** | **Runs Test** | Zlicza serie identycznych bitów pod rząd. Wykrywa zbyt wolne lub zbyt szybkie oscylacje między stanami. | $p \ge 0,01$ |
| **4** | **Longest Run of Ones in a Block** | Szuka najdłuższej serii jedynek w blokach. Wykrywa chwilowe „zacięcia” lub lokalne skupiska stanów wzbudzonych. | $p \ge 0,01$ |
| **5** | **Binary Matrix Rank Test** | Bada rząd macierzy binarnych nad $\text{GF}(2)$. Wykrywa ukryte liniowe zależności algebraiczne (np. dla LFSR). | $p \ge 0,01$ |
| **6** | **Discrete Fourier Transform (Spectral)** | Przekształca ciąg za pomocą FFT. Wykrywa okresowe zakłócenia, np. przydźwięk sieciowy. | $p \ge 0,01$ |
| **7** | **Non-overlapping Template Matching** | Szuka określonego 9-bitowego wzorca (skoki co okno). Wykrywa anomalie w wielobitowych sekwencjach. | $p \ge 0,01$ |
| **8** | **Overlapping Template Matching** | Zlicza wystąpienia wzorca z samych jedynek (skoki co 1 bit). Wykrywa wady w częstości długich serii stanów wzbudzonych. | $p \ge 0,01$ |
| **9** | **Serial Test** | Cyklicznie bada częstości występowania wszystkich słów $m$-bitowych. Wykrywa nierównomierność wzorców przejść. | $p_1, p_2 \ge 0,01$ |
| **10** | **Approximate Entropy (ApEn) Test** | Porównuje wystąpienia wzorców $m$ oraz $m+1$ bitowych. Wykrywa przewidywalność kolejnego bitu. | $p \ge 0,01$ |
| **11** | **Cumulative Sums** | Traktuje ciąg jako jednowymiarowe błądzenie losowe. Bada maksymalne wychylenie od zera. | $p_{\text{fwd}}, p_{\text{bwd}} \ge 0,01$ |
| **12** | **Random Excursions Variant Test** | Bada cykle błądzenia losowego wokół zera (odwiedziny w stanach od -9 do +9). Wykrywa odstępstwa w skali makroskopowej. | $p_{\min} \ge 0,01$ |

### Analiza wielosekwencyjna ($K = 100$ podciągów)

Oprócz analizy strumieniowej, wygenerowane ciągi dzielone są na $K = 100$ podciągów. Zgodnie z NIST SP 800-22 weryfikowane są dwa kryteria:
1. **Proporcja zaliczonych podciągów:** Minimum **96,02%** podciągów musi uzyskać wynik $p \ge 0,01$.
2. **Jednorodność rozkładu wartości $p$:** Wartości $p$ testowane są testem $\chi^2$ (rozkład jednostajny, wymóg: $p_{\text{jednorodności}} \ge 0,0001$).

---

## 6. Wyniki eksperymentalne dla 3, 4 i 5 kubitów (`HUB+Peryferyjne` vs `Peryferyjne`)

Łącznie na procesorze kwantowym IQM Odra 5 wykonano **19 500 000 surowych pomiarów (*shots*)**: 3 główne serie pomiarowe po `1 300 000` strzałów w wariancie zoptymalizowanym (`HUB+Peryferyjne`, `3 900 000` pomiarów) oraz 12 serii porównawczych po `1 300 000` strzałów (`P1–P4` dla 3, 4 i 5 kubitów w katalogu `Peryferyjne`, `15 600 000` pomiarów).

### 6.1. Wariant zoptymalizowany pod topologię gwiazdy (`HUB+Peryferyjne`, 0 SWAP)

| Parametr eksperymentalny | Wariant 3-kubitowy ($k=2$) | Wariant 4-kubitowy ($k=3$) | Wariant 5-kubitowy ($k=4$) |
| --- | --- | --- | --- |
| **Liczba surowych pomiarów (shots)** | 1 300 000 | 1 300 000 | 1 300 000 |
| **Liczba bramek dwukubitowych CZ** | 2 (cel: `QB3`) | 3 (cel: `QB3`) | 4 (cel: `QB3`) |
| **Liczba bramek SWAP po transpilacji** | **0** | **0** | **0** |
| **Głębokość obwodu (depth)** | **5** | **6** | **7** |
| **Odrzucone stany błędne (naruszenia XOR)** | 87 791 | 124 709 | 155 780 |
| **Poziom błędów sprzętowych (QBER)** | **6,75%** | **9,59%** | **11,98%** |
| **Poprawne bity w każdym ciągu** | **1 212 209** | **1 175 291** | **1 144 220** |
| **Liczba uzyskanych tajnych ciągów ($n-2$)** | 1 ($S_{Q_2}$) | 2 ($S_{Q_2}, S_{Q_3}$) | 3 ($S_{Q_2}, S_{Q_3}, S_{Q_4}$) |
| **Łączny uzysk tajnych bitów klucza** | **1 212 209 bitów** | **2 350 582 bitów (+93,9%)** | **3 432 660 bitów (+183,2%)** |
| **Testy NIST po korekcji Von Neumanna** | **12/12 PASS** | **12/12 PASS** | **12/12 PASS** |
| **Testy NIST po XOR-foldingu (wielosekw., $S_{Q_2}$)** | **11/11 PASS (100%)** | **11/11 PASS (100%)** | **11/11 PASS (100%)** |

### 6.2. Wpływ braku dopasowania do topologii (`HUB+Peryferyjne` vs `Peryferyjne`, 0 SWAP vs 1 SWAP)

Dla każdego wariantu ($3Q$, $4Q$, $5Q$) przetestowano 4 konfiguracje peryferyjne (`P1–P4`), w których kubit kontrolny nie startował na centralnym węźle `QB3`:

| Wariant układu | Bramki SWAP (natywne CZ) | Głębokość obwodu | QBER `HUB+Peryferyjne` (0 SWAP) | QBER `Peryferyjne` średni $\pm s$ *(zakres min–max)* | Średnia zmiana $\Delta\text{QBER} \pm s$ *(min–max)* | Wzrost względny błędów |
| --- | --- | --- | --- | --- | --- | --- |
| **3 kubity (3Q)** | **0 $\to$ 1 SWAP** (2 $\to$ 5 CZ) | 5 $\to$ 11 | **6,75%** | **12,20% $\pm$ 3,78 p.p.** *(10,12%–17,87%)* | **+5,45 $\pm$ 3,78 p.p.** *(+3,37 do +11,12 p.p.)* | **+80,6%** |
| **4 kubity (4Q)** | **0 $\to$ 1 SWAP** (3 $\to$ 6 CZ) | 6 $\to$ 12 | **9,59%** | **18,73% $\pm$ 3,84 p.p.** *(13,46%–22,67%)* | **+9,13 $\pm$ 3,84 p.p.** *(+3,86 do +13,08 p.p.)* | **+95,2%** |
| **5 kubitów (5Q)** | **0 $\to$ 1 SWAP** (4 $\to$ 7 CZ) | 7 $\to$ 13–14 | **11,98%** | **14,99% $\pm$ 0,75 p.p.** *(14,36%–16,08%)* | **+3,01 $\pm$ 0,75 p.p.** *(+2,37 do +4,10 p.p.)* | **+25,1%** |

### Kluczowe wnioski:
1. **Liniowe skalowanie QBER przy dopasowaniu do topologii gwiazdy:** W wariancie `HUB+Peryferyjne` dołączenie kolejnego kubitu i bramki `CZ` zwiększa QBER średnio o **~2,61 p.p.** Poziom błędów nawet dla 5 kubitów (`11,98%`) utrzymuje się poniżej granicy certyfikacji CHSH ($\approx 14,6\%$).
2. **Koszt braku dopasowania topologicznego (`Peryferyjne`):** Na procesorze o topologii gwiazdy alokacja peryferyjna wymusza wstawienie 1 bramki `SWAP` (+3 bramki `CZ`), niemal podwajając głębokość obwodu i podnosząc QBER o **+3,01 do +9,13 p.p.** (względnie o +25% do +95% więcej błędów). W wariancie 5-kubitowym wypycha to średni QBER (`14,99%`) powyżej granicy CHSH.
3. **Prawie trzykrotny wzrost produktywności (+183,2%):** Przejście z 3 na 5 kubitów w wariancie `HUB+Peryferyjne` zwiększa produkcję tajnego materiału klucza z `1,21 mln` do **`3,43 mln` bitów**, jednocześnie trzykrotnie skracając średni czas publicznego testowania na 1 tajny ciąg ($T_0 / 3$).
4. **Skuteczność debiasingu:** Mimo zjawiska relaksacji $T_1$, metody post-processingu bezhaszującego (Von Neumann, XOR-folding) niwelują początkową asymetrię, pozwalając ciągom osiągnąć **100% zdawalności testów NIST SP 800-22**.

---

## 7. Struktura plików wyjściowych i eksport kluczy do PQC / AES

- **Strumienie bitowe:** `sq1_public.txt`, `sq2_secret.txt` (oraz kolejne tajne dla $n=4,5$), `sq_control.txt` (usuwany w Kroku 7), `eqrng_checkpoint.json`.
- **Wykresy analityczne (300 DPI):** Mapa topologii, schematy obwodów, histogram stanów (A–D / A–H / A–P), rozkład wzorców 1–3-bitowych, wykres logarytmiczny wartości $p$ (NIST), wykresy autokorelacji i korelacji wzajemnej.
- **Tabele i raporty:** Zestawienie `.csv`, tabela do `.tex` oraz raport `.json`.
- **Materiał kryptograficzny:**
  - `eqrng_certified_key.bin` – klucz po kondycjonowaniu SHA-256 (odpowiednio `73,97 KB` dla 3Q, `143,44 KB` dla 4Q oraz `209,44 KB` dla 5Q) gotowy do szyfrowania **OTP** lub **AES-256-GCM** (do `6 702` kluczy 256-bitowych w 5Q).
  - `eqrng_seed_pqc.hex` – 512-bitowe ziarno dla post-kwantowego algorytmu kratowego **ML-KEM-768 (CRYSTALS-Kyber)** (do `3 351` pełnych ziaren w 5Q).

---

# Entangled Quantum Random Number Generator (EQRNG) on IQM Odra 5 Processor (3, 4, and 5 Qubits)

Comprehensive implementation and experimental validation of an **Entangled Quantum Random Number Generator (EQRNG)** with public randomness certification on the superconducting quantum processor **IQM Odra 5 (`ODRA5 IQM Spark`)** located at Wrocław University of Science and Technology. The repository includes both the **star-topology-optimized configuration (`HUB+Peryferyjne`, 0 SWAP gates)** and a comparative ablation study measuring the **hardware penalty of topology mismatch (`Peryferyjne`, 1 SWAP gate)**. This project was developed as part of an engineering thesis focused on hybrid security architectures combining quantum technologies (QRNG/EQRNG, QKD, QSDC) with post-quantum cryptography (PQC).

The theoretical foundation is based on the protocol proposed by Prof. Janusz Jacak's team:
> J. E. Jacak, W. A. Jacak, W. A. Donderowicz, L. Jacak, *"Quantum random number generators with entanglement for public randomness testing"*, **Scientific Reports** 10, 164 (2020).

---

## Table of Contents (EN)
1. [Idea of the EQRNG Protocol and Adaptation to IQM Odra 5 Topology](#1-idea-of-the-eqrng-protocol-and-adaptation-to-iqm-odra-5-topology)
2. [Repository Structure and Project Architecture](#2-repository-structure-and-project-architecture)
3. [Stage 1: Quantum Generation, XOR Filtering, and Fault-Tolerant Acquisition](#3-stage-1-quantum-generation-xor-filtering-and-fault-tolerant-acquisition)
4. [Stage 2: Entropy Validation, Post-processing, and Statistical Certification](#4-stage-2-entropy-validation-post-processing-and-statistical-certification)
5. [Detailed Description of Implemented NIST SP 800-22 Tests](#5-detailed-description-of-implemented-nist-sp-800-22-tests)
6. [Experimental Results for 3, 4, and 5 Qubits (HUB+Peryferyjne vs Peryferyjne)](#6-experimental-results-for-3-4-and-5-qubits-hubperyferyjne-vs-peryferyjne)
7. [Output Files Structure and Key Export for PQC / AES](#7-output-files-structure-and-key-export-for-pqc--aes)

---

## 1. Idea of the EQRNG Protocol and Adaptation to IQM Odra 5 Topology

Classical quantum random number generators (QRNG) face a fundamental dilemma: to prove to an external auditor or recipient that the generated key possesses full entropy and passes rigorous statistical tests (e.g., NIST SP 800-22), the bitstream must be revealed, which automatically destroys its secrecy.

The **EQRNG** protocol solves this problem using multi-qubit quantum entanglement:
1. Prepare a register of $n = k + 1$ qubits ($n \in \{3, 4, 5\}$), where $n-1$ information qubits are placed into a uniform superposition using Hadamard gates ($H$), and then entangled via $n-1$ $\text{CNOT}$ ($\text{CX}$) gates with one common **control (target) qubit**.
2. A multi-qubit entangled state is formed, representing a superposition of $2^{n-1}$ basis states with an even bit sum:
   $$\vert\Psi_n\rangle = \frac{1}{2^{(n-1)/2}} \sum_{x_1 \oplus x_2 \oplus \dots \oplus x_n = 0} \vert x_1 x_2 \dots x_n\rangle$$
3. After performing a series of measurements, we obtain $n$ bitstreams $(S_{Q_1}, S_{Q_2}, \dots, S_{Q_n})$ inherently bound by a multi-qubit XOR parity rule:
   $$S_{Q_{ctrl}} = \bigoplus_{i \neq ctrl} S_{Q_i}$$
4. **Role division after XOR parity verification:**
   - **Public string ($S_{Q_1}$):** published and subjected to a full battery of NIST SP 800-22 statistical tests by any external verifier.
   - **Control string ($S_{Q_{ctrl}}$):** after local XOR verification and rejection of hardware errors, it is **permanently zeroed and deleted from memory** (`del`).
   - **Secret key strings ($n-2$ independent strings):** the remaining strings constitute ready-to-use, secret cryptographic material. Because the control string is destroyed, knowledge of the public string $S_{Q_1}$ reveals zero information about the secret keys ($I(S_{Q_1}; S_{Q_{sec}}) = 0$), while quantum entanglement guarantees they share the same high entropy. Moreover, in an $n$-qubit setup, a single test of $S_{Q_1}$ simultaneously certifies **$n-2$ secret strings** (1 for 3 qubits, 2 for 4 qubits, and 3 for 5 qubits), reducing the average testing time per secret string to $T_{\text{avg}} = T_0 / (n - 2)$.

### Adaptation to the Star Topology of IQM Odra 5 (`HUB+Peryferyjne` vs `Peryferyjne`)
The **IQM Odra 5** chip comprises 9 superconducting transmon elements: **5 computational qubits** (`QB1`–`QB5`, indexed `0`–`4`) and **4 tunable couplers** arranged in a **star topology**. The central hub qubit is **`QB3` (physical index `2`)**, directly coupled to four peripheral qubits: `QB1 (0)`, `QB2 (1)`, `QB4 (3)`, and `QB5 (4)`.

<img width="526" height="509" alt="image" src="https://github.com/user-attachments/assets/3ea366b7-4f36-4d0b-a787-1551f3c4bfc5" />

- **`HUB+Peryferyjne` (Topology-Aligned, `0 SWAP`):** The two-qubit interaction graph of the EQRNG circuit is isomorphic to the star topology of Odra 5. By assigning the target/control qubit strictly to the central `QB3` (index `2`), every circuit (3-, 4-, and 5-qubit) compiles down to native gates (`r`/`prx` and `cz`) with **zero `SWAP` gate overhead (`0 SWAP`)**, minimizing circuit depth (5–7) and decoherence errors.
- **`Peryferyjne` (Topology-Mismatch Benchmark, `1 SWAP`):** Forcing the initial allocation of the target/control qubit onto a peripheral qubit (`QB1`, `QB2`, `QB4`, or `QB5`) across four layouts (`P1–P4`) forces the transpiler (`SabreSwap`) to insert **1 physical `SWAP` gate (+3 native `cz` gates)** to transport the target qubit onto the central `QB3` hub. This nearly doubles circuit depth (11–14) and empirically quantifies the impact of SWAP routing on QBER.

---

## 2. Repository Structure and Project Architecture

```text
EQRNG/
├── HUB+Peryferyjne/               # Star-topology-aligned experiments (0 SWAP, target on QB3)
│   ├── 3Qbits/                    # Scripts, checkpoints, plots, and NIST results for 3 qubits (k=2)
│   ├── 4Qbits/                    # Scripts, checkpoints, plots, and NIST results for 4 qubits (k=3)
│   ├── 5Qbits/                    # Scripts, checkpoints, plots, and NIST results for 5 qubits (k=4)
│   ├── FeatureMap.ipynb           # Coupling map & 3Q / 4Q / 5Q circuit visualizer notebook
│   ├── odra5_topology_map.png     # Coupling map diagram of IQM Odra 5
│   ├── 3Qbits_Topologia.png       # 3-qubit EQRNG circuit diagram (Q2 = QB3 hub)
│   ├── 4Qbits_Topologia.png       # 4-qubit EQRNG circuit diagram (Q2 = QB3 hub)
│   └── 5Qbits_Topologia.png       # 5-qubit EQRNG circuit diagram (Q2 = QB3 hub)
└── Peryferyjne/                   # Topology-mismatch ablation study (1 SWAP, P1–P4 layouts)
    ├── 3Qbits/                    # 4 peripheral layouts P1–P4 for 3 qubits (1.3M shots each)
    ├── 4Qbits/                    # 4 peripheral layouts P1–P4 for 4 qubits (1.3M shots each)
    └── 5Qbits/                    # 4 peripheral layouts P1–P4 for 5 qubits (1.3M shots each)
```

The project consists of three main software components:

- **`FeatureMap.ipynb` / Topology Visualizer** – Generates the Coupling Map of the IQM Odra 5 processor (`odra5_topology_map.png`) and logical/transpiled circuit diagrams for $n \in \{3, 4, 5\}$ qubits with `QB3` in the center.
- **`eqrng_stage1.py` (Stage 1 – Quantum Acquisition on QPU)** – Connects to the IQM Odra 5 server, executes circuits in batches of `10,000` shots until `1,300,000` raw measurements are collected (for both `HUB+Peryferyjne` and `Peryferyjne` layouts), performs local XOR post-selection (calculating QBER), and saves clean bitstreams to disk.
- **`eqrng_stage2.py` (Stage 2 – Validation, Post-processing, and NIST Certification)** – Vectorized analytical engine that verifies information independence of the strings, calculates $m$-bit pattern entropy, performs entropy extraction (Von Neumann, XOR-folding, SHA-256), runs a battery of 12 NIST SP 800-22 tests, and exports certified seeds for PQC algorithms (ML-KEM) and AES-256.

---

## 3. Stage 1: Quantum Generation, XOR Filtering, and Fault-Tolerant Acquisition

Due to QPU queue time constraints and calibration drift inherent to superconducting qubits, the acquisition of over a million measurements per run in Stage 1 uses a **Fault-Tolerant Batching** architecture:

1. **Authorization and Transpilation:** Fetches the access token from `token.env`, connects to the `ODRA5 IQM Spark` backend via `qiskit-iqm`, and transpiles the circuit:
   - in **`HUB+Peryferyjne/`** with `optimization_level=3` and the target qubit placed on central `QB3` (`0 SWAP`),
   - in **`Peryferyjne/`** with `layout_method='trivial'`, `routing_method='sabre'`, and `optimization_level=1`, enforcing peripheral target allocation (`1 SWAP`).
2. **Batching and Polling (*Polling & Retry*):** The main task (`1,300,000` shots per run) is split into 130 batches of `10,000` shots. Each batch is monitored in the server queue (`job.status()`). In case of a temporary network drop or server error, the script automatically renews the session and retries the batch without data loss.
3. **State Recovery (*Checkpointing*):** After each batch, bits are immediately appended to files with forced disk flushing (`os.fsync`), and the experiment state (completed batches, `counts` dictionary, `calibration_set_id`, cumulative QBER) is atomically written to `eqrng_checkpoint.json`. Upon restart after interruption, file lengths are synchronized and execution resumes seamlessly.
4. **Little-endian Decoding & Local XOR Post-selection:** For every single shot retrieved from QPU memory (`job_result.get_memory()`), the XOR parity condition is evaluated:
   - **Valid states** ($2^{n-1}$ even-parity states satisfying the XOR rule, e.g., `000`, `011`, `101`, `110` for 3 qubits) are accepted and appended to their respective bitstream files (`sq1_public.txt`, `sq2_secret.txt`, etc.).
   - **Forbidden states** ($2^{n-1}$ odd-parity states breaking the XOR rule due to `CZ` gate errors, $T_1$ longitudinal relaxation, or readout errors) are rejected. Their percentage defines the hardware **QBER (Quantum Bit Error Rate)**.

---

## 4. Stage 2: Entropy Validation, Post-processing, and Statistical Certification

The `eqrng_stage2.py` script processes the Stage 1 bitstreams (over `1.14–1.21 million` bits per string) in ~6 seconds using full `NumPy` vectorization across 6 modules:

### Module 1: XOR Verification, Pair Independence, and Control String Deletion
- Vectorized verification of the XOR identity across all $n$ combinations (strictly requiring `0` mismatches over >1.1M bits).
- Calculation for all string pairs $(S_{Q_i}, S_{Q_j})$:
  1. **Normalized Hamming distance** (ideal target: `0.50000`).
  2. **Pearson's linear correlation coefficient $r$** (ideal target: `0.00000`).
  3. **Shannon mutual information $I(X;Y)$** in bits and $G$-test of independence.
- **Protocol Security Step:** Zeroing the control string in RAM (`sq_ctrl.fill(0)`, `del sq_ctrl`) and—with `--shred-sq3`—physically overwriting and deleting the control file from disk.

### Module 2: Entropy Analysis and $m$-bit Pattern Distribution
- Dividing strings $S_{Q_1}$ and $S_{Q_2}$ into non-overlapping blocks of length $m \in \{1, 2, 3, 4, 8\}$ bits.
- Determining empirical probabilities $p_i$ for each of the $2^m$ patterns and calculating:
  - **Shannon entropy per bit:** $H_1 = -\frac{1}{m} \sum_{i=0}^{2^m-1} p_i \log_2(p_i)$ (ideal: `1.000000`).
  - **Min-entropy per bit:** $H_\infty = -\frac{1}{m} \log_2(\max_i p_i)$ – defining the unpredictability of the most likely pattern.
- Root Mean Square Error (**RMSE**) against the ideal uniform distribution ($1/2^m$) and between the public and secret strings.

### Module 3: Post-processing (Debiasing / Entropy Extraction)
In superconducting transmon qubits, natural $T_1$ energy relaxation from $|1\rangle$ to $|0\rangle$ introduces a slight bias favoring the `00...0` ground state. The script implements three post-processing methods:

1. **Von Neumann Debiasing:** Maps non-overlapping pairs `01` $\to$ `0`, `10` $\to$ `1`, and discards `00` and `11`. Eliminates first-order bias completely while keeping ~25% of input bits (~285–303k bits).
2. **XOR-folding Extractor (2:1):** Computes XOR over adjacent bit pairs. Retains exactly 50% of bits (~572–606k bits), preserves the linear EQRNG XOR parity rule across streams, and quadratically suppresses bias ($\epsilon_{\text{out}} = 2\epsilon^2$).
3. **SHA-256 Cryptographic Conditioner (512 → 256 bits):** Compresses raw 512-bit blocks into full-entropy 256-bit key blocks (the `sha256_condition` function). In Module 3, only its basic entropy metrics are reported (this variant is intentionally omitted from the NIST SP 800-22 tests in Module 5), whereas in Module 6 (`export_key`), it is used to generate the final `eqrng_certified_key.bin` and `eqrng_seed_pqc.hex` files.

---

## 5. Detailed Description of Implemented NIST SP 800-22 Tests

Modules 4 and 5 implement **12 vectorized statistical tests from NIST SP 800-22** at a significance level of $\alpha = 0.01$ (99% confidence level).

| # | NIST SP 800-22 Test Name | Description & Detected Flaw | Pass Condition |
| --- | --- | --- | --- |
| **1** | **Frequency (Monobit) Test** | Evaluates the global proportion of zeros and ones. Detects global bias (e.g., hardware defect favoring a specific state). | $p \ge 0.01$ |
| **2** | **Frequency Test within a Block** | Examines local proportions in 128-bit blocks. Detects calibration drift over time. | $p \ge 0.01$ |
| **3** | **Runs Test** | Counts continuous runs of identical bits. Detects excessively fast or slow oscillations between states. | $p \ge 0.01$ |
| **4** | **Longest Run of Ones in a Block** | Finds the longest contiguous run of ones in blocks. Detects temporary detector "stuttering" or local clusters of excited states. | $p \ge 0.01$ |
| **5** | **Binary Matrix Rank Test** | Checks the rank of binary matrices over $\text{GF}(2)$. Detects hidden linear algebraic dependencies (characteristic of LFSRs). | $p \ge 0.01$ |
| **6** | **Discrete Fourier Transform (Spectral)** | Analyzes the string in the frequency domain via FFT. Detects periodic interference (e.g., power grid hum). | $p \ge 0.01$ |
| **7** | **Non-overlapping Template Matching** | Searches for a specific 9-bit pattern (skipping by block window). Detects anomalies in multi-bit sequences. | $p \ge 0.01$ |
| **8** | **Overlapping Template Matching** | Counts overlapping occurrences of an all-ones pattern (shifting by 1 bit). Detects flaws in the frequency of long excited-state runs. | $p \ge 0.01$ |
| **9** | **Serial Test** | Cyclically examines frequencies of all $m$-bit words. Detects unevenness in transition patterns. | $p_1, p_2 \ge 0.01$ |
| **10** | **Approximate Entropy (ApEn) Test** | Compares pattern frequencies of length $m$ vs $m+1$. Detects predictability of the next bit. | $p \ge 0.01$ |
| **11** | **Cumulative Sums** | Treats the string as a 1D random walk. Examines the maximum excursion from zero. | $p_{\text{fwd}}, p_{\text{bwd}} \ge 0.01$ |
| **12** | **Random Excursions Variant Test** | Analyzes random walk cycles around zero (visits to states -9 through +9). Detects macroscopic deviations from a true random walk. | $p_{\min} \ge 0.01$ |

### Multi-sequence Analysis ($K = 100$ sequences)

Beyond single-stream testing, sequences are partitioned into $K = 100$ independent sub-sequences evaluated under two NIST SP 800-22 criteria:
1. **Proportion of Passing Sequences:** At least **96.02%** of sub-sequences must achieve $p \ge 0.01$.
2. **Uniformity of p-values:** The p-values are binned into 10 intervals and tested with a $\chi^2$ uniformity test (requirement: $p_{\text{uniformity}} \ge 0.0001$).

---

## 6. Experimental Results for 3, 4, and 5 Qubits (`HUB+Peryferyjne` vs `Peryferyjne`)

A total of **19,500,000 raw measurements (shots)** were executed on the IQM Odra 5 QPU: 3 primary campaigns of `1,300,000` shots in the topology-aligned setup (`HUB+Peryferyjne`, `3,900,000` shots) and 12 comparative campaigns of `1,300,000` shots (`P1–P4` for 3, 4, and 5 qubits in `Peryferyjne`, `15,600,000` shots).

### 6.1. Star-Topology-Aligned Variant (`HUB+Peryferyjne`, 0 SWAP)

| Experimental Parameter | 3-qubit variant ($k=2$) | 4-qubit variant ($k=3$) | 5-qubit variant ($k=4$) |
| --- | --- | --- | --- |
| **Raw measurements (shots)** | 1,300,000 | 1,300,000 | 1,300,000 |
| **Number of two-qubit CZ gates** | 2 (target: `QB3`) | 3 (target: `QB3`) | 4 (target: `QB3`) |
| **SWAP gates after transpilation** | **0** | **0** | **0** |
| **Circuit depth** | **5** | **6** | **7** |
| **Rejected error states (XOR violations)** | 87,791 | 124,709 | 155,780 |
| **Hardware error rate (QBER)** | **6.75%** | **9.59%** | **11.98%** |
| **Valid bits per individual string** | **1,212,209** | **1,175,291** | **1,144,220** |
| **Yield of secret key strings ($n-2$)** | 1 ($S_{Q_2}$) | 2 ($S_{Q_2}, S_{Q_3}$) | 3 ($S_{Q_2}, S_{Q_3}, S_{Q_4}$) |
| **Total yield of secret key bits** | **1,212,209 bits** | **2,350,582 bits (+93.9%)** | **3,432,660 bits (+183.2%)** |
| **NIST Tests post Von Neumann debiasing** | **12/12 PASS** | **12/12 PASS** | **12/12 PASS** |
| **NIST Tests post XOR-folding (multi-seq, $S_{Q_2}$)** | **11/11 PASS (100%)** | **11/11 PASS (100%)** | **11/11 PASS (100%)** |

### 6.2. Topology Mismatch Penalty (`HUB+Peryferyjne` vs `Peryferyjne`, 0 SWAP vs 1 SWAP)

For each circuit size ($3Q$, $4Q$, $5Q$), four peripheral initial layouts (`P1–P4`) were measured where the target qubit did not start on the central `QB3` hub:

| Circuit Variant | SWAP Gates (Native CZ) | Circuit Depth | `HUB+Peryferyjne` QBER (0 SWAP) | `Peryferyjne` QBER Mean $\pm s$ *(Min–Max)* | Mean Shift $\Delta\text{QBER} \pm s$ *(Min–Max)* | Relative Error Increase |
| --- | --- | --- | --- | --- | --- | --- |
| **3 Qubits (3Q)** | **0 $\to$ 1 SWAP** (2 $\to$ 5 CZ) | 5 $\to$ 11 | **6.75%** | **12.20% $\pm$ 3.78 p.p.** *(10.12%–17.87%)* | **+5.45 $\pm$ 3.78 p.p.** *(+3.37 to +11.12 p.p.)* | **+80.6%** |
| **4 Qubits (4Q)** | **0 $\to$ 1 SWAP** (3 $\to$ 6 CZ) | 6 $\to$ 12 | **9.59%** | **18.73% $\pm$ 3.84 p.p.** *(13.46%–22.67%)* | **+9.13 $\pm$ 3.84 p.p.** *(+3.86 to +13.08 p.p.)* | **+95.2%** |
| **5 Qubits (5Q)** | **0 $\to$ 1 SWAP** (4 $\to$ 7 CZ) | 7 $\to$ 13–14 | **11.98%** | **14.99% $\pm$ 0.75 p.p.** *(14.36%–16.08%)* | **+3.01 $\pm$ 0.75 p.p.** *(+2.37 to +4.10 p.p.)* | **+25.1%** |

### Key Takeaways:
1. **Linear QBER Scaling on Star Topology:** In `HUB+Peryferyjne`, adding each successive peripheral qubit and `CZ` gate increases QBER by **~2.61 p.p.** Even at 5 qubits (`11.98%`), the error rate stays below the CHSH certification threshold ($\approx 14.6\%$).
2. **Hardware Cost of Topology Mismatch (`Peryferyjne`):** Peripheral target placement forces 1 `SWAP` gate (+3 `CZ` gates), nearly doubling circuit depth and raising QBER by **+3.01 to +9.13 p.p.** (+25% to +95% more rejected shots). At 5 qubits, this pushes the mean QBER (`14.99%`) above the CHSH threshold.
3. **Nearly Threefold Throughput Increase (+183.2%):** Expanding from 3 to 5 qubits in `HUB+Peryferyjne` boosts secret key yield from `1.21M` to **`3.43M` bits**, while reducing average public testing time per secret string by a factor of 3 ($T_0 / 3$).
4. **Debiasing Efficiency:** Despite $T_1$ relaxation, non-hashing post-processing methods (Von Neumann, XOR-folding) completely neutralize initial bias, yielding a **100% pass rate in the NIST SP 800-22 battery**.

---

## 7. Output Files Structure and Key Export for PQC / AES

- **Bitstreams:** `sq1_public.txt`, `sq2_secret.txt` (and subsequent secret files for $n=4,5$), `sq_control.txt` (deleted in Step 7), `eqrng_checkpoint.json`.
- **Analytical Plots (300 DPI):** Topology map, circuit diagrams, state histograms, 1–3-bit pattern distributions, logarithmic NIST p-value charts, autocorrelation and cross-correlation plots.
- **Tables and Reports:** `.csv` dataset, LaTeX `.tex` table, and a comprehensive `.json` report.
- **Cryptographic Material:**
  - `eqrng_certified_key.bin` – SHA-256 conditioned binary key (`73.97 KB` for 3Q, `143.44 KB` for 4Q, and `209.44 KB` for 5Q) ready for **OTP** or **AES-256-GCM** (up to `6,702` 256-bit keys in 5Q).
  - `eqrng_seed_pqc.hex` – Certified 512-bit entropy seed formatted in hex for the post-quantum lattice algorithm **ML-KEM-768 (CRYSTALS-Kyber)** (up to `3,351` full seeds in 5Q).
