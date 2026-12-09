# Finalized-Project-1

### Findings
- Total column count can most likely be reduced to 14 columns with adjusted data types below in the Adjusted Fields section
- 18 columns. 17 columns with string data type. 1 column with float data type. Column data types are not yet optimized - 'Timestamp' column = date, 'How old are you?' column = int, 'What is your annual salary?' column = float, etc. Optimizing column data types allow for opportunities of aggregate analysis such as the average annual salary recorded.  
- Additionally, columns titles can be optimized to provide a more brief, cleaner description of the rows/data within a column. 'What is your annual salary?' = 'Salary', 'How old are you?' = 'Age', 'Please indicate the currency' = 'Currency Type', etc.
- Following columns deemed unnecessary due to the lack of useful information that can drive/influence business decisions: 'If your job title needs additional context, please clarify here', 'If other, please indicate the currency here', 'If your income needs additional context, please provide it here'.
- NULL values found in several columns such as 'Industry', 'Job Title', 'Race', 'Gender', etc. Although some of these values are within columns that can be utilized to find additional key information during analysis, the missing percentage per column indicates low severity for crucial key information columns being no greather than 1% of missing / bad data. 

##### Original Fields & Data Types
Data Types Summary: float(1), str(17)
- 'Timestamp', 
- 'How old are you?', 
- 'What industry do you work in?', 
- 'Job title', 
- 'If your job title needs additional context, please clarify here:', 
- "What is your annual salary? (You'll indicate the currency in a later question. If you are part-time or hourly, please enter an annualized equivalent -- what you would earn if you worked the job 40 hours a week, 52 weeks a year.)", 
- 'How much additional monetary compensation do you get, if any (for example, bonuses or overtime in an average year)? Please only include monetary compensation here, not the value of benefits.' = int, 
- 'Please indicate the currency', 
- 'If "Other," please indicate the currency here: ', 
- 'If your income needs additional context, please provide it here:', 
- 'What country do you work in?', 
- "If you're in the U.S., what state do you work in?", 
- 'What city do you work in?', 
- 'How many years of professional work experience do you have overall?', 
- 'How many years of professional work experience do you have in your field?', 
- 'What is your highest level of education completed?', 
- 'What is your gender?', 
- 'What is your race? (Choose all that apply.)'

##### Adjusted Fields & Data Types
Data Types Summary: date(1), str(8), int(2), float(2)
- Timestamp = date,
- Age = int,
- Industry = str,
- Job Title = str,
- Annual Salary = float,
- Additional Monetary Compensation = float,
- Indicate Currency = str,
- Working Country = str,
- Working City = str,
- Years of Experience in Field = int,
- Highest Level of Education = str,
- Gender = str,
- Race = str



## Sources
https://oscarbaruffa.com/messy/
