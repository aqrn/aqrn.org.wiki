# Lessons Learned
**Brin-**

One lesson I learned is that it is helpful to communicate about the syntax and content of VCS commit messages and how to do branches and merging.  This is a potential issue that I had not anticipated, but I realized that different people and teams have different methods of using VCS and it is important to communicate well about that even before starting to use a VCS.

A second lesson is the importance of performing different kinds of testing and the difficulty of comprehensive testing.  Incorporating each of the different types of testing from the book into our testing plan was very helpful, but also helped me to reflect on how each component of the system needs to be looked at multiple ways when testing. Obviously, you can't test absolutely everything, but even in a relatively small application like ours, there was still quite a bit of testing that needed to be performed and we could have done even more then we did.

On the other hand, I think we did several things quite well. Discord turned out to be an easy and effective way for us to communicate. The bi-weekly check-ins that we implemented in the last few weeks of the semester helped me to stay accountable because I had defined goals and deadlines. We also used our VCS early and often. Our requirements were quite well-defined and we had to do very few modifications. 

**Jessica-** 

I’ve grown a much stronger appreciation for the importance of each step in the software development lifecycle throughout this course, in part because our textbook approached the SDLC from a developer’s perspective (where I feel most comfortable), rather than a project management perspective.

Specific to the flow of our project, I found that I really liked using the GitHub wiki feature for our documentation. We started out using Wrike for task management and had some Google Docs floating around, as well, but once we started using the wiki and got everything (code and documentation) in the same VCS, I found it easier to keep track of things and collaborate remotely. Using Discord for real-time communication was also very helpful.

The biggest takeaways for me are that excellent communication between team members is crucial, and the more a team masters and utilizes each step of the SDLC process, the more smoothly the entire project will go (with extra care given to earlier stages, as making changes becomes more and more difficult as you move along). For example, I didn't realize until we left the design stage that our main form input design didn't account for the possibility of typing in a city name (which would require a much smaller font size than what we're using for the 5-digit zip code). Adding that feature will require modifying the aesthetic of the page and modifying our original UI design.

Lastly, I'll second Brin's point that our weekly check-ins were a great way to stay accountable and on task with tangible short-term goals.


# Technical Decisions
We decided not to implement cookies. The rationale for this decision was that the only item we would store in the cookie was the user's "home city" and a user can simply bookmark the appropriate URL for their city.  


# Roles and Accomplishments
Jessica - Executive Sponsor, Developer, UI Designer.

Jessica handled a large portion of the development. She researched how to deploy the app and deployed it using Digital Ocean. She also handled pushing changes from the git repository to the app after it was deployed.

Samantha - Developer, Maintenance Manager.

Samantha assisted in writing the HTML and CSS code and created a maintenance plan for the app.

Brin - Project Manager, Developer, Tester.

Brin assisted in development, created a testing plan, and performed the bulk of the testing. She also created and managed our Discord server and lead our weekly team meetings.