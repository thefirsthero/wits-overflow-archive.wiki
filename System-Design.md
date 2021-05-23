## High-Level System Overview

![High-Level System Overview](https://github.com/gltch/wits-overflow/blob/system-design/assets/images/High-Level%20System%20Overview.png)

At a high level, the system will consist of a backend database to store the system data using PostgreSql as available with our hosting provider (Heroku), which will be accessible via a secured NodeJs api.  On top of the api we will have secure, thin clients (e.g. Mobile applications and a web application) which will be developed using flutter to ensure that the front-end is cross-platform compatible.

![Deployment Diagram](https://github.com/gltch/wits-overflow/blob/system-design/assets/images/Deployment%20Diagram.png)

## Database Design

![Database Design](https://github.com/gltch/wits-overflow/blob/system-design/assets/images/Database%20Design.png)



### Users

The system will store some user information as required from the system and retrieved from the users google account. 

### Courses and Modules

Provision will be made for the system to store a list of (pre-configured) courses (e.g. Computer Science) and modules (e.g. Software Design) which can later be used to filter the application content (posts).

### Questions, Answers and User Comments

The database will store all of the questions and answers posted by users.  It will also store a collection of comments that can be made on each question and answer.

## User Interaction

![Use Case Diagram](https://github.com/gltch/wits-overflow/blob/system-design/assets/images/Use%20Case%20Diagram.png)

## System Security

We decided to use Firebase to handle the authentication flow for the system, since the requirement is that we use Google authentication and Firebase simplifies the authentication flow (and also provides our database storage function, so we get the added benefit of minimizing reliance on third-party providers).

The authentication flow is detailed below:

![Authentication Flow](https://github.com/gltch/wits-overflow/blob/system-design/assets/images/Auth%20Flow.png)

## UI Design

### Login / Welcome Page

When the user accesses the app, if they are not yet authenticated they will be redirected to a welcome screen where they will be introducted to the application and asked to log in.

![Login / Welcome Page](https://github.com/gltch/wits-overflow/blob/system-design/assets/images/UI%20Design-Log%20in.png)

### Course and Module Favourite Management Page

The first time a user accesses the application they will be redirected to the favourites management screen to set up their favourite courses and modules.  This will allow the application to only display content which is relevant to the particular user.  They can also access this page at a future date to make modifications to their favourites.


![Course and Module Favourites](https://github.com/gltch/wits-overflow/blob/system-design/assets/images/UI%20Design-Favourite%20Management.png)

### Home Page

Finally the user is redirected to the main application page, which displays a list of questions filtered by course and module favourites and sorted (by default) by the number of upvotes the questions have received.  The user then has the option to click on a particular question to open that questions detail page, or to click on a button which will take them to a new empty question page which they can fill in.

![Home Page](https://github.com/gltch/wits-overflow/blob/system-design/assets/images/UI%20Design-Home%20Page.png)

The news feed (home page) will have a simple layout just containing the bare minimum amount of data that the user needs to quickly distinguish between questions.

![News Feed](https://github.com/gltch/wits-overflow/blob/system-design/assets/images/UI%20Design-News%20Feed.png)

### Question (and answers) page

When the user clicks on a question link in the news feed, they are redirected to the questions detail page.  Here they can add or edit a question (if they are the original author of the question) or add answers to the questions (and comments on both).  The user can also upvote / downvote answers made by other users and upvote / downvote the original question if it was a particularly good or bad question.

![Questions and Answers](https://github.com/gltch/wits-overflow/blob/system-design/assets/images/UI%20Design-Question%20Page.png)

## Class diagram

![Class diagram](https://github.com/gltch/wits-overflow/blob/authorization/assets/images/class-diagram-transparent-background.png?raw=true)

## Activity Diagram

![Activity Diagram](https://github.com/gltch/wits-overflow/blob/authorization/assets/images/activity-diagram-transparent-background.png)




## State diagram

![State diagram](https://github.com/gltch/wits-overflow/blob/system-design/assets/diagrams/StateDiagram.png)