Prepared By: Aaron Kopplin, Brad Samack, Josh Hubbard, Myren Mitchell

# Abstract
Metallic is an intuitive payment platform, that allows users to easily make cryptocurrency payments to their friends based on their Metallic usernames, rather than using long and unwieldy cryptocurrency addresses. Metallic hides the technical details of making cryptocurrency payments, and offers a smooth platform where users can find their friends profiles, and start sending, receiving or requesting payments in seconds - without having to learn how to manage a cryptocurrency wallet, or understand how cryptocurrency payments work under the hood.

The implementation of Metallic is best suited for a mobile application, which would reach the largest audience, while preserving the best user experience. We built Metallic using React Native, which supports both Android and iOS platforms. Each metallic account comes with a secure randomly generated ethereum wallet which can easily accept ethereum deposits. Security is an important concern, so account security is achieved through Firebase user authentication and wallet security is achieved by storing the wallets on the end devices rather than in the cloud. 

# Introduction
Cryptocurrency is a rapidly growing form of digital payment that opens the door for anyone to immediately make a payment to anyone else in the world at nearly no cost. It represents the end of the era of central banks, and the beginning of the era of uncensorable, distributed, peer to peer commerce.

Though cryptocurrency aims to be an open platform, it still has its shortcomings in that getting started in crypto has a daunting, if not overwhelming, learning curve. It remains nearly inaccessible to those without a technical background, or those not willing or unable to invest time into learning a new way of doing commerce. 

Cryptocurrency transactions happen between public addresses that are usually roughly thirty character outputs of cryptographic hash functions that look something like this: “35hK24tcLEWcgNA4JxpvbkNkoAcDGqQPsP”. To gain mainstream adoption, cryptocurrency needs platforms that make it simple and enjoyable to use, and prevent the user from getting sidetracked or lost in understanding the technical details.

To solve these problems, we have developed a mobile application available on both iOS and Android platforms called Metallic. Metallic allows users to easily manage and send their cryptocurrency without getting overwhelmed by public addresses, private keys, and complicated price charts. On Metallic, you can create a profile which displays your name, username and profile image. To find your friends, just tap on the search icon and type in their name or username. Click on their profile and you can easily add them as a contact for future reference, or begin sending and receiving payments from them. 

# Metallic
### Ethers JS
Ethers JS is a javascript library that connects to an ethereum blockchain data provider, and contains functions for creating and managing ethereum wallets. Ethers JS has useful functions for Ethereum wallets like random wallet generation, wallet recovery from either a private key or mnemonic phrase, creating and signing transactions and connecting to data providers. Metallic uses Ethers JS because it can be integrated into react native projects, unlike other ethereum blockchain libraries. 

### Ropsten
Ropsten is an Ethereum Test network that Metallic uses to mimic using real cryptocurrency. Ropsten has a public blockchain with an unlimited supply of ether, which is freely available from faucets online like https://faucet.ropsten.be/. Developers can paste their metallic addresses into the faucet and receive test ether at no cost. Ropsten acts nearly identically to the real Ethereum blockchain, and all of the same code can be used to send payments on the real blockchain. The only thing that changes in production code is the provider connection. 

### Infura
Infura is an Ethereum Blockchain Data provider that Metallic uses to connect to the Ropsten test network. Metallic connects to infura through an HTTP connection and can send transactions to the blockchain and read data from the blockchain like the current gas price or the balance at a particular address. 

### React Native
Metallic was written in Javascript using the React Native platform for cross platform compatibility. React native supports both Ethers JS and Firebase. 

### Expo
Expo is a mobile app and development tool that can boot react native apps from source code onto a development device. We used Expo during development to quickly test code. After making changes to the source code, expo can reload part of the app at run time. 

### Firebase
Firebase is Google’s scalable cloud database and user management system. Metallic uses Firebase to create user accounts and authenticate users when they log into the app. User account data is associated with each user account, and can be retrieved using the unique identifier associated with each user account. Data is stored on Firebase within collections of documents. This data is then queried, so that we can display it to the user. See Figure XX for a demonstration of how we retrieved a user’s contacts through a query.

### Repository Organization and Management
All code for the project is hosted on a public Github repository. Apart from a few javascript files in the main project directory all of the code is contained within the “src” directory. Here we have multiple subdirectories for the app:
Ethereum: for housing all the javascript files for work on the Ethereum blockchain. 
Firebase: is for configuring our database and function calls to that database. 
Screens: makes up the app itself. All individual screen code and functionality is contained here. 

