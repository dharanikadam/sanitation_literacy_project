# Household Sanitation and Literacy in Indian Districts

## Question
Do Indian districts where more households have a latrine within the premises also have higher literacy rates?

## Data source
Census of India 2011, district level (640 rows, 118 columns), from Kaggle: https://www.kaggle.com/datasets/danofer/india-census
File used: `india-districts-census-2011.csv`

## 5 key findings
1. **Latrine coverage and literacy move together.** The correlation across 640 districts is 0.62, a fairly strong positive association.
2. **The gap between groups is large.** Average literacy is 57.6% in low-sanitation districts, 67.2% in medium and 74.7% in high.
3. **Most districts had low coverage.** 353 of 640 districts had latrines in fewer than 33% of households.
4. **Tap water has a weaker link.** Its correlation with literacy is 0.43. Kerala has the highest literacy but tap water in only about 19% of households (district average).
5. **There are clear exceptions.** 81 districts had latrine coverage below 30% but above-average literacy, so sanitation alone does not explain literacy.

## Limitations
- **Association is not causation.** Income, urbanisation and state policy may affect both sanitation and literacy.
- **Literacy measure:** it uses total population, including children aged 0-6, so it is lower than the official rate and is affected by a district's age structure.
- **Old data:** the Census is from 2011. Sanitation coverage and district boundaries have changed since.
- **District level:** results cannot be applied to individual households.
- **Simple averages:** state and group averages give small and large districts equal weight.

## How to run
Put the CSV in the same folder as `sanitation_literacy_project.ipynb`, then choose Restart and Run All.
