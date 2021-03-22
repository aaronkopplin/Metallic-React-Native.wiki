Prepared By: Aaron Kopplin, Brad Samack, Josh Hubbard, Myren Mitchell

## Intended Progress

Team Metallic started this sprint with the goal of...

Aaron - For me, this sprint was all about Ethereum accounts. I intended to allow for depositing ether, sending payments, and working with addresses and accounts. I succeeded in depositing test-net ether to the accounts, as well as querying the blockchain for account balances using infura, which is an service provider that allows us to interact with the ethereum blockchain from javascript.

Brad

Josh went into sprint 3 with the goal of first completing the functionality of the user search screen, which was a rollover from sprint 2, to allow for the list of matches to update dynamically as text is entered. Next was to wireframe and add functionality to the payments screen to allow mock payments to be sent from one account to another. These mock payments will be replaced with actual payments in the next sprint. The search functionality was quickly completed with Aaron's help. As for the payments screen, a full preliminary wireframe has been completed, but sending mock payments between users is still a work in progress and will be completed in the next sprint.  

Myren started off the third sprint by first finishing up the styling of the Recent Chats page from the previous sprint. Afterwards, they began working on adding a feature to allow users to upload and change their profile pictures.

## Progress Reflection  
The beeps and the boops do the things.

Aaron - This sprint, I learned a lot about ethers.js, the javascript library we are using to talk with our ethereum blockchain service provider. This provider is an api endpoint that can interact with the ethereum blockchain. This sprint, I moved the account creation from app.js to the create account page. I also reworked the way that the account is stored and retrieved from memory. Then, I deposited some test ethereum to our accounts and was able to successfully display the correct balance of the accounts. I intended to send payments between accounts this sprint, and I did write a script for that but I have not tested it. I was sidetracked from testing this when I noticed that the addresses for each users account were not stored on firebase yet. So, I went about adding that information to the database. Now, all new accounts have addresses generated for them and the public address is stored on the database. This will allow us to better test the payments page, and next sprint we should be able to make payments between accounts and have them displayed on the app for the user. This sprint, I also moved the account information (public address, private key, and mnemonic) to a separate page that the user can access through the account page. This way, our app is more in line with the idea of hiding the confusing information from the user, and improving the user experience. 

Brad

Josh feels that he has made a reasonable amount of progress throughout sprint 3, but thinks that he could have been a bit more productive when it came to completing the payments screen. Though Josh feels that he could have done more, he did learn a considerable amount about better working with Firebase, which will better help with finishing the payments screen.  

Myren did not make as much progress as they wanted, but the work involved in connecting our project to Firebase storage and working with image pickers ended up being much more complicated than we originally though it would be. So far, they have been able to upload photos using the React Native image picker to Firebase Storage and in the next sprint, they will focus on retrieving these photos to be displayed on the MyAccount page.

## Problems Encountered
Have you tried rerunning the program? Oh yeah, have you tried doing it again? Maybe if we look at the screen long enough the problem will just go away?

Aaron

Brad

Josh ran into a few problems while working on the payments screen with one being more critical to progression than the rest. This main problem concerns sending a message from one user to another and having that message to appear on the other's screen shortly after being sent to them. Currently Josh hasn't worked through getting this resolved, but he has found out which method isn't the solution while also finding out what the solution will most likely be. This solution will be working with a realtime database in Firebase rather than with firestore. The other problems that were encountered were minor and just the result of some unfamiliarity working with different aspects of communicating with Firebase.  

The main problems that Myren ran into during this sprint revolved around getting information from the React Native image picker, such as the chosen image's filename and uri. Without this information, it is impossible to upload the file to Firebase storage. Then once they were able to upload photos successfully, the file type was changed by Firebase and they realized that it is caused by an error that the development team is currently working on fixing. This ended up taking up much of the second half of the sprint's time since they had to use a different system to send information over to Firebase.

## Projected Progress
On our way to becoming the next bill gates

Aaron - Next sprint, I will be implementing payments between accounts. I will also be making the user experience better along the lines of ethereum accounts. Users need to be prompted to back up their accounts. Ethereum balances can be retrieved using this mnemonic, which is the random seed that was used to initially generate the public and private keys for the account. Users should also be able to restore an account from their mnemonic. Lastly, I will be displaying a QR code for the account on the account details page, which will allow users to deposit eth to their account by scanning this QR code from another ethereum wallet provider. 

Brad

Josh will finish completing the workings of the payments screen in the next sprint. Along with this, he will work on wireframing the recent chats screen, displaying all users that the logged in user has had a chat/payment with on that screen, and on selecting one of these users, navigating to the payments screen and populating it with the corresponding message feed and user information.  

Myren

## Update of Burndown Chart
![Burndown Chart](https://github.com/aaronkopplin/Metallic-React-Native/blob/master/Burndown%20Chart%20Sprint%203.png)

Issues Modified / Migrated over for sprint 4:
Josh - Allow for payments/messages to be sent from one user to another and have both involved user's payment/message feed to update in real time.  

Issues Created for Sprint 4:  
aaron - prompt the user to add external eth to their account  
aaron - prompt the user to back up their account with mnemonic  
aaron - add qr code to account detail page  
aaron - work with payments page to make and display payments  
aaron - restore account from mnemonic  
Josh - Wireframe recent chats screen  
Josh - Have recent chats screen show all users for which the logged in user has had a chat with  
Josh - Navigate from recent chats screen to payments screen and populate message feed with sent/received messages

More will be added as needed.

## Teamwork Reflections  
Aaron - Sprint three was a little overwhelming for me at first with the amount of work that I needed to do. At the beginning of this sprint  I was very unfamiliar with ethere js. However this sprint, I learned more about ethers js, and used it to create accounts as well as talk with the ethereum blockchain using the built in provider class, which takes an api key for an infura provider. I had to make an infura account for the app as well. I also learned how to get free test ether from a faucet. I did not accomplish sending payments this sprint, but I did lay the necessary ground work and I feel confident about next sprint now that I have more experience with ethers js, firebase, and react native. 

Brad

Josh feels that there continues to be good group teamwork and communication. We are helping each other out when one of us runs into a roadblock and it is brought up in our group meetings. The group dynamic has also worked out in a way that we have figured out what each of our strengths are and have taken tasks that best fit each of us in order to produce quality coding/development at a quicker pace.   

Myren

## Conclusion  
In the end, what is life?