# Summary for sprint 4
## Haolong
In this sprint I worked on the log out, display loggedin user info, display actual event from firestore and chat. I was able to finish everything except for the chat (which actually was not intended to be finished as planned last sprint). For the chat, I found a service to do it, and managed to create a screen with this service, but it's just a starter.

## John
This sprint I worked on the flow of the app with Pau. For now we have a bottom bar, and a button on each screen to go to navigate to subfeatures such as recipe creation etc... For next sprint, navigation definitely needs to be polished as it ended being a little rushed. The main struggles were actually merging the code and some obscure Firebase permission errors that popped up.

## Pau (Scrum Master)
During this sprint, I worked on the permission manager to be able to manage the permissions that we should require to the android user (for example, its location to show it on the map, the camera to take a picture of the tupper, etc.). I had to create a status provider for production and another one for tests because the permissions cannot be changed during the test execution. This part took me a lot of time. Thanks to this implementation adding a permission handler is very easy and so adding the user's position on the map was very easy.

During the second part of the sprint, I focused on the flow of the app together with John. I added routing between screens in order to present the user stories in a more fluid way and make the app more intuitive and usable. There is still a lot of work to be done on inter-screen communication.


## Dayan
I worked on a reddit like feed with recipes, where we can see all recipes and upvote/downvote them. I implemented the visual and the communication with the database for it. For now, there are still some minor missing functionalities for the feed (such as to remember what a specific user has upvoted when leaving the screen, to avoid a single user keep upvoting / downvoting a recipe).

## Nino
During this sprint, I worked on the singUpFlow. The signUp flow is now working. It consists of two screens, one for adding the user information (username, allergies, favorite dish, etc) and one for adding the signup information (email, password). There are still some things that need to be improved, like checking that there can be no two users with the same username, or that it is not possible to sign up with the same mail. I refactored the signUp screen and the AddProfileInformation screen. This refactoring was needed to make the two screens consistent with the other screens of the app. Due to the previous, I had to redo the testing for editProfileScreen and for the ProfileScreen. Therefore this issue took more time than expected. In this sprint, I reviewed the navigation and the recipe feed. Bought PR were really good. I think this sprint the scrum master did a really good job of organizing the team. Overall it was a really satisfying sprint even if I could not finish bough of my issues. The refactoring allowed me to add a sneak bar to my screens and helped me to improve my understanding of the code.    


## Daniel Bucher
Unfortunately, I had to deal with a family issue during this sprint and couldn't get any work (except one small pull request review) done. I am grateful for the support and understanding of team. I am also quite proud of them, how much they achieved without my involvement.  

## Overall team
During this sprint teamwork has been important because we have worked on the navigation within the app and therefore we had to coordinate the work that we had done each one of us on our own. It has been a busy sprint due to the mid-term and the Easter break but, even so, we have been able to carry out the two weekly meetings normally. Overall, the result presented is good and we are satisfied with the progress we have made.