### Issue Log
Total 9 Columns. 364,038 entries. 
DataTypes: int(2 columns - YEAR, MONTH), str(7 columns - SUPPLIER, ITEM CODE, ITEM DESCR., ITEM TYPE, RETAIL SALES, RETAIL TRANSFERS, WAREHOUSE SALES)

#### Inspection
script ran: 'print(df.sample(7))'. several times for quick glimpse of values within datasets / columns, found following:
- ITEM CODE column values displaying whole numbers, unable to find reason for str data type. Consider updating values to INT
- RETAIL SALES col values display dollar values (float), unable to find reason for str data type. Consider updating values to FLOAT
- RETAIL TRANSFERS col values display whole numbers, unable to find reason for str data type. Consider updating values to INT
- WAREHOUSE SALES col values display whole numbers, unable to find reason for str data type. Consider updating values to INT
- ITEM DESCRIPTION includes volume / unit of measurement - consider separating unit of measurement from description (if necessary only)
- noticed outliers with WAREHOUSE SALES with a value as high as 4,438.00 as well as -58. Additionally, noted inconsistent output. Whole number 4,438.00 was output with decimals whereas other whole number outputs do not include the decimal

script ran: 

result = pd.concat([df.isnull().sum(), df.isnull().mean() * 100], axis=1)

result.columns = ['NULL_Count','%']

print(result)

                    NULL_Count         %
    YEAR                       0  0.000000
    MONTH                      0  0.000000
    SUPPLIER                 234  0.064279
    ITEM CODE                  0  0.000000
    ITEM DESCRIPTION           0  0.000000
    ITEM TYPE                  1  0.000275
    RETAIL SALES               9  0.002472
    RETAIL TRANSFERS           0  0.000000
    WAREHOUSE SALES            0  0.000000
  - 234 NULLS found in SUPPLIER column. Only contributes .06% towards the database

script ran: 'print(df[df['SUPPLIER'].isnull()])'
- outputs all suppliers w/ NULL values

script ran: 'print(df.duplicated().sum())'
- output confirms 0 duplicate rows found

script(s) ran: print(df['ITEM TYPE'].unique())
- allows analyst (myself) to see distinct values for future analysis (if necessary)

script(s) ran: print(df[df['ITEM TYPE'].isnull()])
- outputs of those distinct values are NULL
- same can be done fore RETAIL SALES

script(s) ran:
months_per_year = df.groupby('YEAR')['MONTH'].unique()
print(months_per_year)

    YEAR
    2017               [12, 11, 10, 9, 8, 7, 6]
    2018                                 [2, 1]
    2019    [11, 10, 9, 8, 7, 6, 5, 4, 3, 2, 1]
    2020                           [9, 7, 3, 1]
    2026                       [11, 9, 8, 7, 6]
    Name: MONTH, dtype: object
  - output displays which months each year contains
  - allows analyst to see 2019 is the only year that contained all months aside from Dec, perhaps where a significant amount of data is under
  - pd.crosstab(df["YEAR"], df["MONTH"]) allows us to see amount of data within each month / each year

### Source(s)
https://catalog.data.gov/dataset/electric-vehicle-population-data
