# Tables Overview
## Buildings
The platform will keep track of:
- building's **name**;
- building's **address**;
- an **email** address;
- building's **coordinates**(latitude, longitude);
## [Categories]()
The platform needs to manage sports event belonging to many categories, such as **soccer**, **tennis**, **volley** and **basket**. For each category will be stored  the following information:
- **regulation** (text field);
- number of players allowed (numeric);
- explanatory photo;
## Evaluations
Each user, both basic and premium, can evaluate the performance of each player who participated in the same event. Evaluation includes **date of input**, a **score** and a possible **comment**.
## Fora
## [MatchCandidatures]()
This table wasn't specified in the initial specifications, we added it anyway to keep track of the candidatures to all the sports events. Each candidature **refers to a single sports event**, it has a **date** field and **state** field to inform the team or single player wether the candidature have been confirmed or not.
## Matches
## Outcomes
This table keep track of the outcome for each **closed** **[Match](##matches)**. Each outcome has the following fields:
- date of input;
-  for events regarding **soccer**, **volley** and **basket** events:
    - names of the competing teams;
    - teams compositions;
    - point scored for each team;
    - list of player and point scored by them;
- for events regarding **tennis** events:
    - number of sets won by each player;
    - duration of the match;
## Photos
## Posts
## RefereeCandidatures
As for [MatchCandidatures](#matchcandidatures), this table keeps track of the candidatures of users whom applied to referee a given event.
## StudyCourses
## TeamCandidatures
## Teams
## Tournaments
The platform allow premium users to organize tournaments for each category. Each tournament is provided with:
- a **name**;
- a **description**;
- a list of possible **sponsors**;
- a list of **prizes**;
- a list of possible **restrictions**;
## Users
For each user the database will store:
- an univocal **username**;
- a **password**;
- user's **name**;
- user's **surname**;
- user's **year** of birth;
- user's **place** of birth;
- a **photo** of the user;
- user's **phone** **number**;
- user's **registration** **number**;
- the name of the **study** **course** the user is currently attending;
- user **privilege**: *basic* or *premium*, basic users cannot plan sports events;
