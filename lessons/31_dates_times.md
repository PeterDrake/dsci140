# Dates and Times
* Start loading `nyc_taxi_2019-07.csv` into Colab now, because it's huge
* Create a `Timestamp` with:
  * `pd.to_datetime('now')`
  * `pd.to_datetime(s)` for some string or Series `s`
    * Pandas is quite clever converting strings to dates
* Extract parts of a Timestamp with attributes like `month` and `hour`
* Create a `Timedelta` with:
  * Subtracting Timestamps
  * `pd.to_timedelta('2 days 3 hours')`
* Challenge: If the new Congress introduces articles of impeachment on the day they are inaugurated, how long do we have to wait?
* Work through Lerner's exercise 39
