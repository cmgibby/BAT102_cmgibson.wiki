## Research Aim : 
Investigate how the number of researchers involved in database design and release evolved through time and if the team size impacts the availability of databases.

## Research questions: 

## 1. How did the number of authors associated to databases evolve over time?
### Methods
**Data Plotted** I plotted the log of the number of authors on each database over time.  The log of the number of authors in each database was used to compress the scale of the y-axis, so that the spread of the lower range values were more visible on the plot and the extremely high outliers did not overtake the graph's scale.

**Plot Visualization**
A dot plot was used to visualize this data.  This type of plot shows the relatively even plotting of the bulk of the data points, while also showcasing the gradual increase of number of authors and the extremely high outliers over time. Adding a trend line to the plot shows the positive correlation between the two variables.  The shown trend line equation and R^2 value show the slope and significance of the positive correlation seen on the plot.

<img src="https://github.com/cmgibby/BAT102_cmgibson/blob/main/Question1_Plot.png" alt="Example Image" width="600"/>

### Results and Conclusions
This plot does support my hypothesis that there would be an increase in authors per database over time by showing a positive trend line when plotting the number of authors over time.  However, the trend line's slope is slight (m=0.2168) and it provides a R^2 value of only 0.0061, showing the trend to be relatively insignificant.  It is possible that the drive for this trend is the extremely high outliers in the dataset.  These outliers' number of authors and frequency significantly increases as time goes on. 

## 2. How many databases have a large number of authors (more than 10), a medium number of authors (10 to 5), a low number of authors (less than 5)?
### Methods
**Data Plotted** The data plotted was the proportion of count of databases per data group out of the total number of database entries.  These data groups were databases with a high number of authors (>10), a medium number of authors (5 to 10), and a low number of authors (<10).

**Plot Visualization** A pie chart was used to plot this data.  This type of plot was used as it allows each slice of the pie to represent a data group's portion of the total.  This provides a clear visualization of the comparison between segment sizes and the relative proportions.  I included data labels to show the percentage each groups' database count is of the whole.

<img src="https://github.com/cmgibby/BAT102_cmgibson/blob/main/Question2_plot.png" alt="Example Image" width="600"/>

### Results and Conclusions
This pie chart rejects my hypothesis that the highest proportion of databases would have more than 10 authors.  Rather, it shows that the data group with the largest proportion of databases is databases with a medium number (5 to 10) of authors.  This data group holds 47% of the databases included in this dataset.  Databases with more than 10 authors made up 28% of the dataset, while databases with less than 5 authors only made up 25%.

## 3. What is the proportion of available/unavailable databases with a high, medium or low number of authors?
### Methods
**Data Plotted** For this question, I plotted the number of available vs unavailable databases within each data group.

**Plot Visualization** A 100% stacked column plot best showcases the percentages of available vs unavailable databases for each data group, while allowing a side-by-side comparison.  Using the 100% stacked column plot makes the total column height for each data group even, regardless of the uneven total counts of data points in each group. This type of plot allows a clear visualization and comparison between the three data groups' proportions of available vs unavailable databases.

<img src="https://github.com/cmgibby/BAT102_cmgibson/blob/main/Question3_Plot.png" alt="Example Image" width="600"/>

### Results and Conclusions
This chart supports my hypothesis that databases with a high number of authors would have the highest proportion of databases still available, with the medium group available proportion slightly below, while the low number of authors group having the lowest proportion of available databases.

*The accompanying data and visuals can be found at https://github.com/cmgibby/BAT102_cmgibson/blob/main/cmgibson_Project5_Dataset_Analysis_and_Plots.xlsx*