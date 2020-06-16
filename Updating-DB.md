```
mysqldump -u libcomp --no-create-info --complete-insert --skip-triggers libcomp_staging  Domain Library Issue Metric LibraryRelease MetricsEntry Chart -p > metricsdump_June15.sql 
```

Couple of problems:
- primary keys.. will need to update entries (update or insert)
- the order in which the tables are created may result in problems