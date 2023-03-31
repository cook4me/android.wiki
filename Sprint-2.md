# Summary for sprint 3

## Haolong
I implemented the stay signed-in feature and a screen to display the details of an event. Also, I did some work with Nino together around the sign-up feature. My part of this sprint was straightforward and I didn't run into much trouble. The estimation at the beginning of this sprint is a bit too much but I managed to finish 14 hours of work. The whole authentication part is almost done (hopefully!) and I should able to hop on to other features in the near future.

## John

I implemented a screen to create new recipes and refactored some old code. The user can add images, a recipe title, an ingredients list, cooking instructions, etc... Most of the time was spent resolving issues with CI and creating a text field that automatically formats input as bullet points (or enumerated list). Overall I am a little disappointed with my output, I hope It will get better after the midterm wave.

## Pau

I have been working with the map again. During this week I implemented buttons to center the map at EPFL and UNIL and created the view in such a way that one can pass as an argument a list of events so they are displayed on the map as markers. Also, the user can click the marker, and some extra information is displayed and a button appears to navigate to the event screen (the navigation is not still implemented). Coding this part has not been hard but testing it has been a headache. Again, it is very difficult to test elements inside a map (like markers) so I had to use some workarounds. Not everything is been tested but I managed to achieve more than 80% coverage. I also spent some hours starting the tasks for the following week, showing the user's location. This was intended to be done this week but with the trouble of the other tasks I did not have time. I also have realized that is a bit trickier than expected because I need to deal with user permissions. So this is a new issue I will be working on next week. I already added to the sprint tasks for next week. Overall, I am satisfied with the work for this sprint.

## Dayan
I first worked on refactoring the code of my pull requests. Afterward, I took care of making the event creation store the event in the Firebase if the event is valid. The whole process took me more time than planned, since I had a problem with the emulator of my android studio and then issues with the Firebase for local testing, now the tools are working so for the next sprints it should go more smoothly. 

## Nino (Scrum Master)
During this sprint, I implemented a repository to store the profile information on the firestore. I created a viewModel to access the repository and load the profile information. Furthermore, I created a mockSignUp screen and a copy of the profile edit screen. These two screens will be used to sign up a user. As Scrum Master, I created the issues for the next sprint with the team and assigned the issues. I was in charge to keep the Scrum board clean. 

## Daniel Bucher
During this sprint, I was busy getting some roadblocks out of the way. I fixed some timing issues and a race condition in the maps tests. They were causing the CI randomly failing. Afterward, I spent too much time (~8h instead of 5h) with the refactoring, figuring out a good way to handle the state for the forms. It was important to do this at this point, otherwise, we have more technical debt later. Due to these two issues, I didn't have much time to work on the Tupperware swipe feature, which will be my main priority for the next sprint. I also spent some time helping the team with their issues. I still can improve my time estimates, but I'm overall very happy to see the teams' general progress.

## Overall team
We made good progress. Each member accomplished their major tasks. We grew together as a team. This helped with collaboration and efficacy. Everybody has to improve still on their time estimation skills, however, this is a skill that comes with experience. The team is on track. Let's keep up the good work. 