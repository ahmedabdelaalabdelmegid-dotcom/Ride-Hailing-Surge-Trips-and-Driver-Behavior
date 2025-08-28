# import needed libraries here
import sqlite3
import pandas as pd
# connect with the sql data base
conn=sqlite3.connect("sqllite.db")
1. # Which cities have the highest ride cancellation rates?
highest_cancelation="""
SELECT
city,
COUNT(*) AS total_rides,
COUNT(r.status = 'cancelled') AS cancelled_rides,
ROUND(100.0 * SUM(r.status = 'cancelled') / COUNT(*), 2) AS cancellation_rate_p
FROM p4_rides r
JOIN p4_drivers d
ON r.driver_id = d.driver_id
GROUP BY city
ORDER BY cancellation_rate_pct DESC
LIMIT 1;
"""
df=pd.read_sql_query(highest_cancelation,conn)
print(df)

2. # Does rain increase cancellation rates compared to dry weather?
rain_affects= """
SELECT
CASE WHEN w.rain_mm > 0 THEN 'Rainy' ELSE 'Dry' END AS weather_condition,
COUNT(*) AS total_rides,
SUM(r.status = 'cancelled') AS cancelled_rides,
ROUND(100.0 * SUM(r.status = 'cancelled') / COUNT(*), 2) AS cancellation_rate_p
FROM p4_rides r
JOIN p4_drivers d
ON r.driver_id = d.driver_id
JOIN p4_weather w
ON d.city = w.city
AND DATE(r.request_ts) = DATE(w.dt)
GROUP BY weather_condition
ORDER BY cancellation_rate_pct DESC;"""
df=pd.read_sql_query(rain_affects,conn)
print(df)


3. # At what times of day is surge pricing highest?
surge="""
SELECT
strftime('%H', r.request_ts) AS hour_of_day,
ROUND(AVG(r.surge_mult), 2) AS avg_surge
FROM p4_rides r
GROUP BY hour_of_day
ORDER BY avg_surge DESC;"""
df=pd.read_sql_query(surge,conn)
print(df)

4. # Do surge rides have longer ETAs (pickup times)?
Surge_ETAs = """
SELECT
CASE WHEN r.surge_mult > 1 THEN 'Surge ride' ELSE 'Not Surge' END A
AVG(eta_req_s) AS [Average ETAs]
FROM p4_rides r
GROUP BY [Kind of ride]
ORDER BY [Average ETAs] DESC;
"""
df=pd.read_sql_query(Surge_ETAs,conn)
display(df)

5. #  How does average fare change with surge levels across cities?
fare_change = """
SELECT
city,
CASE
WHEN surge_mult = 1 THEN 'NO surge'
WHEN surge_mult > 1 AND surge_mult <= 1.2 THEN 'Low surge'
WHEN surge_mult > 1.2 AND surge_mult <= 1.4 THEN 'Mid surg
WHEN surge_mult > 1.4 THEN 'High surge'
END AS [Surge level],
ROUND(AVG(fare_usd), 3) AS [Average fare]
FROM p4_drivers AS d
JOIN p4_rides AS r ON d.driver_id = r.driver_id
GROUP BY city, [Surge level]
ORDER BY city,[Surge level];
"""
df=pd.read_sql_query(fare_change,conn)
display(df)

