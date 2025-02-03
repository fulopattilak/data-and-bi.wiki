### Summary

You can find my DAX calendar script on my GitHub: [DAX Calendar](https://github.com/fulopattilak/ms_power_bi/blob/a0ca060f3bc87031bce179373fe2282238276c94/dax/calendar.txt)

**Variables**:

- _startDate = Start date of the calendar.
- _endDate = End date of the calendar.
- _locale = Locale of the date formats. 

### Background

A locally created calendar table should be only used if a master calendar is not available from the source.

### Justification

Contrary to most cases of table creation, I prefer to create the Calendar table for Power BI in DAX instead of Power Query.

The reason for this, is that it is more complex to code a full-featured calendar in Power Query M than in DAX. If additional columns are required, it is much easier to implement them in DAX.
