## App



## The database

You will need to install a local version of [PostgreSql](https://www.postgresql.org/) (or alternatively use a hosted solution - Heroku has some free options).

Once you have it installed, you need to do some basic setup.

> Commands are available in the bin directory of the PostgreSql installation directory.

1. First create a new user:

    ``createuser ApiUser``

2. Then create the database:

    ``createdb -U ApiUser wits-overflow``

    You can check that the database was created successfully using the pgadmin client that was installed with your copy of PostgreSql.

3. Once the database has been created, make sure the dependencies on the API project are installed (if you didn't do this previously):

   ``npm install``

    You need to do this to ensure that you have the sequelize-cli package installed.

4. Now run the database migrations to create the tables and see the database.

    ``npx sequelize db:migrate``\
    ``npx sequelize-cli db:seed:all``


    This should create the example table (TestData) in the database and seed it with an example record.