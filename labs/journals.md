 #### List the column names of 2014-01_JA.tsv with their numbers. Which name is cut off? Do all four TSV files have the same header? How many articles does each file contain?

- ```head -n 1 2014-01_JA.tsv | tr '\t' '\n' | cat -n```
  > ```cat -n``` nummeriert die spaltennamen und ```tr '\t' '\n'``` macht so, dass die spaltennamen in zeilengeschrieben werden

#### How many articles in 2014-01_JA.tsv have no language? Which languages are there, and how often?

- ````head -n 1 2014-01_JA.tsv | tr '\t' '\n' | cat -n```` um spalten zu nummerieren
- ````cut -f 11 2014-01_JA.tsv | grep -c '^$'```` zählt wie viele dokumente bei ,,language" leer sind
- ````cut -f 11 2014-01_JA.tsv | sort | uniq -c | sort -nr```` zählt welche sprachen es gibt und wie oft

### Which year has the most articles? Which year cannot be right? Which journal do these articles come from, and which year was probably meant?

Lines are not fields. How many lines of 2014-01_JA.tsv contain africa, in any case? How many titles do? Why do the two numbers differ?

Where does a file come from? According to the Library Carpentry lesson, 2014-01-31_JA-africa.tsv contains all articles of 2014-01_JA.tsv with africa in the title. Check this claim with commands. Does it hold for the America file, too?

Spreadsheet damage. List the most frequent values of the Issue column. Which of them are not issue numbers? Compare them with the Citation column of the same rows. What has happened, and how many rows are affected?
