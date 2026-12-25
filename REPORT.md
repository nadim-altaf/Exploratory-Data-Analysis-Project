# EDA Report: Roller Coasters

## 1. Objective
Find patterns in roller coaster data and the factors linked to speed.

## 2. Data and cleaning
The raw data has 1,087 records and 56 columns. Ten useful columns were kept and 97 repeated records (same name, location and opening date) removed, leaving 990. Missing values were left blank, not guessed.

## 3. Statistical summary
| Measure | Records available | Median | Maximum |
|---|---|---|---|
| Speed (mph) | 850 | 50.0 | 149.1 |
| Height (ft) | 159 | 91.9 | 377.3 |
| G-force | 324 | 4.0 | 12.0 |

## 4. Trends
<img src="charts/per_decade.png" alt="Coasters per decade" width="600">
<img src="charts/distributions.png" alt="Speed and type distributions" width="600">

Steel coasters are the most common type. Half of all coasters in the data were introduced in 2000 or later.

## 5. Correlations
<img src="charts/correlation.png" alt="Correlation heatmap" width="500">

Height has the strongest relationship with speed (0.82), followed by G-force (0.50). Year (0.23) and inversions (0.25) are only weakly related.

## 6. Key influencing factors
<img src="charts/speed_factors.png" alt="Factors affecting speed" width="600">

Taller coasters tend to be faster. Median speeds of steel and wooden coasters are almost the same, so type alone says little about speed.

## 7. Limitations
Height is missing for about 84% of records and G-force for 67%, so results using them may not represent all coasters. The data is not a complete list of the world's coasters, and correlation does not prove cause.

## 8. Conclusion
Among the measures studied, height is the clearest indicator of speed. More complete height data would make this conclusion stronger.
