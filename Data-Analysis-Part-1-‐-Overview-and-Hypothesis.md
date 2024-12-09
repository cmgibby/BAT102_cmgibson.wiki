# Project 5. Evolution of the number of authors involved in database constructions

## Research Aim : 
Investigate how the number of researchers involved in database design and release evolved through time and if the team size impacts the availability of databases

## Research questions: 

### 1. How did the number of authors associated to databases evolve over time?

**Hypothesis** : The number of authors associated to databases has increased overtime.

**Methods** : The number of authors associated to databases vs time.

**Potential visualizations**: An area plot showing the number of authors to databases over time.

### 2. How many databases have a large number of authors (more than 10), a medium number of authors (10 to 5), a low number of authors (less than 5)?

**Hypothesis** : There is the highest number of databases with a large number of authors, many databases with a medium number of authors, and the least number of databases with a low number of authors.

**Methods** : Distribution of databases with a large, medium, or low number of authors.

**Potential visualizations**: A column chart displaying the counts of databases in each data group (large, medium, and low number of authors.)  Another potential visualization is a pie chart showing the proportions of each data group.

### 3. What is the proportion of available/unavailable databases with a high, medium or low number of authors

**Hypothesis** : Databases with a high number of authors will have the highest proportion of available databases, while databases with a medium and low number of authors will have the second highest and lowest proportion of available databases, respectively.

**Methods** : The proportions of available vs unavailable databases for each data group of number of authors.

**Potential visualizations**: A table showing the number of available vs unavailable databases for each data group.

## Dataset description:

2355 entries (1 entry per database). Excluded the Databases never published online.

## Variables included:
- db_id : Unique identifier for the database in JL_DB dataset
- resource_name : Name of the database
- first_publication : Date of the first article publication of the database
- nb_authors_max: Number of authors in the article(s) for this database. When several publications were describing the same database, the maximum number of authors was selected.
- available_2024 : TRUE if the database is available online in 2024, FALSE if not

*The dataset used in this project can be found on the first sheet of the spreadsheet found here https://github.com/cmgibby/BAT102_cmgibson/blob/main/cmgibson_Project5_Dataset_Analysis_and_Plots.xlsx*
