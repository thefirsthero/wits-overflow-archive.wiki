> These instructions are based on using Visual Studio Code as IDE...

## App

Follow the Flutter installation guide here: https://flutter.dev/docs/get-started/install.  Once it's installed, you will need to open the app directory as the root directory to work with the app code (flutter doesn't currently support sub-directory debugging - I think...)

In the app directory, run the following command to install the Flutter dependencies:

``flutter pub get``

Once this is done you should be able to debug the flutter app by pressing F5 as per this page: https://flutter.dev/docs/get-started/test-drive?tab=vscode

## Api

Navigate to the /api directory and run the following command:

````
npm run init
````

This will install any dependencies, generate the local Sqlite3 database 
(if it doesn't exist already) and seed the database with data.

The database can be found here:

````
/api/data/db/wits-overflow.sqlite3
````
> You can use https://sqlitebrowser.org/dl/ to browse the database.

Once this is done, run the following command to start the development 
API server (with hot reloading):

````
npm run start:dev
````

The API should then be running at the following location:

http://localhost:8080

You can try out the following endpoint to check that it is returning
data correctly:

http://localhost:8080/questions

## Database

```diff
- NOTE THAT THIS SECTION HAS BEEN DEPRECATED!
```

You will need to install a local version of [PostgreSql](https://www.postgresql.org/) (or alternatively use a hosted solution - Heroku has some free options).

Once you have it installed, you need to do some basic setup.

> Commands are available in the bin directory of the PostgreSql installation directory.

1. First create a new user (using 'admin' as the password when prompted):

    ``createuser ApiUser``

2. Then create the database (using the user you created in the previous step):

    ``createdb -U ApiUser wits-overflow``

    You can check that the database was created successfully using the pgadmin client that was installed with your copy of PostgreSql.

3. Once the database has been created, make sure the dependencies on the API project are installed (if you didn't do this previously):

   ``npm install``

    You need to do this to ensure that you have the sequelize-cli package installed.

4. Now run the database migrations to create the tables and see the database.

    ``npx sequelize db:migrate``\
    ``npx sequelize-cli db:seed:all``

    This should create the example table (TestData) in the database and seed it with an example record.