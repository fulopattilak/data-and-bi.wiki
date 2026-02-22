### Summary

You can find my DAX Time calendar script on my GitHub: [DAX Time calendar](https://github.com/fulopattilak/ms_power_bi/blob/main/dax/time_calendar.txt)

It is a table that contains a row for every second of a day.
In Power BI, a consolidated Datetime or separate Date and Time columns for the same event all have their place. A datetime column can be used for a continuous chart axis just as a date can be. However, when it comes to a categorical axis, usually date and time are used separately. Time can be grouped to various categories like time of day: morning and afternoon..., start of hour, 15 minutes bins etc.

### Justification

In most cases, data warehouses do not have a time calendar available.

It is a really small table with a fixed number of rows, so it is a neglegable impact on memory, if implemented in DAX.
Furthermore, it is faster to change it this way, if additional columns are needed, because the model does not have to be refreshed every time.

If Date and Time would be a single calendar table, it would become a considerably big table with no practical benefits. So a separate time calendar is justified.