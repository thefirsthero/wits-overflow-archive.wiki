### 2021-05-25

- Demo'd functionality to Pierce.

#### New Requirements Captured:

Tabs on Home Screen:
- Home Tab: Infinite scroll with posts sorted by activity (e.g. upvotes, new questions, new topics, new comments)
- Favourites Tab: Same as home, but limited to your favourite courses and modules
- My Posts: Same as above by limited to posts the user created.

New Features:
- Voting on posts. Should affect display order.
- Marking a answer as accepted. Should show green tick next to answer.
- **Must** show full integration by the next sprint!
- Add metadata to the profile page.  Stuff like:
  - How many questions user has asked.
  - Number of upvotes.
  - Number of comments on questions.
  - ...

### 2021-05-11

- Showed Pierce demos of the question posting, question viewing and home screen capabilities as well as the new login exclusive to the wits domain
- Discussed the requirements for the next sprint

#### New Requirements captured:

* Navigation:

    * The side bar should be set up as the main method of navigation. The sidebar should be used to navigate to the user profile page as well as the questions page for each module.
    * The side bar should utilize an accordion list to display courses and modules.

* Questions:

    * The user should be able to open a specific question to view the body, answer, etc.

* Favorite modules:

    * The user should be able to favorite modules and specific questions.
    * Only COMS and APPM courses should be catered for at this stage.

* Home Screen:
    * The home screen should consist of 3 tabs: 
        * Favorite questions, which displays the user's favorite questions.
        * Favorite modules, which displays the questions from the user's favorite modules.
        * Recent, which displays the most recent questions from all modules.

* Coherent:

    * The app should be one coherent piece.

### 2021-04-12

- Showed Pierce a demo of the login functionality on the app. He is satisfied with the functionality, with the caveat that we remove the alternate login method and only allow google login from wits domain.
- Had a discussion with Pierce to decide on next steps and which items he wants us to focus on (listed below).

#### New requirements captured:


* Home Screen:

    * In general:

        * The design of the home screen and popup menu's to be completed. The functionality will come after, save for a few functionality requirements.

    * Specifically:

        * Home Screen:

            * Main Feed: consists of any posts the user has made as well as posts from favourited categories 

            * Side-Bar: quick navigation to important things (i.e. profile (will open up a profile editing page)).
                      : A courses tab (potentially opens up scrollable popup menu with courses, each course will dropdown into a modules list for 
                        selection). Clicking on a course/module should take the user to a feed of questions relating to that course/module.

        * Courses/Module Feeds: Should be populated with questions relating to that course/module. 
                              : Users should be able to raise new questions within this 
                                feed.

        * The functionality that does need to be completed however, is the creation of basic posts (questions asked by a user).

        * Category system is to be implemented/working with a few COMS/CAM courses entered in. (Implemented in side-bar).