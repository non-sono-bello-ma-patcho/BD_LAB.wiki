# Table Overview
## Buildings
The platform will keep track of:
- building's **name**;
- building's **address**;
- an **email** address;
- building's **coordinates**(latitude, longitude);
## Categories
The platform needs to manage sports event belonging to many categories, such as **soccer**, **tennis**, **volley** and **basket**. For each category will be stored  the following information:
- **regulation** (text field);
- number of players allowed (numeric);
- explanatory photo;
## Evaluations
## Fora
## MatchCandidatures
This table wasn't specified in the initial specifications, we added it anyway to keep track of the candidatures to all the sports events. Each candidature **refers to a single sports event**, it has a **date** and **state** fields.
## Matches
## Outcomes
## Photos
## Posts
## RefereeCandidatures
## StudyCourses
## TeamCandidatures
## Teams
## Tournaments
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