For uploading content to the github we utilized a multitude of branches for separating our work and focusing work on specific features (See Figure XX). This allowed us to each use our own working versions of the app without worry of someone breaking it with code they pushed. It also made it easier for each other to test each other's code and see the changes made on their end because everything was separate so the specific changes were easy to notice. 


## Areas of Technical Growth
# Software Engineering Code of Ethics and Professional Practice

### Principle 1: PUBLIC
_1.01. Accept full responsibility for their own work._

Every member of the team was responsible for their individual code contributions to the project.

_1.03. Approve software only if they have a well-founded belief that it is safe, meets specifications, passes appropriate tests, and does not diminish quality of life, diminish privacy or harm the environment. The ultimate effect of the work should be to the public good._

Team members only contributed work that they believed to be for the benefit and good of the future product user.

### Principle 3: PRODUCT
_3.02. Ensure proper and achievable goals and objectives for any project on which they work or propose._

When setting goals for individual sprints, all team members worked together to create manageable goals for each other to work towards.

_3.10. Ensure adequate testing, debugging, and review of software and related documents on which they work._

All team members were responsible for properly debugging and testing their code before merging it into the working code.

_3.13. Be careful to use only accurate data derived by ethical and lawful means, and use it only in ways properly authorized._

All data stored from this program is given with the full consent of the user.

_3.14. Maintain the integrity of data, being sensitive to outdated or flawed occurrences._

The program strives to keep the database as up-to-date as possible.

### Principle 4: JUDGEMENT
_4.04. Not engage in deceptive financial practices such as bribery, double billing, or other improper financial practices._

Our project does not take any money from our users and all transactions between users are exclusive to those two users.

### Principle 6: PROFESSION
_6.06. Obey all laws governing their work, unless, in exceptional circumstances, such compliance is inconsistent with the public interest._

The team took current laws into account and created a project that complies with the law.

_6.07. Be accurate in stating the characteristics of software on which they work, avoiding not only false claims but also claims that might reasonably be supposed to be speculative, vacuous, deceptive, misleading, or doubtful._

When presenting information on our project, the team strives to present an accurate representation of the program's capabilities.

_6.08. Take responsibility for detecting, correcting, and reporting errors in software and associated documents on which they work._

While the time was developing our project, any errors that we found while testing our code was added to our github repository list of issues. When we had finished our goals for a sprint and had extra time, we would work our way through the list and correct as many errors as we could.

### Principle 7: COLLEAGUES
_7.03. Credit fully the work of others and refrain from taking undue credit._

Every member of the team was acknowledged for their individual contributions to the project. This is documented in individual commits to the github repository and is documented in our project journals.

_7.04. Review the work of others in an objective, candid, and properly-documented way._

Team members tested and looked over each other’s contributions to the project to ensure proper progress was being made.
### Principle 8: SELF
_8.01. Further their knowledge of developments in the analysis, specification, design, development, maintenance and testing of software and related documents, together with the management of the development process._

This project allowed all of the members to improve on their application design skills, gain knowledge of React Native, and develop testing strategies during the course of the project’s development.

_8.05. Improve their knowledge of relevant standards and the law governing the software and related documents on which they work._

While developing our project, the team strived to make our project match standards already found in the public through other currency transfer applications.

# Teamwork Reflection
For this project, communication was key to making progress during the sprints. We met two to four times each week on discord, regularly staying on the call for more than two hours. Our real time collaboration was highly effective when we were working together on a particular task. Often, one member of the team would be working on a feature, and if they were stuck another team member could quickly suggest alternative solutions. 

We split up much of the work, with areas of focus including each of the main screens of the app, blockchain code, user interface improvements, and database code. This proved to be an effective framework, especially when working on cross functional items, like integrating multiple screens or systems within the app because each team member knew their area of focus well. 

# Conclusion
Metallic leverages several technologies to create a user experience that gives users confidence when sending and receiving cryptocurrency payments. Thanks to React Native, metallic is cross platform by default and can be deployed to the majority of mobile devices in the world. Additionally, only an internet connection and some cryptocurrency is required to interact with the blockchain and every other account on metallic. Once an account is created on Metallic, users will find it incredibly easy to manage their wallet and interact with other wallet owners. Firebase cloud database makes accounts secure by managing all user account authentication as well as account data, like usernames, emails, passwords, and public addresses. Lastly, metallic ensures cryptocurrency wallet security by storing sensitive information only on the end device. Users can easily back up their wallet by recording their mnemonic phrase, which can be used to recover funds in the event of a lost account or device. 