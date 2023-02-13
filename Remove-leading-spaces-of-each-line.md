This command is useful when change the formatted xml back to an unformatted one.

It is used when I have to perform the xml editing.

```
cat tenant_new.xml|sed 's/^[ \t]*//' > tenant_f_clean_nospace.xml
```