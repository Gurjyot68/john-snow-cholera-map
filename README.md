# John Snow's cholera map, redesigned

In 1854, cholera killed hundreds of people in Soho, London. John Snow mapped the deaths and pointed to the water pump on Broad Street. I rebuilt his evidence in Python as a story in six chapters, with interactive charts you can explore.

![Cholera deaths and water pumps in Soho](Images/John%20snow.png)

## The question
Could one pump explain this many deaths, and how strong is the evidence?

## What I found
- 69.5% of the 489 mapped deaths were closest to the Broad Street pump.
- Deaths peaked at 127 on 2 September 1854.
- The pump handle was removed on 8 September. By then, 76.3% of all deaths had already happened, and daily deaths were already falling.

The evidence points to the Broad Street pump, but it doesn't prove it.

## The six chapters
1. The data behind the investigation
2. Identifying the main suspect
3. Measuring the distance
4. The outbreak unfolds
5. The turning point
6. Become the investigator (a radius slider you can move)

The notebook ends with a conclusion and a note on my design choices.

## Data
| File | What it has |
|---|---|
| `deaths.csv` | One row per death, with latitude and longitude |
| `pumps.csv` | The name and location of each pump |
| `snow_dates.csv` | Attacks and deaths for each day of the outbreak |

## Limits of the data
- The map and the timeline give different total deaths.
- The mapped deaths have no dates, so I can't show where deaths happened over time.
- There is no population count, so I can't calculate death rates by street.
- I used straight-line distance to each pump. People walked along streets, and some may have used a pump that wasn't the closest.

## Design choices
I told it as a mystery in six chapters. Map points are grey, and Broad Street is red, so the main suspect stands out. Charts include a waffle chart, distance bands, a timeline and a radius slider.

## Tools
Python, pandas, Plotly, Matplotlib, Seaborn, Jupyter

## Run it
```bash
pip install pandas numpy plotly matplotlib seaborn notebook
jupyter notebook cholera_map_analysis.ipynb
```
Keep the three CSV files in the same folder as the notebook. GitHub shows the notebook but not the interactive Plotly charts, so run it locally to use them.

## About me
I'm Gurjyot Singh Saini, a data analyst studying for a Master of Business Analytics and AI at Ontario Tech University. I made this project in the Visualization and Storytelling course.

[Portfolio](https://gurjyotsingh.com) · [LinkedIn](https://www.linkedin.com/in/gurjyot-singh-a20a0a220)
