# Read CSV File

# DataFrame _ Rename column
```python
df.rename(columns={'oldName1': 'newName1', 'oldName2': 'newName2'}, inplace=True)
```
# DataFrame _ Index
* Get index 
 
```python
np.argmax(df['Gold'])
```

```python
(Max_gold,max_country)= max((v,i) for i,v in enumerate(df['Gold']))
 print(df.iloc[max_country].name)
```  

```python
df[df['Gold'] == max(df['Gold'])].index.tolist()
```
# DataFrame _ position
## multiple columns
`df[['Col_1','Col_2']]`
## Row by index
`df.loc('Alabama')`
## ILOC[]
## ix



