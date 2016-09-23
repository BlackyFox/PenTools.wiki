# CSV modifications

In order to customize this tool to your need, you can, add or remove some tools. To do so, you only need to work in the CSV file `gitList.csv`.
The file have the following patterns:

url | name | setup
----|------|------
The repository's link | The tool's name (will be the directory name) | The bash command to configure/install it
"https://github.com/tcstool/NoSQLMap" | "NoSQLMap" | "python setup.py build && python setup.py install"

Every entry must be written between double quotes and separated by commas.
If no configuration is required you only need to set it setup entry to `"NA"`:
```csv
url,name,setup
"https://github.com/tcstool/NoSQLMap","NoSQLMap","python setup.py build && python setup.py install"
"https://github.com/danielmiessler/SecLists","SecLists","NA"
```