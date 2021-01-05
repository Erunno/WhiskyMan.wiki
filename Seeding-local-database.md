### Seeding program
If you want to seed your local database just run project/app `WhiskyMan.DatabaseSeedApp`. All it needs is a path to a `.db` SQLite file.

***Note** that it removes all your data already present in local DB and replaces them with default testing data.*

### Quick database renew

You don't have to run cmd and type all commands yourself. There is `bat` program `renew_local_DB.bat` and `seed_database.bat` in folder `WhiskyMan.Backend`. 

The first one (i.e. `renew_local_DB.bat`) deletes old DB file and runs entity framework database update. The second one (i.e. `seed_database.bat`) just runs WhiskyMan.DatabaseSeedApp with the right argument.
