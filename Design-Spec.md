Welcome to the Team-Go wiki!
# o’hana! Design Specification
Version 0.1

Prepared By

o’hana! (Changed from Team Go!)
_____________________________________________________________________________________
## Problem Statement
Leaving the comfy and tidy homes of your parents and moving into a house or apartment with others can be a stressful and disorganized ordeal. Splitting up responsibilities among your housemates oftentimes leads to conflict and overall awkwardness. Chores around the house can go unfinished, which leads to dirty and unhealthy living environments. Current methods of distributing house responsibilities such as verbal communication and whiteboard chore sheets are unreliable, inconvenient, and outdated.

The problem we are addressing is the lack of a modern means of responsibility sharing that is convenient and reliable. Current whiteboard chore sheets depend too much on manual re-drawing while verbal organization is inherently unorganized. 

Our team designed a survey to better understand the demographics of our target audience, whether they are satisfied by their current chore management system and their interest in our product. The link to our survey can be found in the Appendix section of this document.

Out of 50 total respondents, our survey results revealed that while only 8.5% currently use a chore chart, 50% would use Alexa to manage their chores if it was available. Also, less than half (46.9%) of respondents are satisfied with the cleanliness of their home. With this information, it’s apparent that many are not taking measures to organize their homes responsibilities (possibly due to the current lack of convenient methods) which is resulting in messy homes.

With current and accessible technology, the convenience of responsibility sharing can be extremely improved. This could lead to more productive and healthier living environments, while simultaneously decreasing roommate conflict. It’s time to enter a more modern realm of house organization.

## Solution Statement 
Our first step towards finding a solution to the problem outlined above was identifying the primary stakeholders for our application. After brainstorming with the team, we identified two stakeholders, young adults and early tech adopters. Our reasoning is that young adults are the most likely to have roommates. This includes college students and recent grads.

| Primary Stakeholders | Needs/Expectations |
| --- | --- |
| Young Adults | A way to ensure that their house/apartment stays clean and those that don’t have a lot of time, so need easy and convenient way to gather information |
| Early tech adopters | A way to integrate their latest gadget into their everyday lives |

We intend to create an Alexa skill that would enable roommates and housemates to efficiently manage their household responsibilities. The primary means of adjusting settings for the skill will be through a web app which we will develop in combination with the skill. Our users will initially use a web application to add users and chores. 

We want to present the skill as a convenience over traditional ways of managing chores. We want our users to figure out their chores without pulling out a device or going to a computer. Because of Alexa’s omnipresence (in the room, a few feet away from them), users are able to figure out their chores seamlessly. There are important distinctions to the two parts of our deliverable.

| Use Cases for Web App |Use Cases for the Alexa Skill |
| --- | --- |
| Add/remove roommates | Ask Alexa for tasks assigned to a specific user |
Add/remove tasks | Tell Alexa to mark a task as done/complete |
Assign tasks to roommates |

## Website Wireframes

https://prnt.sc/j45i9q (Wireframe Images)

## Website Design Rationale
We have identified that it is hard, tedious, and wasteful for users to input chores and users through voice interactions only. So, to make assigning chores and users easier, we intend to create a separate web app that would declare and assign users and chores easily and efficiently. Here are three major design choices: 
* User tab and task tab was seperated to reduce the complexity in a page in order to eliminate confusions. 
* Users are able to be assigned to a task to reduce cases where a user would be responsible for all the tasks at once.
- The interaction is designed to be left to right so that users would be able to digest all the information displayed on the website without having to move around the website.

## Voice Interaction Samples
* Ask Alexa for tasks assigned to a specific user

Utterance: “Alexa, what is the next task for  ____ ?”

Response: “____ is assigned to vaccum the house”

* Tell Alexa to mark a task as done

Utterance: “Alexa, mark ____’s task as done”

Response: “Ok! I marked the task as done. Your next task is to ____.”

## Interaction Design Rationale
As illustrated in the database structure later in the document, it is possible for users to have multiple tasks assigned to them. However, we designed the voice interaction model such that the user can only ask the very first task assigned to them. Revealing multiple tasks complicates the interaction model to mark a certain task as done; the user would have to specify which task they want Alexa to mark as done. Thus, we decided to prioritize a simpler interaction model over flexibility for the user. 

## Data Flow
We have decided to split the app into two components: a web app and the Alexa skill. The use cases for the web app and Alexa were detailed earlier. The web app is the entry point for the users to input their information. The web app would authenticate users using their Amazon credentials. 

Alexa’s Skills Kit allows account linking for skills that connect to an external system. We plan to use this provision to enable the roommate who owns the Amazon Echo to manage roommates and chore assignments within the skill.

After logging in, the user is able to manage their roommates and chore assignments. Any updates to roommate information or chore assignments are written to Google Firebase’s database in the backend. The Firebase database structure can be found at the end of this section.

For the scope of this project, the Alexa skill has two uses; these were described in the document earlier. Upon invoking the key functions, the lambda function will connect to Firebase and get the corresponding user data. Any updates to the data (such as marking a task as done) will be updated in the Firebase database as well.

http://prntscr.com/j45l3t (Database Structure Image)

## Appendix
* Link to survey: https://goo.gl/forms/EezzgN0NbeMAiLt83
* App qualities and rationale: https://github.com/INFO461-Team-Go/Team-Go/blob/master/Qualities.md

## Citations
Smith, Craig. “12 Amazing Amazon Alexa Statistics and Facts.” DMR, 26 Nov. 2017, expandedramblings.com/index.php/amazon-alexa-statistics/.


