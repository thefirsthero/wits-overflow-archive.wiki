### Flutter commands:

#### Check that Flutter is installed correctly

````
flutter doctor
````

#### Install Flutter dependencies

````
flutter pub get
````

#### Run tests:

````
flutter test
````
    
#### Build the website: 

````
flutter build web
````

#### Build android apk:

````
flutter build apk --split-per-abi
````

### Docker commands:

#### Create the docker image: 

> Note the final "."

````
docker build -t wits-overflow:v0.0.1 .
````

#### Create and run the docker container: 

````
docker run --name wits-overflow -e PORT=80 -d -p 5555:80 wits-overflow:v0.0.1
````

### Sequelize CLI commands:

> These are useful for doing database setup and migrations.

#### Creating a new model:

> Note that the model name is upper camel case and the column names are lower camel case! Also note the lack of space betwen the column names and the comma seperating them!

   ````
   npx sequelize-cli model:generate --name ModelName --attributes columnName1:string,columnName2:integer
   ````

#### Creating a new seed file (you will need to fill this out):

````
npx sequelize-cli seed:generate --name example-file-name
````

#### To run the migration:

````
npx sequelize-cli db:migrate
````

#### To roll back a particular migration:

> You can run the migrations and undo the migrations as many times as you want.

````
npx sequelize-cli db:migrate:undo
````

#### To seed the database:

````
npx sequelize-cli db:seed:all
````

#### To create associations (foreign keys):

There's unfortunately no CLI command to do this,
so you will need to manually go and edit the files before running a migration 
again.

I suggest rolling back all migrations (until it tells you there aren't any more) 
when you do this to check that the whole database is being generated correctly.

See the [Useful Links](https://github.com/gltch/wits-overflow/wiki/Useful-Links) page for more information.