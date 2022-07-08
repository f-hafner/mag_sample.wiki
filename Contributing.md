## Overview

This page explains how to contribute to this repository, mainly for RAs and co-authors. It assumes you have cloned the repository into your workspace on the server.

The two directories for `dataprep/` and `analysis/` each have their own `pipeline.sh` file. These are "master" files that consecutively call all the scripts for setting up the data and doing some analytics. 

Not all of these things have been run with the present structure, so let me know when some things fail. Some known issues that are on my to do list:
- The function calls and variable definitions in the pipeline need to be updated
- The environment is not well documented, and so you may have to `pip install` some additional packages

[This link](https://coderefinery.github.io/git-branch-design/) has some information on branch hygiene and design. There is more info [here](https://coderefinery.github.io/git-collaborative/) on collaborative git.

For now, most work will be done on `dataprep/`, so I focus on this here.

### `dataprep/`
- `helpers/` stores some functions and variables that are used across the dataprep directory
- `main/` has all the scripts
- `temp/` stores the log files from calling the scripts

## Workflow
1. For any particular task that adds a feature, create a new branch called "yourname/feature" and work there. Suppose you write the new file `feature_script.py`
2. Note that all files are called from the level `dataprep`, and so it is best to set your working directory there when writing interactively.
3. Create a temporary script `temppipe.sh` or something which should look like this:
```sh
script_path="main" # note difference to current pipeline
logfile_path="temp/"

python3 -m script_path.some_path.to_file.feature_script.py --option1 --option2 &> $logfile_path/feature_script.log
``` 
4. Run the script from the command line in `dataprep`. If it works, add the function call (last line above) to the `pipeline.sh` and delete `temppipe.sh` 
5. Make pull request 




### Working with the database
Many processes (and therefore users) can read from the database simultaneously, but only one process can write at a time. Thus, if you want to write, make sure that no one else is doing so / intending to. This may need some coordination.


In python, you can work with the database like this:
```python
import sqlite3 as sqlite 
import pandas as pd
from helpers.variables import db_file, databasepath
from helpers.functions import analyze_db

con = sqlite.connect(db_file)

# process some data frame d

with con: # https://docs.python.org/3/library/sqlite3.html#using-the-connection-as-a-context-manager
   d.to_sql(con, "tablename") # see https://pandas.pydata.org/docs/reference/api/pandas.DataFrame.to_sql.html for help


analyze_db(con)
con.close()

```

It is important to close the connection at the end; depending on the size of the table you write `analyze_db` is also important because it can make the database faster.

If you have very large datasets, it may be faster replace `d.to_sql` with the approach as done [here](https://github.com/f-hafner/mag_sample/blob/main/src/dataprep/main/load_proquest/proquest_to_db.py):
- Save `d` to a csv file
- Use the sqlite `.import` utility which is very fast


