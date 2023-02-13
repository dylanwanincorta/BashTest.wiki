After a formatted xml is created, if we want to generated an unformatted xml, use this line to remove the new line in the end of each line.

In other word, merge lines into one line:

```
tr -d '\n' < tenant_f_clean_nospace.xml > tenant.xml
```