6. #  Are trips longer when it rains?
#Step 1: Load data
rides_table = pd.read_sql("SELECT ride_id, driver_id, trip_s, request_ts FROM p4_ri
drivers_table = pd.read_sql("SELECT driver_id, city FROM p4_drivers;", conn)
weather_table = pd.read_sql("SELECT city, dt, rain_mm FROM p4_weather;", conn)
#Step 2: Prepare dates
rides_table['date'] = pd.to_datetime(rides_table['request_ts']).dt.date
weather_table['dt'] = pd.to_datetime(weather_table['dt']).dt.date
#Step 3: Merge data
rides_table = rides_table.merge(drivers_table, on='driver_id')
rides_table = rides_table.merge(weather_table, left_on=['city', 'date'], right_on=[
#Step 4: Flag rainy days
rides_table['Weather Condition'] = rides_table['rain_mm'] > 0
#Step 5: Compare average trip duration
proj_result = rides_table.groupby('Weather Condition')['trip_s'].mean().reset_index
proj_result['Weather Condition'] = proj_result['Weather Condition'].map({True: 'Rai
proj_result.rename(columns={'trip_s': 'Average Trip Duration Per Seconds'}, inplace
#Step 6: Display
display(proj_result)

7. # Who are the top 20 drivers by ride volume?
#Step 1: Load rides data
rides_table = pd.read_sql("SELECT driver_id FROM p4_rides;", conn)
#Step 2: Count rides per driver
proj_result_top_20_drivers = rides_table['driver_id'].value_counts().head(20).reset
proj_result_top_20_drivers.columns = ['driver_id', 'ride_count']
#Step 3: Display
print(proj_result_top_20_drivers)

8. # Who are the top 20 drivers by revenue earned?
drivers = """
SELECT
drivers.driver_id,
drivers.city,
SUM(rides.fare_usd) AS total_revenue
FROM
p4_rides AS rides
JOIN
p4_drivers AS drivers
ON rides.driver_id = drivers.driver_id
WHERE
rides.status = 'completed'
GROUP BY
drivers.driver_id,
drivers.city
ORDER BY
total_revenue DESC
LIMIT 10;
"""
top_drivers = pd.read_sql_query(drivers, conn)
print(top_drivers)
driver_id city

9. # What hours of the day see the most trips?
hours = """
SELECT
strftime('%H', request_ts) AS hour,
COUNT(*) AS total_trips
FROM
p4_rides
GROUP BY
hour
ORDER BY
total_trips DESC;
"""
busy_hours = pd.read_sql_query(hours, conn)
print(busy_hours)

10. # How do fares differ for cancelledvs completed rides?
query_10 = """
SELECT
status,
COUNT(*) AS total_rides,
ROUND(AVG(fare_usd), 2) AS avg_fare,
ROUND(MIN(fare_usd), 2) AS min_fare,
ROUND(MAX(fare_usd), 2) AS max_fare,
ROUND(SUM(fare_usd), 2) AS total_revenue,
ROUND(AVG(trip_s) / 60, 2) AS avg_trip_minutes
FROM p4_rides
WHERE status IN ('completed', 'cancelled')
GROUP BY status
ORDER BY status
"""
df_10 = pd.read_sql_query(query_10, conn)
df_10.to_csv('question_10_fare_comparison.csv', index=False)
print("✅ Question 10 analysis completed!")
print("📄 Exported to question_10_fare_comparison.csv")
# Display results
display(df_10)

11. #  What are the most commonreasons for cancellations?
query_10 = """
SELECT
status,
COUNT(*) AS total_rides,
ROUND(AVG(fare_usd), 2) AS avg_fare,
ROUND(MIN(fare_usd), 2) AS min_fare,
ROUND(MAX(fare_usd), 2) AS max_fare,
ROUND(SUM(fare_usd), 2) AS total_revenue,
ROUND(AVG(trip_s) / 60, 2) AS avg_trip_minutes
FROM p4_rides
WHERE status IN ('completed', 'cancelled')
GROUP BY status
ORDER BY status
"""
df_10 = pd.read_sql_query(query_10, conn)
df_10.to_csv('question_10_fare_comparison.csv', index=False)
print("✅ Question 10 analysis completed!")
print("📄 Exported to question_10_fare_comparison.csv")
# Display results
display(df_10)

12. # Does ETA increase in rainy weather?
rides_df = pd.read_sql_query("SELECT ride_id, driver_id, eta_req_s, request_ts FROM
drivers_df = pd.read_sql_query("SELECT driver_id, city FROM p4_drivers;", conn)
weather_df = pd.read_sql_query("SELECT city, dt, rain_mm FROM p4_weather;", conn)
rides_df['request_date'] = pd.to_datetime(rides_df['request_ts']).dt.date
weather_df['dt'] = pd.to_datetime(weather_df['dt']).dt.date
rides_with_city = rides_df.merge(drivers_df, on='driver_id', how='left')
merged_df = rides_with_city.merge(weather_df, left_on=['city', 'request_date'], rig
merged_df['rained'] = merged_df['rain_mm'] > 0
eta_comparison = merged_df.groupby('rained')['eta_req_s'].mean().reset_index()
eta_comparison['rained'] = eta_comparison['rained'].map({True: 'Rainy', False: 'Dry
from IPython.display import display
display(eta_comparison.rename(columns={'eta_req_s': 'avg_eta_sec'}))

13. # What % of rides have surge pricing?
rides_df = pd.read_sql_query("SELECT ride_id, surge_mult FROM p4_rides;", conn)
rides_df['is_surge'] = rides_df['surge_mult'] > 1
total_rides = len(rides_df)
surge_rides = rides_df['is_surge'].sum()
percent_surge = (surge_rides / total_rides) * 100
print(f"Percentage of rides with surge pricing: {percent_surge:.2f}%")

14. #  Do high winds (>20 kph) make people cancel more often?
completion = """
SELECT
CASE
WHEN (julianday(r.request_ts) - julianday(d.signup_dt)) < 90 THEN 'New'
ELSE 'Experienced'
END AS [Driver tenure],
ROUND(100.0 * SUM(CASE WHEN r.status = 'completed' THEN 1 ELSE 0 END) / COUNT(*
COUNT(*) AS [Total trips]
FROM p4_rides AS r
JOIN p4_drivers AS d USING (driver_id)
GROUP BY [Driver tenure]
ORDER BY [Completion rate %] DESC;
"""
df = pd.read_sql_query(completion, conn)
display(df)

15. # Do newer drivers complete fewer rides than older ones?
completion = """
SELECT
CASE
WHEN (julianday(r.request_ts) - julianday(d.signup_dt)) < 90 THEN 'New'
ELSE 'Experienced'
END AS [Driver tenure],
ROUND(100.0 * SUM(CASE WHEN r.status = 'completed' THEN 1 ELSE 0 END) / COUNT(*
COUNT(*) AS [Total trips]
FROM p4_rides AS r
JOIN p4_drivers AS d USING (driver_id)
GROUP BY [Driver tenure]
ORDER BY [Completion rate %] DESC;
"""
df = pd.read_sql_query(completion, conn)
display(df)
