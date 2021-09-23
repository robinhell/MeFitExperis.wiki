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
MeFit is aimed at users who want to organize their workouts by setting and tracking goals. Each goal is broken down into separate workouts that are tracked separately, so whenever a user completes a workout they can check these off in their goal. When the user has completed all workouts that fall under a specific goal they can complete the entire goal which will archive it. MeFit also offers a catalog of predefined workouts and exercises, these can be used to design custom goals. The exercise catalog also offers descriptions of different exercises the user can perform. 

## Goals
Goals consist of a number of workouts and are used to track fitness progress. Each workout is completed separately in the list of goals presented on the goals page ```/goals``` 
<figure><img src="https://github.com/RobinHellgren/MeFitExperis/blob/e6ce3ba87d31a53c6a7bbbb6590ef78fd39d2390/ManualScreenshots/dashboardwithagoal.png" alt="" width="700px"><br/><figcaption><i>The starting dashboard with a set goal.</i></figcaption></figure><br/><br/>
### Creating goals
A goal can be created when the user does not have a current goal set by navigating to the ```/goals``` either by pressing the ```See goal``` button on the dashboard page or by selecting ```Goals``` in the hamburger menu in the top left.
<figure><img src="https://github.com/RobinHellgren/MeFitExperis/blob/fc0e56e7fef212b0ea3c17174faea0df5999770f/ManualScreenshots/dashboardwithoutgoal.png" alt="" width="700px"><br/><figcaption><i>The dashboard when there is no current goal.</i></figcaption></figure><br/><br/>
The goal page should then notify the user that they have no current goal and display a ```Set goal``` button. After pressing this button the user will be redirected to a new page where a new goal can be created. Several drop downs and text boxes are used to define the new goal.

The ```Select Program``` dropdown allows the user to select a program to base the goal on, this will add all the workouts present in the program to the goal. <figure><img src="https://github.com/RobinHellgren/MeFitExperis/blob/main/ManualScreenshots/3selectprogram.jpg?raw=true" alt="" width="800px"><br/><figcaption><i>The menu for selecting a program.</i></figcaption></figure><br/><br/>
The user can enter text into the dropdown to search for a specific program. If the user wants to specify workouts themselves they can use the ```Add workouts``` drop-down instead.
<figure><img src="https://github.com/RobinHellgren/MeFitExperis/blob/main/ManualScreenshots/4addworkouts.jpg?raw=true" alt="" width="700px"><br/><figcaption><i>The menu for selecting workouts to add to the goal.</i></figcaption></figure><br/><br/>
This dropdown lists all available workouts and will allow the user to select a workout to add to the goal by simply clicking the item in the menu, more than one workout can be selected at a time. 

If none of the available workouts interests the user they can create their own by using the ```Create new workout``` section. Here a custom name can be entered, along with an appropriate type and a workout level that describes the difficulty of the workout.
<figure><img src="https://github.com/RobinHellgren/MeFitExperis/blob/main/ManualScreenshots/5createnewworkout.jpg?raw=true" alt="" width="700px"><br/><figcaption><i>The menu for creating a new workout.</i></figcaption></figure><br/><br/>
Below this in the ```Add exercise to workout``` section the user can add exercises to the workout. This is done by selecting an exercise from the dropdown, entering the number of repetitions, and then clicking the ```Add exercise``` button.
<figure><img src="https://github.com/RobinHellgren/MeFitExperis/blob/main/ManualScreenshots/6addingexercise.jpg?raw=true" alt="" width="700px"><br/><figcaption><i>The menu for adding an exercise to a workout.</i></figcaption></figure><br/><br/>
Below this, a list of added exercises will be shown. Once the user is happy with the workout they can create it by clicking the ```Create workout``` button, after which the workout will be available in the ```Add workouts``` dropdown.

The user can then select the span for which the goal applies by manually typing in the dates or by clicking the calendar button which will bring up a date picker.
<figure><img src="https://github.com/RobinHellgren/MeFitExperis/blob/main/ManualScreenshots/7manuallyinsertingdate.jpg?raw=true" alt="" width="700px"><br/><figcaption><i>Choosing the start date manually.</i></figcaption></figure><br/><br/>
<figure><img src="https://github.com/RobinHellgren/MeFitExperis/blob/main/ManualScreenshots/8usingthecalender.jpg?raw=true" alt="" width="700px"><br/><figcaption><i>Using the calendar to set a date.</i></figcaption></figure><br/><br/>
When the user is happy with the goal they can set it as their current goal by pressing the ```Set Goal``` button. When the goal has been set the user will be redirected to the ```/goals``` page.

### Updating goal progress
When the user has an active goal they can track their progress on the ```/goals``` page. Here they will be presented with the current status of the goal, start and end dates as well as a list of workouts and their respective status.
<figure><img src="https://github.com/RobinHellgren/MeFitExperis/blob/main/ManualScreenshots/9currentgoalwithinformation.jpg?raw=true" alt="" width="700px"><br/><figcaption><i>The goal dashboard with a set goal.</i></figcaption></figure><br/><br/>
When the user completes a specific workout they can then change its status by pressing the ```Complete``` button present on each row of the workout list. This will change the workouts status to complete, to undo this they can simply press the same button again which will now say ```Uncomplete``` instead.

When the user feels like they have completed the goal they can press the ```Complete goal``` button which will change the status of the goal to complete and archive it in the list of completed goals below the current one.

### View archived goals
The user can find a list of previously completed goals on the ```/goals``` page below the ```Current goal``` section.
<figure><img src="https://github.com/RobinHellgren/MeFitExperis/blob/main/ManualScreenshots/10acheivedgoals.jpg?raw=true" alt="" width="700px"><br/><figcaption><i>The list of achieved goals.</i></figcaption></figure><br/><br/>

