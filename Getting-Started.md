> I'm using Visual Studio Code, so these instructions are based on that...

## App

Follow the Flutter installation guide here: https://flutter.dev/docs/get-started/install.  Once it's installed, you will need to open the app directory as the root directory to work with the app code (flutter doesn't currently support sub-directory debugging - I think...)

In the app directory, run the following command to install the Flutter dependencies:

``flutter pub get``

Once this is done you should be able to debug the flutter app but pressing F5 as per this page: https://flutter.dev/docs/get-started/test-drive?tab=vscode

## Api

This is a basic NodeJs (express) app, so you can just install the dependencies by running the following command in the api directory:

```npm install``

and then running the following commands to test and run the api:

``npm run test``\
``npm run start:dev``

You can then open the api at the following URL:

http://localhost:8080/

## The database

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