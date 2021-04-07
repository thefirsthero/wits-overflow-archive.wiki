## High-Level System Overview

![High-Level System Overview](https://github.com/gltch/wits-overflow/blob/system-design/assets/images/High-Level%20System%20Overview.png)

At a high level, the system will consist of a backend database to store the system data using PostgreSql as available with our hosting provider (Heroku), which will be accessible via a secured NodeJs api.  On top of the api we will have secure, thin clients (e.g. Mobile applications and a web application) which will be developed using flutter to ensure that the front-end is cross-platform compatible.

## Database Design

![Database Design](https://github.com/gltch/wits-overflow/blob/system-design/assets/images/Database%20Design.png)

### Users

The system will store some user information as required from the system and retrieved from the users google account. 

> **Question 1:** With the new POPIA act, if we store the user details, perhaps we should encrypt the data in the database...  Or just use the oauth session variable to access the required data?

> **Question 2:** Potentially at some future date we will also be storing user roles for access management.

### Courses and Modules

Provision will be made for the system to store a list of (pre-configured) courses (e.g. Computer Science) and modules (e.g. Software Design) which can later be used to filter the application content (posts).

### Questions, Answers and User Comments

The database will store all of the questions and answers posted by users.  It will also store a collection of comments that can be made on each question and answer.