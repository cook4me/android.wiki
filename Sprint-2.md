# Summary for sprint 2

## Haolong
I finished the implementation & tests of the _**login with email**_ feature. The user now is able to sign in with signed-up email and password pairs. Before logging in, the feature checks if the input email is valid and if the input password is blank. Upon a request to log in, the user will receive a notification among _successful login_, _non exist user_, and _wrong password_, informing the login result.

The whole coding took much more time (~13h) than expected (7h), because I was not familiar with Kotlin and Jetpack Compose, and had to literally start from scratch, also the testing with a cloud backend is totally new to me, I couldn't done all the work without the kind help of my teammates.

## John
I was assigned with creating a tupperware creation screen. For now the user can add photos from the gallery or taken from the camera, add a title and a description and create a tupperware that gets sent to our firebase database. I spent a significant amount of time trying to find good ways of testing and implementing my features. For next sprint my time estimates should be more accurate as I've gotten more used to the framework.

## Pau
I have been in charge of implementing the Maps screen. Even though I had already implemented the Bootcamp activity, I discovered a new library that could be very useful to us: Google Maps Compose Library. However, it has took me so long to discover how to test it (it is a very new library with few documentation and tutorials). What I spent most of my hours has been trying to pass CI with the maps implementation. This made me impossible to finish all my issues (tasks related to the maps). I finally managed to pass the tests and CI and it has already been pushed to main branch. Now that the setup is ready (it took me 14 hours), I will be able to start working in the actual features. Now, everything is going to be more straightforward.

## Dayan

I was in charge in creating a form that the user fill in order to create an event. I tried to create multiple small generic components that could be reused throughout the project in order to be more consistent and also facilitate future implementations. The implementation took me more time then planned, as testing was harder than I thought. I also had quite some issues passing the CI and at the end android studio stopped working on my computer, which made the final moments harder then they should be. Next sprint I should be more used to the _Kotlin_ and _Jetpack Compose_ so the coding should go faster and my time estimate more correct.

## Nino
I implemented the profile screen and the profile edit screen. In the profile screen, I added a lazy Gridview to display the images from a user (recipes). On top of that, the user informations are displayed on this screen. The user informations are the following: username, allergies, bio, and user image. In the profile edit screen, I implemented a way to upload a new image and change the other information. This took me overall more time than I estimated. It took me a minimum of 12 h instead of 8. But this is primarily due to some setup issues I needed to fix to pass the CI test. To pass the CI test took me about 4 h. Then I added some more features as first planned as the user edit screen. But overall it was a really good first sprint. Our team collaborated a lot. This helped. The team was also really well managed by our Scrum Master.

## Daniel Bucher (Scrum Master)
My main task this sprint was to make sure the setup works and everybody can contribute to the project. So I spent a considerable time supporting my teammates with challenges like testing. I could only finish one issue regarding the firestore / firebase emulator setup and it took me way longer then expected (9 hours instead of 5h). Furthermore, I spent a significant amount of time to merge the disconnected features together to have a working demo at the end (4h instead of 2h). So I definitely can improve my estimates. I like the team spirit so far, everyone is supportive and is trying to help. We should definitely keep that up! 

## Overall team
We did two daily meetings per week, which helped a lot to coordinate between each other and see if someone needs help. We definitely need to improve our output/efficacy. We didn't deliver that many features, because we had to overcome a few obstacles like setup and how to test, this is also reflected in all our time estimates. The planning overall can also be improved, because there were too many user stories planned for this sprint.
