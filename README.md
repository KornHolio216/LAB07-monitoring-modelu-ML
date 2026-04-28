# LAB07 - Monitoring modelu ML w produkcji

Repozytorium zawiera rozwiązanie laboratorium dotyczącego monitorowania modelu ML w produkcji z wykorzystaniem biblioteki Evidently AI.

## Cel ćwiczenia

Celem ćwiczenia było przygotowanie danych historycznych i produkcyjnych, wytrenowanie modelu klasyfikacyjnego, wygenerowanie predykcji oraz analiza driftu danych i jakości predykcji po wdrożeniu modelu.

## Wykorzystane technologie

- Python
- pandas
- numpy
- scikit-learn
- Evidently AI

## Zawartość repozytorium

- `LAB07_monitoring_modelu_ML.ipynb` - notebook z kodem ćwiczenia
- `reports/data_drift_report.html` - raport Data Drift wygenerowany w Evidently AI
- `reports/classification_report.html` - raport jakości klasyfikacji
- `requirements.txt` - lista wymaganych bibliotek

## Najważniejsze wyniki

Raport Data Drift wykazał drift dla 6 z 7 analizowanych kolumn, czyli dla 85.714% kolumn.

Model osiągnął bardzo wysokie wyniki na danych referencyjnych, natomiast na danych produkcyjnych jego jakość znacząco spadła:

| Zbiór danych | Accuracy | Precision | Recall | F1-score |
|---|---:|---:|---:|---:|
| Referencyjny | 1.0 | 1.0 | 1.0 | 1.0 |
| Produkcyjny | 0.45 | 0.466 | 0.791 | 0.586 |

## Wnioski

Na podstawie raportów Evidently AI stwierdzam, że dane produkcyjne różnią się od danych historycznych, a jakość modelu na danych produkcyjnych znacząco spadła. W przypadku dalszego utrzymywania się takich wyników należałoby rozważyć ponowne trenowanie modelu na nowszych danych oraz dalsze monitorowanie jakości predykcji.