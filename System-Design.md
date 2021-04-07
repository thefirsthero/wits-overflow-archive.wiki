## High-Level System Overview

![High-Level System Overview](https://github.com/gltch/wits-overflow/blob/system-design/assets/images/High-Level%20System%20Overview.png)

At a high level, the system will consist of a backend database to store the system data using PostgreSql as available with our hosting provider (Heroku), which will be accessible via a secured NodeJs api.  On top of the api we will have secure, thin clients (e.g. Mobile applications and a web application) which will be developed using flutter to ensure that the front-end is cross-platform compatible.

## Database Design

![Database Design](https://github.com/gltch/wits-overflow/blob/system-design/assets/images/Database%20Design.png)