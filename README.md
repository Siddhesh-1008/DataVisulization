

# 📊 Data Visualization Revision Notes (Matplotlib + Seaborn)

## Imports

```python
import pandas as pd
import numpy as np
import matplotlib.pyplot as plt
import seaborn as sns
```

---

# 🎨 Matplotlib

## Create Sample Data

```python
x = np.linspace(0,5,11)
y = x**2
```

**Purpose:** Generate evenly spaced values and create dependent variable.

---

## Line Plot

```python
plt.plot(x,y)
```

**Purpose:** Draw a line graph.

---

## Title

```python
plt.title("GRAPH")
```

**Purpose:** Add graph title.

---

## X Label

```python
plt.xlabel("X AXIS")
```

**Purpose:** Label x-axis.

---

## Y Label

```python
plt.ylabel("Y AXIS")
```

**Purpose:** Label y-axis.

---

## Subplots

```python
plt.subplot(2,2,1)
```

**Syntax**

```python
plt.subplot(rows, cols, position)
```

**Purpose:** Create multiple graphs in one canvas.

---

## Figure

```python
fig = plt.figure()
```

**Purpose:** Create blank canvas.

---

## Add Axes

```python
ax1 = fig.add_axes([0.1,0.1,0.8,0.8])
```

**Purpose:** Define graph area inside figure.

**Format**

```python
[left,bottom,width,height]
```

Range:

```text
0 to 1
```

---

## Plot on Axes

```python
ax1.plot(x,y)
```

**Purpose:** Plot graph on custom axes.

---

## Multiple Axes

```python
ax2 = fig.add_axes([0.3,0.5,0.2,0.2])
```

**Purpose:** Create graph inside graph.

---

## Scatter Plot

```python
plt.scatter(x,y)
```

**Purpose:** Show relationship between variables.

---

## Histogram

```python
plt.hist(x)
```

**Purpose:** Frequency distribution.

---

## Box Plot

```python
plt.boxplot(x)
```

**Purpose:** Detect

* Median
* Quartiles
* Outliers

---

## Save Figure

```python
plt.savefig("BASIC_PLOT.png")
```

**Purpose:** Save graph as image.

---

## Read Image

```python
import matplotlib.image as mpimg

img = mpimg.imread('images.jpeg')
```

**Purpose:** Read image file.

---

## Display Image

```python
plt.imshow(img)
```

**Purpose:** Display image.

---

## Hide Axis

```python
plt.axis('off')
```

**Purpose:** Remove axis labels and ticks.

---

## Crop Image

```python
cropped_img = img[50:200,100:300]
```

**Purpose:** Crop image using slicing.

---

## Line Color

```python
ax1.plot(x,y,color='pink')
```

Common Colors:

```python
'red'
'green'
'blue'
'black'
'yellow'
'pink'
```

---

# 📈 Distribution Plots (Seaborn)

## Load Dataset

```python
df = sns.load_dataset('tips')
```

---

## Unique Values

```python
df['size'].unique()
```

**Purpose:** View unique values.

---

## Displot

```python
sns.displot(df['total_bill'],bins=5)
```

**Purpose:** Distribution of numerical data.

---

## Displot with KDE

```python
sns.displot(
    df['total_bill'],
    bins=5,
    kde=True
)
```

**Purpose:** Histogram + Density Curve.

---

## Histplot

```python
sns.histplot(
    df['total_bill'],
    bins=5,
    kde=True
)
```

**Purpose:** Frequency distribution.

---

## Histplot Color

```python
sns.histplot(
    df['total_bill'],
    bins=5,
    kde=True,
    color='pink'
)
```

---

## Joint Plot (Regression)

```python
sns.jointplot(
    x='total_bill',
    y='tip',
    data=df,
    kind='reg'
)
```

**Purpose:** Relationship between two numerical variables + regression line.

---

## Joint Plot KDE

