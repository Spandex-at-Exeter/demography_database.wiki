the `mysql_dump.sh` can be run as a system task, in Unix this is a `cron job`, you add it to your `cron` tab

`crontab -e` is where all your system tasks lie


***


I completely forgot that I have actually written a mysql_dump script, in `application_tasks/mysql_dump/mysql_dump.sh`


when the script is run, it creates a new `demography_database.sql` (it archives the previous one in `archives/` with a timestamp)


it will prompt you for your mysql username and password


***

https://www.thesitewizard.com/general/set-cron-job.shtml test every minute