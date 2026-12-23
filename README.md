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
  - allows analyst to see that no year is complete, while also displaying 2021-2025 not being included / missing
  - pd.crosstab(df["YEAR"], df["MONTH"]) allows us to see amount of data within each month / each year

### Conversion Testing
errors='coerce turns anything that cannot be read as a # into a NaN instead of raising an error
converted = pd.to_numeric(df['RETAIL SALES'], errors='coerce') 

converted is a new series, failed is True where original had a value but produced NaN during conversion (rows that stop the column from being numeric)
failed = df['RETAIL SALES'].notna() & converted.isna()

print(failed.sum())
print(df.loc[failed, 'RETAIL SALES'].sample(44))

    44
    195263    1,291.69
    271264    1,170.00
    117867    1,004.00
    79153     2,739.00
    3432      1,208.51
    353754    1,249.00
    340492    1,005.20
    143274    1,417.00
    353735    1,138.36
    60095     1,231.24
    302156    1,101.39
    26280     1,035.00
    119706    1,615.23
    155686    1,198.00
    45002     2,923.00
    33947     2,192.00
    106780    1,110.76
    67964     1,445.00
    82854     1,816.49
    313658    1,063.00
    157919    1,293.00
    168177    1,494.00
    71583     1,482.17
    104907    1,033.00
    340514    1,364.00
    180544    1,373.00
    56380     2,666.00
    273351    1,616.60
    355759    1,080.89
    221397    1,201.40
    22998     1,809.00
    133043    1,084.00
    169899    1,710.80
    37260     1,199.43
    11611     1,570.00
    157443    1,022.00
    145031    1,752.45
    15020     1,168.43
    315630    1,065.28
    107299    1,118.00
    46773     1,059.00
    69981     1,174.00
    182371    1,072.67
    48400     1,327.43
    Name: RETAIL SALES, dtype: str

### Source(s)
https://catalog.data.gov/dataset/warehouse-and-retail-sales