```python
sns.jointplot(
    x='total_bill',
    y='tip',
    data=df,
    kind='kde'
)
```

**Purpose:** Joint density distribution.

---

## Pair Plot

```python
sns.pairplot(df)
```

**Purpose:** Compare all numerical columns.

---

## Pair Plot with Hue

```python
sns.pairplot(
    df,
    hue='sex'
)
```

**Purpose:** Different categories in different colors.

---

## Pair Plot with Palette

```python
sns.pairplot(
    df,
    hue='size',
    palette='rainbow'
)
```

---

## Rug Plot

```python
sns.rugplot(df)
```

**Purpose:** Show individual observations on axis.

---

# 📊 Categorical Plots

## Count Plot

```python
sns.countplot(
    x='sex',
    hue='smoker',
    data=df
)
```

**Purpose:** Frequency count of categories.

Equivalent:

```python
df['sex'].value_counts()
```

---

## Bar Plot

```python
sns.barplot(
    x='sex',
    y='total_bill',
    data=df
)
```

**Purpose:** Compare category-wise average values.

Default estimator:

```python
mean
```

---

## Bar Plot with Estimator

```python
sns.barplot(
    x='sex',
    y='total_bill',
    data=df,
    estimator=sum
)
```

**Purpose:** Change aggregation calculation.

Examples:

```python
sum
max
min
np.median
```

---

## Box Plot

```python
sns.boxplot(
    x='tip',
    y='day',
    data=df,
    palette='rainbow'
)
```

**Purpose:**

* Minimum
* Q1
* Median
* Q3
* Maximum
* Outliers

---

## Violin Plot

```python
sns.violinplot(
    x='day',
    y='total_bill',
    data=df
)
```

**Purpose:**

Boxplot + KDE

Shows:

* Distribution
* Density
* Spread

---

## Strip Plot

```python
sns.stripplot(
    x='day',
    y='total_bill',
    data=df
)
```

**Purpose:** Display all individual points.

Limitation:

```text
Points may overlap
```

---

## Swarm Plot

```python
sns.swarmplot(
    x='day',
    y='total_bill',
    data=df
)
```

**Purpose:** Strip plot without overlapping points.

---

## Combined Violin + Swarm

Common technique:

```python
sns.violinplot(...)
sns.swarmplot(...)
```

**Purpose:** Distribution + actual observations.

---

# 🔥 Matrix Plots

## Correlation Matrix

```python
tipscorr = tips[
    ['total_bill','tip','size']
]
```

---

## Correlation

```python
tipscorr.corr()
```

**Purpose:** Measure relationship between variables.

Range:

```text
+1 → perfect positive
0  → no relation
-1 → perfect negative
```

---

## Heatmap

```python
sns.heatmap(
    tipscorr.corr(),
    annot=True
)
```

**Purpose:** Visualize correlation using colors.

---

## Cluster Map

```python
sns.clustermap(
    tipscorr.corr()
)
```

**Purpose:** Heatmap + clustering tree.

---

## Pivot Table

```python
pvtflight = flights.pivot_table(
    values='passengers',
    index='month',
    columns='year'
)
```

**Purpose:** Convert data into matrix form.

---

## Heatmap using Pivot Table

```python
sns.heatmap(pvtflight)
```

**Purpose:** Visualize matrix values.

---

# 📉 Regression Plots

## Regression Plot

```python
sns.regplot(
    x='total_bill',
    y='tip',
    data=df
)
```

**Purpose:** Scatter plot + best fit line.

---

### X Variable

```text
Independent Variable
```

Example:

```python
total_bill
```

---

### Y Variable

```text
Dependent Variable
```

Example:

```python
tip
```

---

## LM Plot

```python
sns.lmplot(
    x='total_bill',
    y='tip',
    data=df,
    hue='sex',
    palette='rainbow',
    markers=['o','v']
)
```

**Purpose:** Regression plot with category separation.

---

# 🚀 Interview Quick Revision

