### View cron jobs for yourselves
```
crontab -l
```

### View cron jobs for a given user
```
crontab -u <user> -l
```

### Create a cron job
```
crontab -e
```
It will open the default editor to let you enter the scheduled job.

Examples:

#### 1. Every week (1st day of a week) at 5 am

0 5 * * 1 

0 = 0 second = right at the specific hour
5 = 5am
* = every day of a month
* = every month of a year 
1 = 1st day of a week

#### 2. Every day at 12:59 PM

59 12 * * *

every month, every day within a week, and every day with a month, at 12:59


