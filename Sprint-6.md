# Summary for sprint 6
## Haolong
This sprint I worked on the destabilization task. Mine was dealing with the basics: the challenge data class, the storage of challenge in firestore, the challenge service interacting with the firestore. I wrote a lot of comments in the code for convenience of use. Apart from the destabilization task I also implemented the logistics for starting a chat between two users, mainly to allow for the matching tups logic.

Generally the sprint was a smooth one, I was able to work fluently with my teammates.

## John
For this sprint, I implemented a challenge feed screen from which users can create, browse, search, and filter through challenges. The hardest part of this was merging everyone's features together and due to bad organization on my part I haven't been able to fully test my feature. 

## Pau
During this week I have been focused on the tasks of the destabilization sprint. My main tasks have been to create the detail view of the challenges and manage the logic for the app user to join a challenge. In addition, I have also implemented a position selector so that the creator of challenges and events can choose the direction where it is going to happen. It has been a pretty smooth sprint because I have been working from the beginning. However, I had to work a little over 14 hours because I ran into problems with the Firebase emulator. Overall, I think that this week has been quite a good progress with the app and that the main features are already implemented. Let's go for the last one :)

## Dayan (Scrum master)
For this sprint, I focused on implementing the offline mode of the app. For the first part of the sprint, I used the local storage of the android phone (room storage) to store the data for it to be seen in offline mode, but it made the code slower. This took me a while to make it work and later, Daniel showed me that Firestore had already a local cache implemented for the offline mode, so in the end I decided to keep the cache system which was more clear and easy to maintain. So now the offline mode deactivates any modification of the data (vote, add new items), since the image repository and auth repository don't have an integrated offline mode.

## Nino

I this sprint I created a Voting screen, Ranking screen and a detail tupperware view. Then I created two wrapper screens to the voting and ranking. These are responsible for the display logic and providing the data from the logic. As we said we should not use viewmodel anymore. It took me the time i estimated, but i was not able to finish testing for the wrapper screens. 

## Daniel Bucher
This sprint I implemented the logic behind the swipe feature, so that we actually can display the tupperware, swipes are remembered and matches are actually happening. The implementation went smoothly and took me as long as estimated. Unfortunately at the end of the sprint we encountered issues with our test suite. Some tests are randomly failing again, this has maybe sth todo with the firebase auth, but we definitely need to look it into it. These issues disturbed our workflow quite a bit, because we needed to comment out failing tests to have a presentation ready, which definitely shouldn't be done. 

## Overall team
This week, we had to tackle a new unexpected feature: the challenge. As a team we discussed our vision on how this feature would look like, and after having agreed we shared the implementation between our team. For this week, communication was really important to ensure that each individual implementation would come together to create a well designed new feature. In parallel of this feature, the swiping feature is finally working and a offline mode is added to enable our fellow students with no internet package to keep using the app.

This sprint was really challenging 😉, we had to coordinate more then usual and also as we are approaching the end of the semester we have the other projects catching up making it harder to finalize the product. Despite all the challenges, I am proud of our team for pulling through this sprint.