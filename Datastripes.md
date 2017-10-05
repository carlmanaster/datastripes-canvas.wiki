<img width="243" alt="full-chart" src="https://user-images.githubusercontent.com/1261137/31237780-bf896206-a9ac-11e7-94b1-d1885e36506b.png">

# Introduction
Data Stripes is a tool for exploring tabular multivariate datasets.  Its basic idea is that correlations are easy to identify in sorted data, so it makes it easy to sort and uses a dense representation which shows you more data at once.

# Limits
Your dataset shouldn't have more than about 2,000 rows or 30 columns.  These limits are only based on screen dimensions; there are no performance issues with larger datasets.  Larger monitors can accommodate larger datasets.

# Input
Your dataset should be in CSV format.  The first row should contain column names.

# Representation
Each column is presented vertically.  Data Stripes classifies each column as Numeric, Ordinal, or Boolean and uses a different representation for each.  
At the top of each column is the column title.  Immediately below that is an overview representation of the full dataset.  Below that is an overview of the selected data, and finally below that the detailed values are represented.  Each value in the column is represented by a pixel-high horizontal line.  

## Numeric
<img width="28" alt="numeric" src="https://user-images.githubusercontent.com/1261137/31237788-c5920996-a9ac-11e7-9bca-dabeadb3c3cb.png"> For Numeric columns, the width of each line corresponds to the value of the data.  Each column is independently scaled.  The overview charts are histograms overlaid by a vertical bar indicating the position of the mean value.  In the selection overview chart if the selection mean is more than 2 standard deviations distant from the overall mean, it is drawn in red.  Within the detailed display, if all of the values are significantly far from zero and all have the same sign, the edge is jagged to indicate that the lines are not drawn from zero.  In this way, minor differences among relatively uniform values can be perceived.

## Ordinal
<img width="28" alt="ordinal" src="https://user-images.githubusercontent.com/1261137/31237801-cd84320a-a9ac-11e7-841b-09e3278ab8ef.png">For Ordinal columns, the line is positioned depending on the value; keys are ordered alphabetically.  The overview charts are histograms.

## Boolean
<img width="28" alt="boolean" src="https://user-images.githubusercontent.com/1261137/31237756-b4ab115e-a9ac-11e7-9b52-7b8bc59fd0bf.png">
For Boolean columns, `false` is represented as a red line on the left and `true`, by a green bar on the right.  In the overview there is a vertical line whose position depends on the percent true - all the way on the left for no true values, and all the way on the right for 100% true.

# Interaction

## Sorting
Click on the header of a column to sort by that column.

## Selection
Drag through the rows in the detail section to select them.  The selection is highlighted in yellow, and the selection overviews update while you drag.