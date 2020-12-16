# How to change a relative path
```Python
import os
os.chdir('/home/nava/Nextcloud/NAVA Dev/data source/')
prices_df = pd.read_csv('../data source/curves.csv', index_col=0, parse_dates=True)
```

pay attention to the last and the first part of the path

# How to check the parameters if simple help pop-up does not exist
try to google the packaeg and find source code (probably github)
than use search to navigate to the required location.
It is the most reliable way

