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


### Population growth map


<table>
  <tr>
    <th align="center">Historical</th>
    <th align="center">Prediction</th>
  </tr>
  <tr>
    <td align="center">
      <div class="flourish-embed flourish-map" data-src="visualisation/31106421">
                    <script src="https://public.flourish.studio/resources/embed.js"></script>
                    <noscript><img src="https://public.flourish.studio/visualisation/31106421/thumbnail" width="100%" alt="map visualization" /></noscript>
                    </div>
                <div class="flourish-fallback" data-for="visualisation/31106421">
                <a href="https://public.flourish.studio/visualisation/31106421/visualisation.json?ref=embed-script">https://public.flourish.studio/visualisation/31106421/visualisation.json?ref=embed-script</a></div>
			
    </td>
    <td align="center">
     <div class="flourish-embed flourish-map" data-src="visualisation/31115261">
                    <script src="https://public.flourish.studio/resources/embed.js"></script>
                    <noscript><img src="https://public.flourish.studio/visualisation/31115261/thumbnail" width="100%" alt="map visualization" /></noscript>
                    </div>
				<div class="flourish-fallback" data-for="visualisation/31115261">
                <a href="https://public.flourish.studio/visualisation/31115261/visualisation.json?ref=embed-script">https://public.flourish.studio/visualisation/31115261/visualisation.json?ref=embed-script</a></div>
           
    </td>
  </tr>
</table>


###### *click the immage to open the interactive version*

### Top 10 cities

|In 2020| In 2100|
| :---: | :---: |
| [![In 2020](assets/plots/plot_immage/Top_10_cities_history.png)](assets/plots/plot_refferences/largest_cities_bar_char/history_plot.html) | [![In 2100](assets/plots/plot_immage/Top_10_cities_prediction.png)](assets/plots/plot_refferences/largest_cities_bar_char/prediction_plot.html) |

###### *click the immage to open the interactive version*


### Japan fertility rate over time

[![fertility](assets/plots/plot_immage/fertility.png)](assets/plots/plot_refferences/61105%20(fertility)/fertility_plot.html)

###### *click the immage to open the interactive version*

### Japan population aged 65+ over time

[![fertility](assets/plots/plot_immage/over_65.png)](assets/plots/plot_refferences/over_65/over_65_plot.html)

###### *click the immage to open the interactive version*


## Key findings


## Next steps