## Programs
The programs are collections of workouts put together to make creating goals quicker and easier. All programs available to the user can be seen by navigating to the ```/programs``` page by using the hamburger menu in the top left. This will display a page where all available programs will be listed by name, with a subheader noting the type of the program.
<figure><img src="https://github.com/RobinHellgren/MeFitExperis/blob/b8aaff37f8f88f8a213fb5dcaa11b3462e7a2abb/ManualScreenshots/11listofavailableprograms.png" alt="" width="700px"><br/><figcaption><i>The menu showing all available programs.</i></figcaption></figure><br/><br/>
The user can then click on the name of a program to see a more detailed view of the program, this detailed page will show the workouts that are a part of the program along with the program's name and level.
<figure><img src="https://github.com/RobinHellgren/MeFitExperis/blob/b8aaff37f8f88f8a213fb5dcaa11b3462e7a2abb/ManualScreenshots/12programanditsworkouts.png" alt="" width="700px"><br/><figcaption><i>A selected program showing its workouts.</i></figcaption></figure><br/><br/>
Each workout in this list can then be clicked to display more information about the specified workout.

## Workouts
Workouts are collections of exercises along with a number of repetitions. The user can see a full list of available workouts by navigating to the ```/workouts``` page by selecting the ```Workouts``` item in the hamburger menu in the top left. 

This will take the user to a page displaying a list of all workouts, what exercises are a part of each workout and what programs the workout is a part of. 
<figure><img src="https://github.com/RobinHellgren/MeFitExperis/blob/b8aaff37f8f88f8a213fb5dcaa11b3462e7a2abb/ManualScreenshots/13listofworkouts.png" alt="" width="700px"><br/><figcaption><i>The list of all available workouts.</i></figcaption></figure><br/><br/>
The user can then click on both the name of the exercises and the programs to be taken to a more detailed view of each.

The name of each workout can also be clicked, which will take the user to a more detailed view of the workout.
<figure><img src="https://github.com/RobinHellgren/MeFitExperis/blob/b8aaff37f8f88f8a213fb5dcaa11b3462e7a2abb/ManualScreenshots/14detailedviewofworkout.png" alt="" width="700px"><br/><figcaption><i>The detailed view of the selected workout.</i></figcaption></figure><br/><br/>

## Exercises
Exercises describe just that, exercises. The user can make use of these to track what they should be doing during their workouts, with instructions being present in the description of each exercise, along with an image showing the exercise. 

A list of exercises can be found by navigating to the ```/exercises``` page by using the hamburger menu in the top left and then selecting ```Exercises```. This will take the user to a page that displays all exercises in a grid with images.
<figure><img src="https://github.com/RobinHellgren/MeFitExperis/blob/main/ManualScreenshots/15listofexercises.jpg?raw=true" alt="" width="700px"><br/><figcaption><i>The page showing all currently available exercises.</i></figcaption></figure><br/><br/>
The larger text in the bar below the image shows the name of the exercise while the subheader shows the target muscle group of the exercise. 

The user can then click on these bars to be taken to a more detailed description of the exercise. This page shows the name, target muscle group, and a short description of the exercise. There is also an image showing the exercise being executed.
<figure><img src="https://github.com/RobinHellgren/MeFitExperis/blob/b8aaff37f8f88f8a213fb5dcaa11b3462e7a2abb/ManualScreenshots/16detailedexerciseview.png" alt="" width="700px"><br/><figcaption><i>The page of the selected exercise showing its details.</i></figcaption></figure><br/><br/>

## User accounts
A user needs an account to use the application and will be denied access to most of the resources if they are not logged in. The account consists of a username and password used to log in as well as some personal information about the user. The user registers their first name, last name, and email when they register a new account but has to manually update their profile to enter their weight, height, medical conditions, and disabilities. 
### Logging into MeFit
The user will be automatically redirected to the login page when they navigate to the website or any of the subpages. This page will prompt the user for their username and password, and if entered correctly will log them in and redirect them to the dashboard.
### Registering a new account
If the user does not have an account already, they can register a new one by clicking on the registration link below the login form. this will take them to the registration page where they are prompted for some information. 
<figure><img src="https://github.com/RobinHellgren/MeFitExperis/blob/b8aaff37f8f88f8a213fb5dcaa11b3462e7a2abb/ManualScreenshots/17registernewuser.png" alt="" width="700px"><br/><figcaption><i>The registration page.</i></figcaption></figure><br/><br/>

Here the user has to write a first and last name, all containing only letters. Next they need to put in an email address in the format of "x@x.x". After that they have to specify a username that can contain letters and/or numbers. Finally they have to put in a password and confirm it correctly.

After the user has entered all the information they can click on the ```SIGN UP``` button which will register their new account and log them in.

### Updating the user profile
The user can update their personal information by clicking on their name in the navigation bar on the top of the website. This will take them to their profile page where they can view their information and update it. This is done by pressing the ```Edit information``` button and then editing the fields on the page. 
<figure><img src="https://github.com/RobinHellgren/MeFitExperis/blob/main/ManualScreenshots/19editingonprofilepage.jpg?raw=true" alt="" width="700px"><br/><figcaption><i>The profile page where the user can edit their information.</i></figcaption></figure><br/><br/>

Here the first and last name has to be all letters, the email in the x@x.x format. The input for weight, height and fitness level is all put in with numbers.
Once they're done editing their information they simply press the ```Save changes``` button to save it.

### Logging out
The user can log out of MeFit at any time by pressing the ```LOGOUT``` button in the top right in the navigation bar. This will terminate the user session and redirect them to the login page.
