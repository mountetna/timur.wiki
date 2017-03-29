The Search page on Timur allows you to search and retrieve records in bulk. 
[[images/search.png]]

Select a model and Search to retrieve records in table form. Once you have performed a search you may also download records as a TSV (tab-separated value) file to open in your favorite spreadsheet application or script.

### Filtering

You may subset records by specifying a filter string of space-separated terms. For example, the filter:  

    foo bar

will only display records where at least one string column contains 'foo' and at least one string column contains 'bar'.
                                
You may indicate the column you wish to search in each query term:  

    column_1=foo column_2=bar

Here we only wish to show records where the value of column_1 is exactly 'foo' (case sensitive) and the value of column_2 is exactly 'bar'

There are several column comparison operators:  

    = exact string match or numeric equality
    < or > alphabetic, numeric or date comparison (dates are in this format: 2015-01-01@23:00
    ~ case-insensitive regular expression match

This last is extremely powerful (if you know regular expressions), but is most often useful for doing case-insensitive matches within a column (i.e., not exact strings), for example, column_1~foo.

By combining terms we can generate more precise subsets of the table for export. For example the query:

    sample_name~CRC date_of_surgery>2012-01-06@12:20

can reduce a set of sample records to a given date and indication.