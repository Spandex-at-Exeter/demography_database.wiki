1. `git pull`
2. `rm -r migrations/`
3. On phpMyAdmin, drop the database, and then make a new one with the name `demog_compadre`
3a. On the Operations tab for the *whole* database, make sure the `utf8_general_ci` is the collation
4. `python manage.py db init`
5. `python manage.py db migrate` (might need to `upgrade` and `migrate` to make sure)
6. `python manage.py migrate_meta`
7. Annoyingly, I either haven’t put it in right or it isn’t working, so you’ll have to `python manage.py shell` then `Institute.migrate()` or you’ll get errors
8. Go onto phpMyAdmin > demog_compadre > user and on the insert tab:
```email address: lifecycle@exeter.ac.uk
username: admin
role_id: 2
password: toaster (select as md5 on the function dropdown)
intitute_confirmed: 1
institute_id: 2
confirmed: 1```
9. finally, run `python manage.py csv_migrate_new` and hope to god it works (edited)