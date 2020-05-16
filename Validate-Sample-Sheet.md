
# VERIFYING AN ILLUMINA SAMPLE SHEET


```python
import pandas as pd

csv_in = '2020-05-14_NovaSeq.csv'
```

## CREATE A DataFrame CALLED `df` FROM THE CSV


```python
# Create a pandas DataFrame from CSV Formatting all data as strings since all data is qualitative
df = pd.read_csv(csv_in, dtype='str')

# Get rid of the empty "NA" rows that Excel loves to include...
df.dropna(inplace=True)

# Print some summary statistics using "f-strings"
print(f'Rows:   {len(df)}')
print(f'Plates: {df.plate.nunique()}\n')

# Preview the first 5 rows
df[:5]
```

    Rows:   384
    Plates: 4
    





<div>
<style scoped>
    .dataframe tbody tr th:only-of-type {
        vertical-align: middle;
    }

    .dataframe tbody tr th {
        vertical-align: top;
    }

    .dataframe thead th {
        text-align: right;
    }
</style>
<table border="1" class="dataframe">
  <thead>
    <tr style="text-align: right;">
      <th></th>
      <th>sample-number</th>
      <th>plate</th>
      <th>well</th>
      <th>rawSample-name</th>
      <th>sample-name</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>0</th>
      <td>1</td>
      <td>1</td>
      <td>A01</td>
      <td>15-4-SW-2-1</td>
      <td>15-4-SW-2-1</td>
    </tr>
    <tr>
      <th>1</th>
      <td>2</td>
      <td>1</td>
      <td>A02</td>
      <td>15-4-SW-3-2</td>
      <td>15-4-SW-3-2</td>
    </tr>
    <tr>
      <th>2</th>
      <td>3</td>
      <td>1</td>
      <td>A03</td>
      <td>17-100-SW-A</td>
      <td>17-100-SW-A-1-1-37</td>
    </tr>
    <tr>
      <th>3</th>
      <td>4</td>
      <td>1</td>
      <td>A04</td>
      <td>17-100-SW-A</td>
      <td>17-100-SW-A-1-3-30</td>
    </tr>
    <tr>
      <th>4</th>
      <td>5</td>
      <td>1</td>
      <td>A05</td>
      <td>17-100-SW-B</td>
      <td>17-100-SW-B-1-1-30</td>
    </tr>
  </tbody>
</table>
</div>



## CHECKING SAMPLE COUNT PER PLATE
- Each `plate` should have **96** rows


```python
plates = df['plate'].value_counts()
bad_plates = plates[plates != 96]
try:
    assert len(bad_plates) == 0
    print(f'[PASS] All {len(plates)} plates have 96 samples!')
except AssertionError:
    print(f'[FAIL] Found {len(bad_plates)} of {len(plates)} that do not have 96 samples...')
    print(bad_plates)
```

    [PASS] All 4 plates have 96 samples!


## CHECKING FOR DUPLICATE SAMPLE NAMES
- `sample-name` should be unique


```python
duplicates = df[df['sample-name'].duplicated()]
try:
    assert len(duplicates) == 0
    print('[PASS] All sample names are unique!')
except AssertionError:
    print(f'[FAIL] Found {len(duplicates)} duplicate sample names...')
    print(duplicates)
    
```

    [PASS] All sample names are unique!


## COMPARING THE SAMPLE NAME WITH THE RAW SAMPLE NAME
- `sample-name` should start with `rawSample-name`


```python
bad_rows = df.iloc[pd.np.where(df['sample-name'].str.startswith(df['sample-name']) == False)]
try:
    assert len(bad_rows) == 0
    print('[PASS] Every sample-name starts with its rawSample-name!')
except AssertionError:
    print(f'[FAIL] Found {len(bad_rows)} rows where sample-name does not contain rawSample-name')

```

    [PASS] Every sample-name starts with its rawSample-name!


## CHECKING THE LENGTH OF SAMPLE NAMES
- `sample-name` should be 100 characters or less


```python
bad_rows = df[df['sample-name'].str.len() > 100]
try:
    assert len(bad_rows) == 0
    print('[PASS] All sample names are 100 characters or less!')
except AssertionError:
    print(f'[FAIL] Found {len(bad_rows)} bad rows...\n')
    print(bad_rows)
```

    [PASS] All sample names are 100 characters or less!


## CHECKING THE FORMATTING OF SAMPLE NAMES 
- `sample-name` should only contain: [a-z], [A-Z], [0-9] or '-'
- `sample-name` should not start or end with '-'


```python
bad_rows = df[df['sample-name'].str.match(r'^[a-zA-Z0-9]+[a-zA-Z0-9\-]+[a-zA-Z0-9]$') == False]
try:
    assert len(bad_rows) == 0
    print('[PASS] All sample names are properly formatted!')
except AssertionError:
    print(f'[FAIL] Found {len(bad_rows)} bad rows...')
    print(bad_rows)
```

    [PASS] All sample names are properly formatted!


## Everything appears to be in order...


```python

```


