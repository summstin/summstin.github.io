---
permalink: /
title: "Professional Self-Assessment"
author_profile: true
redirect_from: 
  - /about/
  - /about.html
---

When I started the Computer Science program in August 2023, I thought of programming as getting code to run. After completing the program, I see it vastly different. Software development is about building applications that other people can depend on. Code should be organized so it can be maintained, efficient enough to handle real data, and secure enough to protect the information users trust it with. My ePortfolio reflects how my understanding of software development has changed throughout the program. It brings together three artifacts that I revisited and improved during my capstone, demonstrating the technical skills I have developed and the direction I want to take in my career.

**How the Program Shaped My Goals**

Throughout the program, I learned to look beyond the immediate programming task and consider who will use the software, what they need from it, and how I can verify that it works correctly. This has influenced my interest in software quality assurance and testing. I enjoy identifying problems, understanding why they occur, and finding ways to prevent them from happening again. I would like to work in a role where I can contribute to reliable software through testing, problem-solving, and collaboration with other developers. I am also interested in software development and database-related positions because those areas have been an important part of my education.

The capstone reinforced the importance of being able to explain and support technical decisions. Rather than simply making changes and assuming they were improvements, I had to evaluate the original code, identify weaknesses, implement solutions, and demonstrate the results through testing and performance measurements. I have come to value writing maintainable code, documenting decisions, and being willing to recognize when an approach can be improved. These are habits I plan to carry into my professional career.

**Collaborating in a Team Environment**

Working effectively with others is an important part of software development because applications are often created, maintained, and improved by teams. Through CS-250, I learned about Agile development practices, Scrum roles, sprint planning, and the importance of communication throughout the software development lifecycle. This helped me understand how developers divide responsibilities, manage changing requirements, and work toward shared project goals. Although most of my programming assignments throughout the degree were completed independently, these experiences helped me understand the processes and expectations involved in professional team environments.

I also learned the importance of making my work understandable to others. During the capstone, I used instructor feedback to reevaluate my implementations and make improvements. For example, I clarified the password-hashing method used in my Weight Tracker application, documented my benchmark methods and repetitions, and provided additional testing evidence. I also recorded a [code review](/portfolio/portfolio-3/) of my original application to explain the problems I identified and the reasoning behind my proposed improvements. These experiences reinforced the importance of accepting feedback, communicating technical decisions, and producing work that another developer can review and maintain.

**Communicating with Stakeholders**

Communication is an important part of turning technical requirements into useful software. Developers need to understand what users are trying to accomplish and make decisions that support those needs. Throughout my coursework, I practiced translating project requirements into functional applications and explaining technical decisions through documentation and written reports.

In CS-465, I developed the Travlr Getaways application, which involved working with both backend functionality and an Angular frontend. This project helped me understand how application requirements influence different parts of a system and why the frontend and backend must work together to provide a consistent experience. In my Animal Shelter Dashboard project, I also considered how users would interact with information without needing to understand the database behind it. Instead of requiring users to work directly with database queries, the dashboard provided filters and visualizations that made the information easier to explore.

I have learned to adjust how I communicate depending on the audience. Technical documentation needs to be precise enough for another developer to understand the implementation, while explanations for general users should focus on functionality and results rather than programming terminology. Being able to communicate in both ways is something I consider important as I move into the professional field.

**Data Structures and Algorithms**

My coursework helped me develop a better understanding of how data structures and algorithms affect the efficiency of software. I learned that solving a problem is only part of the process; selecting an appropriate approach and understanding its performance are equally important.

In CS-370, I worked with reinforcement learning and developed an understanding of how an agent can learn to solve a problem through repeated interaction with an environment. My CartPole project used a Deep Q-Network to train an agent to balance a pole, introducing me to concepts involving neural networks, experience replay, and reward-based learning. This project strengthened my ability to work through unfamiliar technical concepts and understand how algorithms can be applied to practical problems.

I further developed these skills during the capstone through the Weight Tracker analytics component. I implemented functionality to process weight entries, handle invalid records, resolve duplicate dates, calculate rolling averages, and identify when a user crossed a goal weight. I used a running sum to calculate rolling averages more efficiently rather than recalculating each window from scratch. For date-range searches, I compared an in-memory binary search approach with an indexed SQLite query using datasets of 1,000, 10,000, and 100,000 records, averaging three runs on an Android emulator. SQLite's per-query time stayed nearly flat at about 71 to 92 microseconds, while the in-memory approach took about 15 to 18 microseconds at the two larger sizes. However, the in-memory approach required a one-time load of up to roughly 400 milliseconds, so it only paid off when many queries ran against the same loaded data. This experience showed me that the better algorithm depends on how the data is used, not on complexity analysis alone.

**Software Engineering and Databases**

Software engineering has been one of the most significant areas of growth throughout my education. Early in the program, I was primarily focused on getting an application to function. Over time, I developed a better understanding of the importance of application structure, maintainability, testing, and documentation. I learned that software should not only work when it is first completed but should also be organized in a way that allows it to be updated and improved.

