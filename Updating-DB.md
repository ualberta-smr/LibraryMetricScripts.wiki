```
mysqldump -u libcomp --no-create-info --skip-triggers libcomp_staging Chart Domain Issue Library LibraryRelease Metric MetricsEntry -p > metricsdump_June15.sql 
```

Couple of problems:
- primary keys.. will need to update entries (update or insert)
- the order in which the tables are created may result in problems