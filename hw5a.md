**Load your reshaped file and use Pandas to answer the following questions:**

1. What was the _most frequent_ `Review Date` (i.e. 2000)?
2. What is the overall _mean_ of `Cocoa Percent`?
3. How many reviews include _Madagascar_ as the `Country of Bean Origin`?
4. What is the combined _median_ `Rating` of the seven Central American countries: Belize, Costa Rica, El Salvador, Guatemala, Honduras, Nicaragua, and Panama?
5. True or False: _Looking just at the_ **`Ratings`** _and_ **`Company Location`** _in this dataset, chocolates 
   with companies from_ `Dominican Republic` _have a higher mean rating than those from_ `Portugal`_?_ 


**Enrich the data to produce a set of new derived columns from `Most Memorable Characteristics`.**

You will convert the single 
column to multiple columns, in fact, over 1000 of them:

1. take every entry in every row of the `Most Memorable Characteristics` column and split 
   each characteristic along the commas,
2. convert all of the split characteristics to new columns in a new empty DataFrame,
3. you will end up with a DataFrame with nearly 1095 columns, all with the names of the characteristics,
   the DataFrame will initially be empty.

**Convert all rows to represent the characteristics as a binary value in a single DataFrame.**

Now that you have a DataFrame with all the column names as characteristics let's
fill it with data. To do this, you will take all the rows from the original dataset, 
convert the `Most Memorable Characteristics` in the row to 
a DataFrame where the columns are the name of the characteristic
found and the values in the DataFrame are set to  `1`.

For example, if the string in `Most Memorable Characteristics` is
`"cocoa, vegetal, savory"` then your code will produce a new
DataFrame:

| | cocoa | vegetal | savory |
|:--: | :--: | :--: | :--: |
| | 1 | 1 | 1 |

Once you have this DataFrame, you will find
[`pd.concat()`](https://pandas.pydata.org/pandas-docs/stable/reference/api/pandas.concat.html)
the perfect tool for adding it into the DataFrame we're trying to
build.  In fact, for the naive case, all you will need to do is
concatenate each row to the empty DataFrame of all characteristics
built in the previous part.

**Reduce the columns to only those with more than 11 rows.**

Now that we have a very large DataFrame (matrix) of `1`s and `NaN`s we
can go ahead and convert the `NaN`s to `0`.  Furthermore, over 1000
columns, with mostly `0`s is an unnecessary burden.  You will notice
that only usually only 3 were used to describe a chocolate --
unfortunate, but a stark reminder that these human curated datasets
are already challenging to generate.

We are going to find only the characteristics that have at least 12
rows (distinct chocolate bars) to represent. 


**Save the reduced DataFrame of 1's and 0's.**

We have just performed and operation called "binarization" and this is
a very useful thing to do with categorical and nominal data as found
in the column of characteristics. Once this is completed, we need to
store it for future use in algorithms and tools which can take this
seemingly uninteresting data and bring it to life. 

Save the DataFrame to a file called: `data/chocodb_features_matrix.csv`.