My Weight Tracker capstone enhancement demonstrates this development. The original application combined database operations, application logic, and interface functionality in ways that made it more difficult to maintain. I reorganized the application using a ViewModel and repository structure, separated goal-related logic, and introduced a notification interface. I also used coroutines to move database operations off the main thread, added input validation, and wrote 49 automated unit tests using a fake repository. These changes made the application easier to maintain and allowed important functionality to be tested independently of the Android interface.

Database development has also been a major part of my coursework. I gained experience with relational databases such as SQLite and MySQL, as well as document databases using MongoDB. In the Weight Tracker, I redesigned the database structure so weight entries and goals belong to individual users. The original upgrade path dropped every table, so I wrote a migration that keeps existing accounts, weights, and goal data. Because the original version had no concept of ownership, the migration assigns existing weights to the first account. In the Animal Shelter Dashboard, I improved the database module by separating connection configuration from application code, adding safeguards against unsafe empty updates and deletes, and using MongoDB aggregation to process breed counts on the database side.

I also tested the performance improvements made to the Animal Shelter Dashboard. On a collection containing 10,000 documents, indexed queries examined as few as 4 to 17 documents, compared with a collection scan that examined all 10,000. Over 30 timed repetitions, mean query time dropped from roughly 4.0 to 4.3 milliseconds to 0.33 to 0.44 milliseconds. A suite of 17 unit tests covers the dashboard's database module. These results helped demonstrate that the changes improved more than the organization of the code; they also improved the application's reliability and efficiency.

**Security**

Security has become an important consideration in how I approach software development. Through CS-405, I learned about secure coding practices and worked with vulnerabilities involving buffer overflows, SQL injection, and integer overflow. This coursework helped me understand how seemingly small programming mistakes can create opportunities for software to be exploited. It also reinforced the importance of validating input, handling data carefully, and considering security throughout development.

I applied these lessons during the capstone when reviewing my original Weight Tracker application. One issue I identified was that passwords were stored in plain text. I replaced this approach with salted PBKDF2-HMAC-SHA256 password hashing using 600,000 iterations, which makes stored passwords significantly more difficult to recover if the database is exposed, and my migration rehashes the passwords of existing accounts. I also changed the database queries so that users could only access their own weight records and goals. Additional improvements included better input validation and more appropriate handling of SMS permissions.

I made security improvements to the Animal Shelter Dashboard as well. I moved database connection settings into environment-based configuration rather than keeping credentials directly in the source code. I also tested the database module against an authenticated MongoDB instance to verify that valid credentials allowed connections while missing or incorrect credentials were rejected. These experiences taught me that security should be considered when designing an application and its data access rather than added as an afterthought.

**How the Artifacts Fit Together**

The three artifacts included in this portfolio represent different areas of my Computer Science education and demonstrate how I have applied those skills through the capstone enhancement process.

[**Software Design and Engineering: Weight Tracker Application**](/portfolio/portfolio-1/)

The Weight Tracker demonstrates my ability to evaluate and improve an existing application. Its enhanced architecture, database migration, input validation, authentication improvements, and automated tests show my understanding of maintainable software design. This artifact also demonstrates how I approach identifying weaknesses in existing code and implementing changes that improve reliability and security.

[**Algorithms and Data Structures: Weight Tracker Application**](/portfolio/portfolio-2/)

The algorithms portion of the Weight Tracker demonstrates my ability to organize and process information efficiently. The analytics component includes functionality for cleaning records, calculating rolling averages, identifying goal progress, and performing date-range searches. Benchmarks averaged over three runs at three dataset sizes demonstrate my ability to evaluate algorithmic approaches using both complexity analysis and practical measurements.

[**Databases: Animal Shelter Dashboard**](/portfolio/portfolio-4/)

The Animal Shelter Dashboard demonstrates my experience with database development using Python and MongoDB. The enhanced data layer includes improved connection configuration, safer database operations, aggregation, and indexing. Testing these improvements helped me understand how database design and query optimization affect application performance and reliability.

Together, these artifacts demonstrate my experience with different programming languages, application structures, database technologies, and development practices. The Weight Tracker focuses on mobile application development, software engineering, algorithms, and security, while the Animal Shelter Dashboard emphasizes database management, data processing, and visualization. Although the projects address different problems, they share a common goal: improving existing software through thoughtful design, testing, and measurable results.

**Looking Ahead**

Completing the Computer Science program has given me a foundation in software development, database management, algorithms, testing, and security. More importantly, it has changed how I approach technical problems. I am more comfortable evaluating existing code, identifying areas for improvement, and verifying that my solutions work as intended. As I begin my professional career, I hope to continue developing these skills in software development, quality assurance, or database-related work.

I created this portfolio to demonstrate not only what I have learned but also how I can apply that knowledge to improve software. I invite you to explore the artifacts that follow, which include the original projects, enhanced implementations, and explanations of the decisions and improvements made throughout the capstone. They represent my progress as a computer science student and the foundation I hope to build on as a software engineering professional.

