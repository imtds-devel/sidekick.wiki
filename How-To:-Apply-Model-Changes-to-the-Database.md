On **your** branch:
- Make sure you are ready to migrate: your models.py file is free of errors and shouldn't generate any errors in the makemigrations process
- Copy the changes you made in your models: you'll be pasting them into the same file in a different branch!
- Make sure that all your changes are committed and the working directory is clean

Run `git checkout migrations`


On the **migrations** branch:
1. Paste the changes to your models
1. Run `python3 manage.py makemigrations appname`, where `appname` is the name of the folder where the models.py file has been modified (for example, if you're working on the models.py file for the Shifts app, the command would be `python3 manage.py makemigrations shifts`)
1. Once you've done this for every app that has changes to its models.py file and you're confident that the migrations are ready to be made, run `python3 manage.py migrate`
1. Once the migration succeeds, make sure you add, commit, and push your changes!

Run `git checkout -` to switch back to your branch.
- Remember: if you made any changes to the models.py file after pasting it in the migrations branch, you'll need to make them again in your branch for consistency!
 
**If/When you run into issues**:
- Check the error messages for details: it's really easy to forget a default parameter or something like that
  - IF YOU MAKE CHANGES TO YOUR MODELS.PY FILE ON THE MIGRATIONS BRANCH: don't forget to make those changes on your branch too!!
- If the makemigrations command succeeds but the migrate command fails, it means there's a difference between what Django thinks the database should look like and what it *actually* looks like
  - Go through the models.py file for each app and check to make sure that the fields match the fields in the database exactly. If you find any differences, just modify the database with SQL commands to be consistent with your models.py file. Once the database is identical to the setup of the models.py files, you should be good to migrate.
  - Example: Let's say you have a models.py file with a model called Shifts. The Shifts model says there should be a column in the database table called starttime that translates to a datetime field. But when you look at the table itself in the database, you find that the column has somehow gotten renamed to 'start'. In that case, you would need to use an `ALTER TABLE` SQL command to rename the 'start' column to 'starttime' so that the models.py file matches the database.