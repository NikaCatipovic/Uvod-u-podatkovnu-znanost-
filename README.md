# Uvod-u-podatkovnu-znanost-
Projekt iz kolegija Uvod u podatkovnu znanost  (predviđanje kvalitete vina)
## Skup podataka

U projektu koristimo [Wine Quality](https://archive.ics.uci.edu/dataset/186/wine+quality)
iz repozitorija UCI Machine Learning Repository. Podaci se odnose na crno i
bijelo vino Vinho Verde sa sjevera Portugala. Svaki redak predstavlja jedan
uzorak vina.

| Datoteka | Vrsta vina | Broj uzoraka |
|---|---|---:|
| `winequality-red.csv` | Crno vino | 1.599 |
| `winequality-white.csv` | Bijelo vino | 4.898 |
| **Ukupno** | | **6.497** |

### Fizikalno-kemijska mjerenja

Svaka datoteka sadrži 11 ulaznih značajki.

| Stupac u CSV-u | Mjerenje |
|---|---|
| `fixed acidity` | Nehlapiva kiselost |
| `volatile acidity` | Hlapiva kiselost |
| `citric acid` | Limunska kiselina |
| `residual sugar` | Ostatak šećera |
| `chlorides` | Kloridi |
| `free sulfur dioxide` | Slobodni sumporov dioksid |
| `total sulfur dioxide` | Ukupni sumporov dioksid |
| `density` | Gustoća |
| `pH` | pH vrijednost |
| `sulphates` | Sulfati |
| `alcohol` | Udio alkohola |

### Ciljna varijabla

Stupac `quality` predstavlja senzorsku ocjenu kvalitete vina na ljestvici
od 0 do 10. Za svaki uzorak konačna je ocjena medijan najmanje triju
ocjena vinskih stručnjaka. U skupu su srednje ocjene zastupljenije od
krajnjih, što ćemo provjeriti u eksploratornoj analizi podataka.

Pri spajanju datoteka dodajemo stupac `wine_type` s vrijednostima `crno`
i `bijelo`. Ispitat ćemo poboljšava li poznavanje vrste vina predviđanje
ocjene kvalitete iz fizikalno-kemijskih mjerenja.

### Literatura

Cortez, P., Cerdeira, A., Almeida, F., Matos, T. i Reis, J. (2009).
*Modeling wine preferences by data mining from physicochemical properties*.
Decision Support Systems, 47(4), 547–553.
https://doi.org/10.1016/j.dss.2009.05.016