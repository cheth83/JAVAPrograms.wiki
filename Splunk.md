
**fields** - in search result, fields are displayed in the left column.  
if we want to limit those fields: `| fields field_names`  
if we don't want a particular field to be displayed: `| fields - field_names`  

### commands

`index=index_here sourcetype="sourcetype_here" "trace_id" "search_text"| spath executionTime | search executionTime=* | timechart max(executionTime) as "max(ms)"`

**stats**  
`| stats count by user` (all user's by count - users will be listed in first column, count in second column)  
`| stats count by http_content_type`  
`| eval type=if(http_content_type LIKE "image%","graphic","other")`  
`| stats sum(count) as total by type`  

**chart**  
`| chart count over host by httpMethod` (value of host is x axis (in first column), all different httpMethod's are in each new column with count as values as y axis)  

**timechart**  
`| timechart count by status` (x axis represents date/time, by default it's charts by day. each status will be new columns with count as values)  
`| addtotals` (to display Total column at the end of the table)  
`| search Total > 4` (search command)  
`| sort -Total` (sort in descending order)  

`| timechart span=1h count by sourcetype` (to change x axis to hr than day)  
`| rename access_combined as webSales, vendor_sales as retailSales`  

**table**  
`| table clientip, JSESSIONID, product_name, action, duration, eventcount, price`

**transaction**  
`| transaction clientip startswith=action="addtocart" endswith=action="purchase"`  
`| transaction status maxspan=5m` (transactions whose start and end time are within 5mins)  

**search**  
`| search sourcetype=access_combined AND sourcetype=cisco_wsa_squid`  

**eval**  
`| eval durationMinutes=round(duration/60,1)` (durationMinutes is the variable that can be used further in the query)  
`| eval discount = discount."%"` (concatenates % symbol at the end)  

`| search access_combined > vendor_sales*2` (no result because search command can't compare values from 2 fields)  
`| where access_combined > vendor_sales*2` (where works fine here)  


**extract fields** using regular expression or delimiter  
**field alias**  
**tags**  
**eventtype**  
**macros**  
**data models/Pivot**  

**if we want only few characters from timestamp, eval, substr method is used to fetch only first 10 chars**  
`index=xxx sourcetype=yyy | spath name   | search name="http.response"   | spath url   | search url="any_url"   | spath method   | search method=GET  | spath elapsedMs   | search elapsedMs=* | spath timestamp | eval date=substr(timestamp, 1, 10) | table date, elapsedMs`  




