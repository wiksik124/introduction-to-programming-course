# Lab 07 notes

## In class

Our plan in plain language

1. Import data pd.read.csv()
2. Convert m -> mm
3. plot pos us time
4. find before and after
5. subtract after - before for N, E
6. Wrap 1-5 in a for loop
7. Import station locations
8. parse location to match output of 6
9. Plot final map

My prediction from the POMM time series

- East change and evidence
- North change and evidence

My calculation

- Dates used
- East change in mm
- North change in mm
- How I checked the result

## At home · The full POMM record

- File and reference frame: data/POMM.NA.tenv3
- Parsed date range and observation count: From 22.08.1999 to 14.11.2026, 9654 observations
- One text field I checked against the DataFrame: I checked the first and 2nd line of the .tenv3 and what the program parsed and they matched
- East and north values on 27 September 2004 after subtracting the reference position
- A feature clearer in the zoom: The curve after the earthquake is much more visible in the zoomed view, especially the "big gap" in the east position.
- Exported CSV header and first and last date: The CSV has date,east_mm,north_mm, 1st date is 2004-07-01 and the last is 2006-12-31.

| Comparison between 27 and 29 September | East change (mm) | North change (mm) |
|---|---:|---:|
| Class CSV |-37.706|+10.535|
| Full NGL download |-37.706|+10.535|

How closely do the two estimates agree? If they differ, what do the source rows show?

Absolutely no difference up to 0.001mm.

Optional, 0 points. When does rapid motion after the earthquake become hard to distinguish from the later trend?
