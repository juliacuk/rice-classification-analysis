# 🌾 Analiza Morfologiczna i Klasyfikacja Odmian Ryżu (Gonen & Jasmine)

##  Cel Projektu
Głównym celem projektu jest przeprowadzenie kompleksowej analizy statystycznej oraz budowa modeli uczenia maszynowego w celu automatycznego rozróżniania dwóch odmian ryżu: **Gonen** oraz **Jasmine**. Analiza opiera się na cechach geometrycznych i morfologicznych pojedynczych ziaren pozyskanych drogą cyfrowego przetwarzania obrazu.
Dane zostały pozyskane z kaggla: https://www.kaggle.com/datasets/seymasa/rice-dataset-gonenjasmine

##  Metodologia i Przebieg Prac

### 1. Eksploracyjna Analiza Danych (EDA)
W pierwszym etapie dokonano weryfikacji jakości danych oraz analizy rozkładów zmiennych. Badaniu poddano cechy takie jak:
* **Area** (Pole powierzchni) i **Perimeter** (Obwód).
* **MajorAxisLength** oraz **MinorAxisLength** (Długość osi głównej i pomocniczej).
* **Eccentricity** (Mimośród/Ekscentryczność) – kluczowa dla określenia wydłużenia ziarna.
* **AspectRatio** – stosunek długości do szerokości.

### 2. Analiza Składowych Głównych (PCA)
Zastosowano algorytm PCA w celu redukcji wymiarowości danych przy zachowaniu maksymalnej wariancji informacji. 
* **Wynik:** Pierwsza główna składowa (PC1) okazała się kluczowa w separacji obu odmian. Analiza wykresów PCA potwierdziła wyraźne skupienia danych, co sugeruje wysoką wiarygodność cech morfologicznych jako predyktorów.

### 3. Klasyfikacja i Modelowanie
W projekcie zaimplementowano algorytmy klasyfikacji nadzorowanej. Wyniki wskazują, że:
* Cechy **MinorAxisLength**, **AspectRatio** oraz **Eccentricity** mają decydujący wpływ na trafność modelu.
* Modele wykazały bardzo niski poziom błędnej klasyfikacji, co pozwala na precyzyjne odróżnienie ryżu Jasmine od ryżu Gonen.

### 4. Klasteryzacja (Uczenie Nienadzorowane)
Przeprowadzono grupowanie danych, aby sprawdzić, czy algorytm jest w stanie samodzielnie wykryć naturalną strukturę zbioru bez znajomości etykiet (odmian). Wyniki klasteryzacji pokryły się w znacznym stopniu z rzeczywistymi odmianami, co potwierdza morfologiczną odrębność badanych grup ryżu.

##  Kluczowe Wnioski
1.  **Geometria ma znaczenie:** Ryż Jasmine charakteryzuje się znacznie większym wydłużeniem niż odmiana Gonen, co znajduje odzwierciedlenie w parametrach `AspectRatio` oraz `Eccentricity`.
2.  **Wysoka separowalność:** Dane morfologiczne są wystarczające do zbudowania niemal bezbłędnego automatycznego systemu segregacji odmian ryżu.
3.  **Skuteczność PCA:** Redukcja wymiarów pozwoliła na efektywną wizualizację różnic międzygatunkowych w przestrzeni 2D.

##  Wykorzystane Narzędzia
* **Język:** R
* **Środowisko:** RStudio
* **Raportowanie:** RMarkdown (generowanie interaktywnych plików HTML)
