# Error 2020
## Problem
Upgrade SOMO and try to backup the old database

## Solution
You need to backup the file manually.
Check the installation path:
`/var/www/html/monitor`

Search for any file that ends with `.db`

If you can't find any file, you don't have any existing database.
To continue with the upgrade, remove the folder `/var/www/html/monitor`

### Additional help
[Open a issue](https://github.com/didiatworkz/screenly-ose-monitoring/issues/new?assignees=didiatworkz&labels=question&template=help.md&title=Error%202020)