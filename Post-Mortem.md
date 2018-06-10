## **Sound Chart** by Roger Hurtig, 2018-06-11
### Abstract
This project constructed a SPA called Sound Chart with the **React** framework, using typescript/javascript. Two express servers were created, both using JavaScript. Server 1: hosts the SPA application. Server 2: handles the MongoDB database and also serves as a homepage. Migration of the react-app to **react native** has been started.
#### Conclusions
* The first 90% of a project is "easy". The last 10% involving production is were the unexpected events occur.
* React is a great framework for webbpage applications. But I would not use it if the goal is a mobilephone application.
* PhoneGap is outdated, the hybrid mobile applications is on its way out? Instead I would recommend react-native.
* Create a mobile phone application in react-native and then migrate it to a webb-application. The opposite is more complex and time consuming.

### Introduction and Background
#### Purpose and goal
The purpose of the Fart Chart is to provide a humor application. The goal is to create an app that measures the decibel level through the speaker and presents the result to the user. 
This includes: 
1. Audio for different decibel levels rates the performance. 
2. The user can login with Facebook authorization or as Guest. 
3. Authorized user can choose nickname, save decibel value, check personal top-10 high-score, choose audio genre.

#### Work procedure
The project has been conducted as distance studies at half-time for 10 weeks. The working method that has been used was a Unified Process-like [WIKI, UP](https://en.wikipedia.org/wiki/Unified_Process) and project management / control, SCRUM has been used [WIKI, SCRUM](https://en.wikipedia.org/wiki/Scrum_(software_development)). It has meant weekly iterations, with a group meeting per week. The meeting has been a video conference over slack. The group consisted of 5-6 students and one teacher. Prior to each iteration, the previous week's work was presented, as well as the planning for next iteration. All material in the project has been versioning on [GitHub](https://github.com). The project was completed with a project report.

#### Implementation/Technology
The programming language that has been used is JavaScript. The React framework/library [WIKI, REACT](https://en.wikipedia.org/wiki/React_(JavaScript_library)) has been used to build the front-end SPA [WIKI, SPA](https://en.wikipedia.org/wiki/Single-page_application). The Express framework [WIKI, EXPRESS](https://en.wikipedia.org/wiki/Express.js) and database MongoDB [WIKI, MONGODB](https://en.wikipedia.org/wiki/MongoDB) has been used to build the back-end. Ajax call [WIKI, AJAX](https://en.wikipedia.org/wiki/Ajax_(programming)) handles the communication of high score data between the SPA and the database server. The development of the product has been through Test Driven Development [WIKI, TDD](https://en.wikipedia.org/wiki/Test-driven_development). All functional features has been covered by either automatic testing or manual testing.
* Validation of decibel measuring: [Decibel meter](https://github.com/1dv430/rh222ki-project/wiki/Decibel-meter)

##### Fart Chart
![Use Case: Fart Chart](https://github.com/CusterIO/React-SoundChart/blob/master/img/fartchart.PNG)
##### Sound Options
![Use Case: Sound Options](https://github.com/CusterIO/React-SoundChart/blob/master/img/soundoptions.PNG)
##### Guest
![Use Case: Guest](https://github.com/CusterIO/React-SoundChart/blob/master/img/guest.PNG)

#### Positive Experiences
Taking an ridiculous idea and implement it according to the vision document. To be able to solve and adapt to unexpected issues. All of this displays what steps the education has taken me in the field of programming. I learned the basics of the react framework and I will for sure use it in future programming tasks. 

**Planning is the key for success.** Every time I got stuck, I used a blank white paper and started to draw up a plan. I still remember when I started on examination 2 in 1DV021 - I started to headless write code and checked errors with console.log. I ended up focusing on the wrong key points and had to rewrite the entire code again.

#### Negative Experiences
Creating comprehensive automatic tests of the code is really time-consuming. Best way would be to break down all code to small components and implement an automatic test for each component. Though due to my inexperience with React, I started with creating larger components with all kind of features in it. Code refactoring would solve it but I don't have time to do it before deadline. Instead I took the easy way out, and performed manual testing on features that are dependent on the larger components. Some components with generic logic has automatic testing.

My plan was to migrate the app to mobile android devices. I am not even close to finish that due to allot of code-refactoring and a few modules that do not work with react-native. I tested react-native in the first 2 weeks of the project and really liked the interface on the mobile phone. Though I had issues with Facebook authorization and after doing some risk analysis I choose the safe way out with regular react framework and ended up with a Webb-application.

Production ready! The first 90% of the project went so smooth. The last 10% including production was a pain the **. The application was running so smooth in local development environment but when launched on a live production server X amount of issues arrived. This is something I am going to be taking into consideration in future projects. 

#### Conclusion
##### General
* Chose target platform and make it work before migrating to other platforms.
* When using **React**, build you application from many small components rather than a few larger components.
* Plan for unexpected time consuming issues when preparing for production.
##### Fart Chart
* Finish migrating the application to react-native.
* Implement new features like unlocking new sounds according to decibel level.
##### Personal
* Create my future applications based on small components that can easily be implemented for automatic testing.
* Learn more about react-native.