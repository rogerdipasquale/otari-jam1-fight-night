You order a csv file by a date field. Every row has: id, date, vendor, amount, category, note.

Dates are already configured to be in YYYY-MM-DD order, so even alphabetical order works in this case.

If a row contains TOTAL in vendor field, it should be placed at the end of the file, as a summarizer. Any other row without date or id, goes to the end of the file.
