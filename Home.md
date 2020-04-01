Welcome to the Haziris wiki! A collection of python modules to create visualizations in HTML. 

# Google Charts
The haziris package contains the following functions to create Google Charts.

- [google_area_chart](#google-area-chart)
- [google_bar_chart](#google-bar-chart)
- [google_bubble_chart](#google-bubble-chart)
- [google_calendar_chart](#google-calendar-chart)
- [google_candlestick_chart](#google-candlestick-chart)
- [google_column_chart](#google-column-chart)
- [google_gantt_chart](#google-gantt-chart)
- [google_geo_chart](#google-geo-chart)
- [google_line_chart](#google-line-chart)
- [google_material_bar_chart](#google-material-bar-chart)
- [google_material_line_chart](#google-material-line-chart)
- [google_material_scatter_chart](#google-material-scatter-chart)
- [google_pie_chart](#google-pie-chart)
- [google_sankey_chart](#google-sankey-chart)
- [google_scatter_chart](#google-scatter-chart)
- [google_stepped_area_chart](#google-stepped-area-chart)
- [google_timelines_chart](#google-timelines-chart)
- [google_treemap_chart](#google-treemap-chart)

## Google Area Chart
This module creates the [Google Area Chart](https://developers.google.com/chart/interactive/docs/gallery/areachart)

```py
def google_area_chart( df, out_file, options=None ):
  """
  Args:
    df       : Pandas data frame
    out_file : HTML output file to be created
    options  : optional dictionary with options for the visualization
  """
```

The first column of the data frame is the horizontal axis and the other columns will be on the vertical axis.

## Google Bar Chart
This module creates the [Google Bar Chart](https://developers.google.com/chart/interactive/docs/gallery/barchart)

```py
def google_bar_chart( df, out_file, options=None ):
  """
  Args:
    df       : Pandas data frame
    out_file : HTML output file to be created
    options  : optional dictionary with options for the visualization
  """
```

The first column of the data frame is the horizontal axis and the other columns will be on the vertical axis.

## Google Bubble Chart
This module creates the [Google Bubble Chart](https://developers.google.com/chart/interactive/docs/gallery/bubblechart)

```py
def google_bubble_chart( df, out_file, options=None ):
  """
  Args:
    df       : Pandas data frame
    out_file : HTML output file to be created
    options  : optional dictionary with options for the visualization
  """
```

## Google Calendar Chart
This module creates the [Google Calendar Chart](https://developers.google.com/chart/interactive/docs/gallery/calendar)

```py
def google_calendar_chart( df, out_file, options=None ):
  """
  Args:
    df       : Pandas data frame
    out_file : HTML output file to be created
    options  : optional dictionary with options for the visualization
  """
```

## Google Candlestick Chart
This module creates the [Google Candlestick Chart](https://developers.google.com/chart/interactive/docs/gallery/candlestickchart)

```py
def google_candlestick_chart( df, out_file, options=None ):
  """
  Args:
    df       : Pandas data frame
    out_file : HTML output file to be created
    options  : optional dictionary with options for the visualization
  """
```

## Google Column Chart
This module creates the [Google Column Chart](https://developers.google.com/chart/interactive/docs/gallery/columnchart)

```py
def google_column_chart( df, out_file, options=None ):
  """
  Args:
    df       : Pandas data frame
    out_file : HTML output file to be created
    options  : optional dictionary with options for the visualization
  """
```

## Google Gantt Chart
This module creates the [Google Gantt Chart](https://developers.google.com/chart/interactive/docs/gallery/ganttchart)

```py
def google_gantt_chart( df, out_file, options=None ):
  """
  Args:
    df       : Pandas data frame
    out_file : HTML output file to be created
    options  : optional dictionary with options for the visualization
  """
```

## Google Geo Chart
This module creates the [Google Geo Chart](https://developers.google.com/chart/interactive/docs/gallery/geochart)

```py
def google_geo_chart( df, out_file, options=None ):
  """
  Args:
    df       : Pandas data frame
    out_file : HTML output file to be created
    options  : optional dictionary with options for the visualization
  """
```

## Google Line Chart
This module creates the [Google Line Chart](https://developers.google.com/chart/interactive/docs/gallery/geochart)

```py
def google_line_chart( df, out_file, options=None, intervals =[]):
  """
  Args:
    df       : Pandas data frame
    out_file : HTML output file to be created
    options  : optional dictionary with options for the visualization
    intervals: Optional list of columns in df to be used as intervals
  """
```

## Google Material Bar Chart
This module creates the [Google Material Bar Chart](https://developers.google.com/chart/interactive/docs/gallery/barchart#creating-material-bar-charts)

```py
def google_material_bar_chart( df, out_file, options=None ):
  """
  Args:
    df       : Pandas data frame
    out_file : HTML output file to be created
    options  : optional dictionary with options for the visualization
  """
```

## Google Material Line Chart
This module creates the [Google Material Line Chart](https://developers.google.com/chart/interactive/docs/gallery/linechart#creating-material-line-charts)

```py
def google_material_line_chart( df, out_file, options=None ):
  """
  Args:
    df       : Pandas data frame
    out_file : HTML output file to be created
    options  : optional dictionary with options for the visualization
  """
```

## Google Material Scatter Chart
This module creates the [Google Material Scatter Chart](https://developers.google.com/chart/interactive/docs/gallery/scatterchart#creating-material-scatter-charts)

```py
def google_material_scatter_chart( df, out_file, options=None ):
  """
  Args:
    df       : Pandas data frame
    out_file : HTML output file to be created
    options  : optional dictionary with options for the visualization
  """
```

## Google Pie Chart
This module creates the [Google Pie Chart](https://developers.google.com/chart/interactive/docs/gallery/piechart)

```py
def google_pie_chart( df, out_file, options=None ):
  """
  Args:
    df       : Pandas data frame
    out_file : HTML output file to be created
    options  : optional dictionary with options for the visualization
  """
```

## Google Sankey Chart
This module creates the [Google Sankey Chart](https://developers.google.com/chart/interactive/docs/gallery/sankey)

```py
def google_sankey_chart( df, out_file, options=None ):
  """
  Args:
    df       : Pandas data frame
    out_file : HTML output file to be created
    options  : optional dictionary with options for the visualization
  """
```

## Google Scatter Chart
This module creates the [Google Scatter Chart](https://developers.google.com/chart/interactive/docs/gallery/scatterchart)

```py
def google_scatter_chart(df, out_file, options=None, previous=None):
  """
  Args:
    df       : Pandas data frame
    out_file : HTML output file to be created
    options  : optional dictionary with options for the visualization
    previous : Optional data frame for creating a diff chart
  """
```

## Google Stepped Area Chart
This module creates the [Google Stepped Area Chart](https://developers.google.com/chart/interactive/docs/gallery/steppedareachart)

```py
def google_stepped_area_chart( df, out_file, options=None ):
  """
  Args:
    df       : Pandas data frame.
    out_file : HTML output file to be created
    options  : optional dictionary with options for the visualization
  """
```

## Google Timeline Chart
This module creates the [Google Timeline Chart](https://developers.google.com/chart/interactive/docs/gallery/timeline)

```py
def google_timeline_chart(df, out_file, options=None ):
  """
  Args:
    df       : Pandas data frame
    out_file : HTML output file to be created
    options  : optional dictionary with options for the visualization
  """
```

## Google Treemap Chart
This module creates the [Google Treemap Chart](https://developers.google.com/chart/interactive/docs/gallery/treemap)

```py
def google_treemap_chart( df, out_file, options=None ):
  """
  Args:
    df       : Pandas data frame
    out_file : HTML output file to be created
    options  : optional dictionary with options for the visualization
  """
```
