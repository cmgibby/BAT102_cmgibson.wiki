# Introduction
The evolution of the number of authors involved in a database construction provides valuable insight into broader trends in collaborative scientific research.  As modern technology allows the world to become more connected, a flood of scientific authors are able to provide access to the databases they created and utilized to study and publish their research.  Availability of these databases contribute to open data initiatives through the promotion of transparency and reproducibility.  These databases play a crucial role in biological sciences by storing, organizing, and providing access to vast amounts of biological data. 

This research aims to investigate how the number of researchers involved in the database design and release has evolved overtime, and to determine if team size impacts the availability of these databases.  I hope to contribute to knowledge of the optimal structure and collaboration strategies for future database projects through this research and the understanding of author team size trends.

# Methods and Dataset
**Dataset description:** 
2355 entries (1 entry per database). Excluded the Databases never published online.
Variables included:
- db_id : Unique identifier for the database in JL_DB dataset
- resource_name : Name of the database
- first_publication : Date of the first article publication of the database
- nb_authors_max: Number of authors in the article(s) for this database. When several publications were describing the same database, the maximum number of authors was selected.
- available_2024 : TRUE if the database is available online in 2024, FALSE if not

**Notebook Availability:** The data for this project is available in the corresponding Github Lab Notebook.
https://github.com/cmgibby/BAT102_cmgibson

# Results
## Research questions: 

# 1. How did the number of authors associated to databases evolve over time?

**Hypothesis** : The number of authors associated to databases has increased overtime.

**Data Plotted** I plotted the log of the number of authors on each database over time.  The log of the number of authors in each database was used to compress the scale of the y-axis, so that the spread of the lower range values were more visible on the plot and the extremely high outliers did not overtake the graph's scale.

**Plot Visualization**
A dot plot was used to visualize this data.  This type of plot shows the relatively even plotting of the bulk of the data points, while also showcasing the gradual increase of number of authors and the extremely high outliers over time. Adding a trend line to the plot shows the positive correlation between the two variables.  The shown trend line equation and R^2 value show the slope and significance of the positive correlation seen on the plot.


<img src="https://github.com/cmgibby/BAT102_cmgibson/blob/main/Question1_Plot.png" alt="Example Image" width="600"/>

### Results and Conclusions
This plot does support my hypothesis that there would be an increase in authors per database over time by showing a positive trend line when plotting the number of authors over time.  However, the trend line's slope is slight (m=0.2168) and it provides a R^2 value of only 0.0061, showing the trend to be relatively insignificant.  It is possible that the drive for this trend is the extremely high outliers in the dataset.  These outliers' number of authors and frequency significantly increases as time goes on. 

# 2. How many databases have a large number of authors (more than 10), a medium number of authors (10 to 5), a low number of authors (less than 5)?

**Hypothesis** : There is the highest number of databases with a large number of authors, many databases with a medium number of authors, and the least number of databases with a low number of authors.

**Data Plotted** The data plotted was the proportion of count of databases per data group out of the total number of database entries.  These data groups were databases with a high number of authors (>10), a medium number of authors (5 to 10), and a low number of authors (<10).

**Plot Visualization** A pie chart was used to plot this data.  This type of plot was used as it allows each slice of the pie to represent a data group's portion of the total.  This provides a clear visualization of the comparison between segment sizes and the relative proportions.  I included data labels to show the percentage each groups' database count is of the whole.

<img src="https://github.com/cmgibby/BAT102_cmgibson/blob/main/Question2_plot.png" alt="Example Image" width="600"/>

### Results and Conclusions
This pie chart rejects my hypothesis that the highest proportion of databases would have more than 10 authors.  Rather, it shows that the data group with the largest proportion of databases is databases with a medium number (5 to 10) of authors.  This data group holds 47% of the databases included in this dataset.  Databases with more than 10 authors made up 28% of the dataset, while databases with less than 5 authors only made up 25%.

# 3. What is the proportion of available/unavailable databases with a high, medium or low number of authors

**Hypothesis** : Databases with a high number of authors will have the highest proportion of available databases, while databases with a medium and low number of authors will have the second highest and lowest proportion of available databases, respectively.

**Data Plotted** For this question, I plotted the number of available vs unavailable databases within each data group.

**Plot Visualization** A 100% stacked column plot best showcases the percentages of available vs unavailable databases for each data group, while allowing a side-by-side comparison.  Using the 100% stacked column plot makes the total column height for each data group even, regardless of the uneven total counts of data points in each group. This type of plot allows a clear visualization and comparison between the three data groups' proportions of available vs unavailable databases.

<img src="https://github.com/cmgibby/BAT102_cmgibson/blob/main/Question3_Plot.png" alt="Example Image" width="600"/>

### Results and Conclusions
This chart supports my hypothesis that databases with a high number of authors would have the highest proportion of databases still available, with the medium group available proportion slightly below, while the low number of authors group having the lowest proportion of available databases.

# Global Conclusion and Future Direction
In conclusion, the exploration into the evolution of the number of authors involved in database constructions reveals intriguing insights and trends. The data analysis supports the hypothesis that there is a positive trend in the number of authors per database over time.  It is possible this result is due to the accumulating ease of collaboration.  As communication technology continues to progress, a larger number and wider range of authors are able to contribute to a single project. The pie chart analysis, on the other hand, rejects the hypothesis that databases with more than 10 authors would comprise the highest proportion. Instead, it shows that databases with a medium number of authors (5 to 10) hold the largest proportion at 47%. While databases with 5 to 10 authors were most common, the increase in outliers in recent years - ranging from 131 to 678 authors on a single database - showcases the increasing ease of extensive collaboration.  Furthermore, the examination of database availability supports the hypothesis that databases with a high number of authors are more likely to remain available.  This may be the result of large author teams providing more researchers working on and attending to the database's updates and continued availability.

I would encourage future studies to delve deeper into these factors driving the increase in author numbers and subsequent database availability.  Is it truly technological advancements in collaboration and database management pushing these trends, or will the analysis of funding sources and institutional collaboration polices provide a differing insight?

This analysis sheds light on important trends in scientific data collaboration and availability, but also lends new questions to prompt further investigation.  The consistency in this thread of research continues to be the evolving knowledge of collaborative scientific research and database management, and how these ideas promote the quest for knowledge about the world around us.