# User Manual
## Table of contents
- [User Manual](#user-manual)
  - [Table of contents](#table-of-contents)
  - [General use case](#general-use-case)
  - [Goals](#goals)
    - [Creating goals](#creating-goals)
    - [Updating goal progress](#updating-goal-progress)
    - [View archived goals](#view-archived-goals)
  - [Programs](#programs)
  - [Workouts](#workouts)
  - [Exercises](#exercises)
  - [User accounts](#user-accounts)
    - [Logging in to MeFit](#logging-in-to-mefit)
    - [Registering a new account](#registering-a-new-account)
    - [Updating the user profile](#updating-the-user-profile)
    - [Logging out](#logging-out)
## General use case
MeFit is aimed at users who wants to organize their workouts by setting and tracking goals. Each goal is broken down into seperate workouts that are tracked seperatly, so whenever a user completes a workout they can check these off in their goal. When the user has completed all workouts that falls under a specific goal they can complete the entire goal which will archive it. MeFit also offers a catalogue of predefined workouts and exercises, these can be used to design custom goals. The exercise catalogue also offers descriptions of different exercises the user can perform. 

## Goals
Goals consist of a number of workouts and is used to track fitness progress. Each workout is completed seperatly in the list of goals presented on the goals page ```/goals```
### Creating goals
A goal can be created when the user does not have a current goal set by navigating to the ```/goals``` either by pressing the ```See goal``` button on the dashboard page or by seleting ```Goals``` in the hamburger menu in the top left. The goal page should then notify the user that they have no current goal and display a ```Set goal``` button. After pressing this button the user will be redirected to a new page where a new goal can be created. Several drop downs and text boxes are used to define the new goal.

The ```Select Program``` dropdown allows the user to select a program to base the goal on, this will add all the workouts present in the program to the goal. The user can enter text into the dropdown to search for a specific program. If the user wants to specify workouts themselves they can use the ```Add workouts``` drop down instead. This dropdown lists all available workouts and will allow the user to select a workout to add to the goal by simply clicking the item in the menu, more than one workout can be selected at a time. 

If none of the available workouts interests the user the can create their own by using the ```Create new workout``` section. Here a custom name can be entered, along with an appropriate type and a workout level which describes the difficulty of the workout. Below this in the ```Add exercise to workout``` section the user can add exercises to the workout. This is done by selecting an exercise from the dropdown, entering the number of repetitions and then clicking the ```Add exercise``` button. Below this a list of added workouts will be shown. Once the user is happy with the workout they can create it by clicking the ```Create workout``` button, after which the workout will be available in the ```Add workouts``` dropdown.

The user can then select the span for which the goal applies by manually typing in the dates or by clicking the calendar button which will bring up a date picker. When the user is happy with the goal they can set it as their current goal by pressing the ```Set Goal``` button. When the goal has been set the user will be redirected to the ```/goals``` page.

### Updating goal progress
When the user has an active goal they can track their progress on the ```/goals``` page. Here they will be presented with the current status of the goal, start and end dates as well as a list of workouts and their respective status. When the user completes a specific workout they can then change it's status by pressing the ```Complete``` button present on each row of the workout list. This will change the workouts status to complete, to undo this they can simply press the same button again which will now say ```Uncomplete``` instead.

When the user feels like they have completed the goal they can press the ```Complete goal``` button which will change the status of the goal to complete and archive it in the list of completed goals below the current one.

### View archived goals
The user can find a list of previously completed goals on the ```/goals``` page below the ```Current goal``` section.

## Programs
The progams are collections of workouts put together to make creating goals quicker and easier. All programs available to the user can be seen by navigating to the ```/programs``` page by using the hamburger menu in the top left. This will display a page where all available programs will be listed by name, with a subheader noting the type of the program. The user can then click on the name of a program to see a more detailed view of the program, this detailed page will show the workouts that are apart of the program along with the programs name and level. Each workout in this list can then be clicked to display more information about the specified workout.

## Workouts
Workouts are collections of exercises along with a number of repetitions. The user can see a full list of available workouts by navigating to the ```/workouts``` page by selecting the ```Workouts``` item in the hamburger menu in the top left. 

This will take the user to a page displaying a list of all workouts, what exercises are apart of each workout and what programs the workout is apart of. The user can then click on both the name of the exercises and the programs to be taken to a more detailed view of each.

The name of each workout can also be clicked, which will take the user to a more detailed view of the workout.

## Exercises
Exercises describe just that, exercises. The user can make use of these to track what they should be doing during their workouts, with instructions being present in the description of each exercise, along with an image showing the exercise. 

A list of exercises can be found by navigating to the ```/exercises``` page by using the hamburger menu in the top left and then selecting ```Exercises```. This will take the user to a page which displays all exercises in a grid with images. The larger text in the bar below the image shows the name of the exercise while the subheader show the target muscle group of the exercise. 

The user can then click on these bar to be taken to a more detailed description of the exercise. This page show the name, target muscle group and a short description of the exercise. There is also an image showing the exercise being executed.

## User accounts
A user needs an account to use the application and will be denied accesss to most of the resources if they are not logged in. The account consist of a username and password used to log in as well as some personal information about the user. The user registers their first name, last name and email when they register a new account but has to manually update their profile to enter their weight, height, medical conditions and disabilities.
### Logging in to MeFit
The user will be automatically redirected to the log in page when they navigate to the website or any of the sub pages. This page will prompt the user for their username and password, and if entered correctly will log them in and redirect them to the dashboard.
### Registering a new account
If the user does not have a account already, they can register a new one by clicking on the registration link below the log in form. this will take them to the registration page where they are prompted for some information

!----INPUT VALIDATION----!

After the user has entered all the information they can click on the ```SIGN UP``` button which will register their new account and log them in.

### Updating the user profile
The user can update their personal information by clicking on their name in the navigation bar on the top of the website. This will take them to their profile page where they can view their information and update it. This is done by pressing the ```Edit information``` button and then editing the fields on the page.

!-----INPUT VALIDATION-------!

Once they're done editing their information they simply press the ```Save changes``` button to save it.

### Logging out
The user can log out of MeFit at any time by pressing the ```LOGOUT``` button in the top right in the navigation bar. This will terminate the user session and redirect them to the log in page.
