Prepared By: Aaron Kopplin, Brad Samack, Josh Hubbard, Myren Mitchell

## Intended Progress

Team Metallic started this sprint with the goal of wireframing our app's main pages and connecting firebase to react native.

Aaron: I intended to find a good database solution, as well as create the database, and to allow the app to create and authenticate users. 

For Brad, the goal of this sprint was setup the contact/recent chats screen and wireframing it together with the app. Along with learning more about react native and helping out on database work.

Josh: I intended on further learning React Native along with being tasked with getting the navigation between the different screens working as well as wireframing the payments screen.  

Myren: I started the first sprint intending on researching more about react native and starting work on the front end of the app. I was tasked with wireframing and creating both the login and create account pages.

## Progress Reflection  
Aaron: Creating the database required a new google account as well as adding the firebase credentials to the app to allow the app to write and read from the database. All of the pages of the app will need to talk to the database, but to get the app running, the priority was user account creation and authentication. We made use of react native state variables to handle logging in and out. Once a user is created we can see the account information of the user on the firebase console.  

Brad believes that overall the team has made some good progress with sprint 1. They started out being a little confused as to how they were supposed to begin and on which areas to start work on first. Through group communication and a fair amount of React Native tutorials the project overall has a lot more focus. It came as quite a surprise how ambitious the intended progress and goals were once work began on this sprint. The limited knowledge of React Native and the addition of firebase and other new modules required more learning than was assumed. In the end though Brad found a route to contribute through solving discrepancies between versions of the code from some navigating with and without the database.

Josh: I am proud of what our group has been able to accomplish through the end of sprint 1, especially since we came into this project with limited knowledge of React Native, and we were able to get a good base to the project that will better help with development going forward. I did fall a little short since I wasn't able to get the payments page wireframed, but I feel that development will become smoother as we continue on into sprint 2 and further develop our React Native skills.

Myren: I feel like the team has done a great job of communicating and working together for the first sprint. We did not reach all of our goals this time, but I feel like we have a much better understanding of what we need to do to hit our goals for the upcoming sprint. Also, since the team had little background experience in react native before this project, I was excited to see the progress that we have already been able to make.

## Problems Encountered  
Aaron: it was difficult to call the correct functions at the right times in the react native code to handle button presses. We also found it difficult to handle navigation, as react native seems to like 'magic' variables that are accessed through the context. the context is basically a set of global variables that are accessible within the namespace of the app. 

Technical problems Brad faced often made it very hard to really delve into the code without taking a more direct slow and steady approach to them. Initially beginning with tutorials to make sense of the code that was already written, and then adapting that to be able to merge the styles from one way of doing things with another took much more time than expected. He also ran into installation issues along with Myren requiring many modules and packages to be reinstalled constantly.

Josh: Problems I encountered were generally related to not having a good understanding of certain aspects of React Native. Some of these problems include: general syntax of the code, nesting different navigation types (Stack navigation and Tab navigation) and getting them to work with each other, and figuring out how to style the different app components (Text, TextInput, View, TouchableOpacity, Button, etc.). These problems did add on a decent amount of additional time needed to accomplish my assigned tasks, but it was a good use of time to encounter and overcome these problems as it will greatly benefit me on further development of our app.  

Myren: I had a lot of issues getting my computer to work with Visual Studio Code. Many times downloading and installing dependencies wasted a lot of time. My limited knowledge also made small additions to the app more difficult, but more familiar I get with our application and react native, the easier coding will become.

## Projected Progress  
Aaron: The goal was to allow users to create accounts and log in and out of the app. this was accomplished. 

In light of what he feels was a slow start Brad intends to add more velocity into his work going forward. With the knowledge he has learned from the past sprint he is finding it more manageable and easier to make changes within the code.
 
Josh: I believe that the currently set goals for the next sprint should easily be attainable pending any possible future roadblocks. Going forward, my schedule has lightened up quite a bit, so I am hoping to be able to complete more work than I was able to get done throughout the first sprint. For the next sprint  

Myren: We were able to successfully create the base screens for our app this sprint. Even though we did not hit our goals for this sprint, now that we have the base app created we will do a better job of achieving progress in a timely manner.

## Update of Burndown Chart
![Burndown Chart](https://github.com/aaronkopplin/Metallic-React-Native/blob/master/Sprint%201%20Burndown%20Chart.png)
The burndown chart currently is a bit inaccurate. For some of the issues we solved them a few days prior to registering them on the Zenhub. We also haven't estimated the amount of work for everything quite yet. This being the first sprint we focused more on learning our software tools and familiarizing ourselves with the code, so we also felt it a little weird including a React Native training issue. The current list of issues we also had laid out were overall too vague a topic to put as **The** tasks to be working on. Based on our progress so far and past experience this sprint we feel that creating more focused issues and assigning them will be much more fluid and easy to manage going forward.

Issues Modified / Migrated over for sprint 2:
- Wireframe Contacts/Payment History Page -> Wireframe My-Account Page / Wireframe User-Account Page
- Wireframe Payments Page | S1
- ???

Issues Created for Sprint 2:
- ???

## Teamwork Reflections  
Aaron: The team seems to be very motivated and persistent. We have been making steady progress despite encountering road blocks. 

Brad believes the team is communicating very well and is very receptive to solving any issue that arise. Working through them to improve our footing, or to help us out more down the line has been a great experience. By clearing up vague goals into more focused one Brad also believe more meaningful progress will be made and the burndown chart will reflect progress more accurately.

Josh: Having two, sometimes three, weekly team meetings is working well on getting the team caught up on what everyone has accomplished since the last meeting. This also allows us to set goals for each of us to accomplish by the next meeting, which helps with overall development progression on the app.

Myren: I have been extremely grateful to my teammates for taking the time to help me troubleshoot issues with my computer and help me understand the software development process. Everyone is great at communicating and I like how we meet several times a week to work on the project together.

## Conclusion  
Overall, the team finished the following: Login, Create account, and Recent Chats/Home pages were created and wireframed together. The Login, and Create Account pages were stylized with dimensions and aesthetic details. Created a rough UML diagram as reference to how we expect app page structure to flow. Initialized the database and integrated creating accounts within the app to the database. We also began creating and implementing a uniform styles sheet and separated our code for screen content outside of the App.js file. 