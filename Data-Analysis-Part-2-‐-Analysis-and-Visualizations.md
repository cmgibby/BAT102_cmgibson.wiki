## Research Aim : 
Investigate how the number of researchers involved in database design and release evolved through time and if the team size impacts the availability of databases

## Research questions: 

## 1. How did the number of authors associated to databases evolve over time?
### Methods
**Data Plotted** I plotted the log of the number of authors on each database over time.  The log of the number of authors in each database was used to compress the scale of the y-axis, so that the spread of the lower range values were more visible on the plot and the extremely high outliers did not overtake the graph's scale.

**Plot Visualization**
A dot plot was used to visualize this data.  This type of plot shows the relatively even plotting of the bulk of the data points while also showcasing the gradual increase of extremely high outliers.
### Results and Conclusions
This plot does show a positive trend line for an increase in the number of authors over time.  However, it provides a R^2 value of only 0.0061, showing the trend to be relatively insignificant.  This leads me to conclude that the data rejects my hypothesis, and there has not been a significant increase in authors per database over time.

## 2. How many databases have a large number of authors (more than 10), a medium number of authors (10 to 5), a low number of authors (less than 5)?
### Methods
**Data Plotted** The data plotted was the proportion of number of databases per data group.  These data groups were databases with a high number of authors (>10), a medium number of authors (5 to 10), and a low number of authors (<10).

**Plot Visualization** A pie chart was used to plot this data.  This type of plot was used as it allows each slice of the pie to represent a portion of the total.  This provides a clear visualization of the comparison between segment sizes and the relative proportions.  I included data labels to show the percentage each proportion is of the whole.
### Results and Conclusions
This pie chart rejects my hypothesis that the highest proportion of databases would have more than 10 authors.  Rather, it shows that the data group with the largest proportion of databases is databases with a medium number (5 to 10) of authors.  This data group holds 47% of the databases included in this dataset.  Databases with more than 10 authors made up 28% of the dataset, while databases with less than 5 authors only made up 25%.

## 3. What is the proportion of available/unavailable databases with a high, medium or low number of authors?
### Methods
**Data Plotted** For this question, I plotted the number of available and unavailable databases within each data group.

**Plot Visualization** A stacked column plot best showed the percentages of available vs unavailable databases for each data group.  This plot allows a clear visualization and comparison of each data groups' proportions.

### Results and Conclusions
This chart supports my hypothesis that databases with a high number of authors would have the highest proportion of databases still available, with the medium group available proportion slightly below, while the low number of authors group having the lowest proportion of available databases.