| Plot       | Purpose                    |
| ---------- | -------------------------- |
| plot       | Line graph                 |
| scatter    | Relationship               |
| hist       | Frequency distribution     |
| boxplot    | Outliers & quartiles       |
| displot    | Distribution               |
| histplot   | Histogram                  |
| jointplot  | Relation between 2 vars    |
| pairplot   | All numerical relations    |
| rugplot    | Individual observations    |
| countplot  | Category count             |
| barplot    | Category aggregation       |
| boxplot    | Quartiles & outliers       |
| violinplot | Density + distribution     |
| stripplot  | Raw points                 |
| swarmplot  | Non-overlapping points     |
| heatmap    | Color matrix               |
| clustermap | Clustered heatmap          |
| regplot    | Regression line            |
| lmplot     | Regression with categories |



# 🏏 IPL Data Analysis Revision Notes

## Import Libraries

```python
import numpy as np
import pandas as pd
import seaborn as sns
import matplotlib.pyplot as plt
import warnings

warnings.filterwarnings("ignore")
```

**Purpose:** Import required libraries and suppress warnings.

---

## Read Dataset

```python
df = pd.read_csv("IPL.csv")
```

**Purpose:** Load CSV file into DataFrame.

---

## View Data

### First 5 Rows

```python
df.head()
```

### Last 5 Rows

```python
df.tail()
```

### Random Rows

```python
df.sample()
```

---

## Dataset Information

### Data Types + Null Values

```python
df.info()
```

### Shape

```python
df.shape
```

### Rows

```python
df.shape[0]
```

### Columns

```python
df.shape[1]
```

### Total Elements

```python
df.size
```

### Column Names

```python
df.columns
```

---

## Missing Values

### Null Count Per Column

```python
df.isnull().sum()
```

### Check Any Null Exists

```python
df.isnull().any()
```

---

# 📊 Value Counts

### Team Wins Count

```python
df['match_winner'].value_counts()
```

Returns:

```text
Gujarat      12
Rajasthan    10
...
```

---

### Most Frequent Winner

```python
df['match_winner'].value_counts().idxmax()
```

**Purpose:** Returns team name.

Example:

```text
Gujarat
```

---

### Maximum Count Only

```python
df['match_winner'].value_counts().max()
```

**Purpose:** Returns count only.

Example:

```text
12
```

---

# 📈 Barplot Using value_counts()

```python
match_wins = df['match_winner'].value_counts()

sns.barplot(
    x=match_wins.index,
    y=match_wins.values,
    palette='rainbow'
)

plt.xlabel("WINNER TEAM NAMES")
plt.ylabel("NO OF WINS")
```

### Important

```python
match_wins.index
```

Returns categories.

```python
match_wins.values
```

Returns counts.

---

# Toss Decision Trends

### Countplot

```python
sns.countplot(
    x='toss_decision',
    data=df,
    palette='rainbow'
)

plt.title("TOSS DECISION TRENDS")
```

**Purpose:** Count batting vs field choices.

---

# Toss Winner vs Match Winner

### Count Matches

```python
count = df[
    df['toss_winner'] ==
    df['match_winner']
]['match_id'].count()
```

---

### Percentage

```python
percentage = (
    count * 100
) / df.shape[0]
```

---

### Filter Rows

```python
df[
    df['toss_winner'] ==
    df['match_winner']
]
```

**Purpose:** Teams winning toss and match.

---

# Won By Runs vs Wickets

### Frequency

```python
df['won_by'].value_counts()
```

---

### Countplot

```python
sns.countplot(
    x='won_by',
    data=df
)
```

---

# Player Of The Match

### Count Awards

```python
df['player_of_the_match'].value_counts()
```

---

### Most Awards Winner

```python
df['player_of_the_match'].value_counts().idxmax()
```

Returns:

```text
Kuldeep Yadav
```

---

### Maximum Awards Count

