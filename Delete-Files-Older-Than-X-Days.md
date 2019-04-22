Delete Files Older Than X Days
Let the following command help you find and delete files older than X days:
# find [/path/to/files] -type f -mtime +[num_days] -exec rm {} \;
You can add in additional fields to look for specific file names or narrow your time to minutes instead of days, etc.