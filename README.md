SUPSI 2026-27  
Data Visualization course, C-D3202E \
Teacher: Giovanni Profeta


# Population in big cities
Authors: [Bonacina Davide](https://github.com/D4vide596), [Galli Davide](https://github.com/DavideGalli1802), [ Fontana Edgard](https://github.com/3dd399),[ Toscano Benjamin](https://github.com/benjamintoscano80-dev)

Project main file: [Big_city](big_city.html)

Project repository: [Population in big cities](https://github.com/benjamintoscano80-dev/proj_1)

## Abstract



## Introduction




[Main datasource](https://ourworldindata.org/grapher/population-of-the-worlds-largest-cities?time=earliest..latest)

## Data pre-processing


```Python
import pandas as pd

df = pd.read_csv('file.tsv', sep='\t')
print(df.columns)
```

## Data visualizations


### Global Population Growth of Megacities


<table>
  <tr>
    <th align="center">Visualization from 1950 to 2020</th>
    <th align="center">Visualization from 2021 to 2100</th>
  </tr>
  <tr>
    <td align="center">
      <a href="assets/plots/plot_refferences/largest_cities_world/history_plot.html">
        <img src="assets/plots/plot_immage/Population_growth_map_history.png" alt="Visualization from 1950 to 2020" width="100%">
      </a>
    </td>
    <td align="center">
      <a href="assets/plots/plot_refferences/largest_cities_world/prediction_plot.html">
        <img src="assets/plots/plot_immage/Population_growth_map_prediction.png" alt="Visualization from 2021 to 2100" width="100%">
      </a>
    </td>
  </tr>
</table>


###### *click the immage to open the interactive version*

### Top 10 cities

<table>
  <tr>
    <th align="center">Visualization from 1950 to 2020</th>
    <th align="center">Visualization from 2021 to 2100</th>
  </tr>
  <tr>
    <td align="center">
      <a href="assets/plots/plot_refferences/largest_cities_bar_char/history_plot.html">
        <img src="assets/plots/plot_immage/Top_10_cities_history.png" alt="Visualization from 1950 to 2020" width="100%">
      </a>
    </td>
    <td align="center">
      <a href="assets/plots/plot_refferences/largest_cities_bar_char/prediction_plot.html">
        <img src="assets/plots/plot_immage/Top_10_cities_prediction.png" alt="Visualization from 2021 to 2100" width="100%">
      </a>
    </td>
  </tr>
</table>

###### *click the immage to open the interactive version*


### Japan fertility rate over time

[![fertility](assets/plots/plot_immage/fertility.png)](assets/plots/plot_refferences/61105%20(fertility)/fertility_plot.html)

###### *click the immage to open the interactive version*

### Japan population aged 65+ over time

[![fertility](assets/plots/plot_immage/over_65.png)](assets/plots/plot_refferences/over_65/over_65_plot.html)

###### *click the immage to open the interactive version*


## Key findings


## Next steps


