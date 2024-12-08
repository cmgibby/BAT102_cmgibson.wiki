# Goals and Aims
Review entries collected by peers to ensure data quality control and work towards class cohesion.

# Method
I followed Protocol4_DataReview

# Results and Notes
## Missing Data
- Dataset 3: missing PubMedID on certain entries
- Dataset 3: missing data availability messages

## Corrections Applied
- Dataset 1: entered FALSE in JL_DB_ID column when a previously published database did not have a JL_DB entry --------> removed the FALSE from the JL_DB_ID column and added a note saying the database did not have a JL_DB entry in the notes/doubts column
- Dataset 2: some resource names lacked a space after the colon between the abbreviation and full database name --------> added a space between the colon and the full name
- Dataset 3: edited entries formatting to be uniform in size and font
- Dataset 3: 'previously_pulled' column included a JL_DB_ID --------> JL_DB_ID was moved to the correct column
- Dataset 3: missing PubMedID data --------> entered PubMedId data
- Dataset 3: missing unavailable_message for databases which were unavailable --------> entered data for unavailable_message
- Dataset 3: entry said database availability was FALSE, but was able to access the database --------> updated available column to TRUE

## Protocol Updates
- Specify a uniform editing standard on the protocol.  Having varied text sizing and fonts throughout the dataset not only looks messy, but makes the data more difficult to visually process.
- Specify how to report if a database has been previously published, but does not have an entry in the JL_DB.  When I collected the data, I added FALSE to the JL_DB_ID column and am now wondering if this would cause issues in using the file for bulk data processing.  The student who collected Dataset 2 did not make any marks in the JL_DB_ID column, but rather simply added this information in the notes/doubts column.
- Include a note that an article's PMID can be found by searching the article in PubMed.  Some resources housing the articles do not show the PMID.

*The updated data from this session can be found in https://github.com/cmgibby/BAT102_cmgibson/blob/main/cmgibson_DataCuration12_7_2024.xlsx*