```python
df['player_of_the_match'].value_counts().max()
```

Returns:

```text
4
```

---

### Store Result

```python
pom = df['player_of_the_match'].value_counts()
```

---

### Figure Size

```python
plt.figure(figsize=(12,6))
```

---

### Barplot

```python
sns.barplot(
    x=pom.index,
    y=pom.values
)
```

---

### Rotate Labels

```python
plt.xticks(rotation=90)
```

---

### Display Plot

```python
plt.show()
```

---

# Top Scorers

### Frequency Count

```python
df['top_scorer'].value_counts()
```

---

### Top 2

```python
top = df['top_scorer'].value_counts().head(2)
```

---

### Pandas Plot

```python
top.plot(kind='bar')
```

Common Types:

```python
kind='bar'
kind='line'
kind='hist'
kind='pie'
```

---

# Best Bowling Figures

### Extract Wickets

Example:

```text
5--10
4--15
```

---

### Lambda + Split

```python
df['highest_wickets'] = (
    df['best_bowling_figure']
    .apply(
        lambda x:
        x.split("--")[0]
    )
)
```

---

### Convert To Integer

```python
df['highest_wickets'] = (
    df['highest_wickets']
    .astype(int)
)
```

---

### GroupBy + Sum

```python
top_bowlers = (
    df.groupby('best_bowling')
      ['highest_wickets']
      .sum()
      .sort_values(
          ascending=False
      )
)
```

---

### Plot

```python
top_bowlers.plot(
    kind='bar'
)
```

---

# Venues

### Venue Counts

```python
df['venue'].value_counts()
```

---

### Most Used Venue

```python
df['venue'].value_counts().idxmax()
```

Returns:

```text
Wankhede Stadium, Mumbai
```

---

### Barplot

```python
max_venues = (
    df['venue']
    .value_counts()
)

sns.barplot(
    x=max_venues.index,
    y=max_venues.values
)
```

---

# Highest Margin Win

### Filter Run Victories

```python
df[
    df['won_by'] == 'Runs'
]
```

---

### Sort Descending

```python
df[
    df['won_by'] == 'Runs'
].sort_values(
    by='margin',
    ascending=False
)
```

---

### Top Result

```python
df[
    df['won_by'] == 'Runs'
].sort_values(
    by='margin',
    ascending=False
).head(1)
```

---

# Highest Individual Score

### Maximum Score

```python
df['highscore'].max()
```

---

### Row Having Max Score

```python
df[
    df['highscore']
    ==
    df['highscore'].max()
]
```

---

### Select Specific Columns

```python
df[
    df['highscore']
    ==
    df['highscore'].max()
][
    ['top_scorer']
]
```

---

### Multiple Columns

```python
df[
    df['highest_wickets']
    ==
    df['highest_wickets'].max()
][
    ['best_bowling',
     'best_bowling_figure']
]
```

---

# 🎯 Most Important Interview Commands

```python
df.head()
df.info()
df.shape
df.columns
df.isnull().sum()

df['col'].value_counts()

df['col'].value_counts().idxmax()

df['col'].value_counts().max()

df.groupby('col')['num'].sum()

df.groupby('col')['num'].mean()

df.groupby('col')['num'].count()

df.sort_values(
    by='col',
    ascending=False
)

df.nlargest(5,'col')

df[
    df['col']==value
]

df['col'].apply(
    lambda x:
    x.split('--')[0]
)

df['col'].astype(int)

sns.countplot()

sns.barplot()

plt.figure(figsize=(12,6))

plt.xticks(rotation=90)

plt.show()
```

### Memory Trick 🚀

```text
head()        → view data
info()        → metadata
shape         → rows, columns
value_counts  → frequency
idxmax()      → name having max value
max()         → maximum value
groupby()     → split → apply → combine
sort_values() → sorting
apply()       → custom function
astype()      → datatype conversion
countplot()   → count categories
barplot()     → compare values
```
