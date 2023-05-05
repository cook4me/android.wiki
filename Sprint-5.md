# Summary for sprint 5
## Haolong (Scrum Master)
In this sprint I worked on the chat feature and its integration into the detailed events. When doing the integration, I managed to tackle one bug about the detailed event screen (sometimes the screen kept loading). As a recap, now the user could open up a telegram-like channel screen to choose to enter different chats, entering the specific chat screen after clicking on one and do the chat, also the user could start a chat with the event owner directly from the detailed event screen. The chat was a lot of work as expected, I wouldn't have done it without the help and understanding of my teammates ;)

Scrum master is a completely new experience to me, during this sprint I had to devote 200% of the time in coordinating teamwork: on one hand trying to allocate jobs and emergency fixes and, on the other hand, thinking about how to approach the communications in an acceptable manner. Being scrum master feels totally different than just being a member as I felt all the burden on myself and work seemed endless. For this sprint I knew we really needed to get some hard-core things done, like chats, image storage, interaction of app and cloud database, and actually making the app work, so I tried to set a role for the whole team as a 'get-things-done guy', manage to increase the morale when some members feel down, and easing the atmosphere, those are things I would never have experienced before and they are just amazing.


## John
During this sprint I implemented recipe storage, the more drop-down menu for the bottom bar, and refactored navigation (this pull request is still not completely finished). Overall I'd say this sprint went pretty smoothly (apart from the usual merging pains). 

## Pau
During the sprint I have working in populating the map with actual events from firestore. I also added the connection between events shown in map and its detailed screen. I have spent more than 14 hours because I had never used mock firestore emulator before and I run into a lot of trouble. However, I managed to finish what needed to be done for this sprint. As usual with tasks related to map, not a high test coverage has been achieved. Overall, I am happy with the result of this sprint.

## Dayan
For this sprint, I focused on fixing small functionalities that were missing on our app. I did the following:
- Create a screen where we can see in detail a recipe
- Link this screen with the recipe feed (so when clicking on the feed it shows the recipe)
- Keep in memory the votes of the user (and at the same occasion block non logged in user to vote in the feed)
- Add timestamp to the recipe, to let user how they want to order the recipes in the feed (by creation time or note)

I also tried to fix the bug with the layout not correctly updating in the feed when clicking on the buttons. I still haven't managed to do it, but I have found a similar issue in stack overflow, so I am gonna try to test it next sprint. Except for this last tasks, the rest went pretty smoothly on my side this sprint.

## Nino

During this sprint, my primary focus was on rectifying a few critical bugs, including the profile loading issue, the sign-up error, and race-conditions in the test suite. These errors had been introduced by me during the previous sprint as I was pressed for time. Consequently, I dedicated a lot of time these problems and ensuring the app functions smoothly.

In addition to bug fixes, I successfully implemented the functionality for storing profile images in Firebase. This enhancement further enriches the user experience, allowing them to personalize their accounts with a unique image. However, I must admit that the time invested in this task exceeded my initial estimate.

Despite the setbacks experienced during this sprint, I have learned valuable lessons on time management, thorough testing, and the importance of delivering high-quality code. Moving forward, I try to apply these lessons to future sprints, ensuring a more efficient development process.

## Daniel Bucher
During this sprint I implemented the storage of the tupperware data with Firebase Cloud Storage. I needed to debug a lot, because the error messages / behaviour of Cloud Storage wasn't that evident all the time. For that I'm very thankful for the rubber duck debugging session with Haolong and Alexandre. Additionally, I also implemented the Swipe Screen, which I'm quite proud of and did some smaller tasks on the side. The estimates were more or less accurate.

## Overall team

In this sprint we worked on and solved some serious and hard tasks, including chat, image storage, storage & retriving of data from cloud database. Apart from those tough features, we also focused on polishing the app even closer to the production level: we finished the logic of navigation between screens, figuring out app flows, getting rid of development screens, etc. Now the app is better than ever before, and almost ready to use.

As we more and more get to know each others' part, teamwork are smoother than before. We put trust on each other's code in that it is bound to work, and start work on that basis, this greatly boosted efficiency.
