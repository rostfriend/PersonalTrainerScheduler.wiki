**Situation:**  I got a task to find an idea of database-oriented project, which would demand from me all skills and knowledge of technologies just learned on EPAM courses.  
**Task:** So I needed some really great idea that would inspire me and would be useful to the humanity, will ease and improve the work of people in some sphere.  
**Action:**  I remembered, what problems in places I visit could be solved by creating my software. There were lots of interesting ideas, but because I am visiting the GYM and like sports the idea from that sphere came to the forefront.   
**Result:** Аs a result, the idea was to create the Personal Trainer Scheduler, the software which would help gym administrators easily register clients for training sessions.    

**Situation:** To achieve my goal, firstly I had to create a database.  
**Task:** There was necessary to create tables, constraints and procedures.  
**Action:**  I developed all required objects, firstly database and tables, constraints, than stored procedures and inserts.  
**Result:** Finally, a pretty good database was developed, and that was a sign that I could move forward in my development.  

**Situation:** The next step was to develop and create the user interface.  
Task: I had to use either WPF or WindowsForms technology to build the UI.  
**Action:** I chose the WPF, because it is modern and more suitable for the functionality I needed.  
**Result:** So I built the UI. That was exactly the way I imagine the one of most convenient and user-friendly interfaces the gym administrator could work with.    

**Situation:** Than I had to develop the back-end.  
**Task:** There was a need to take a data from my database and write or modify some rows in it in the most efficient way.  
**Action:** So to achieve it I used pattern repository, that used entities (the object-oriented models of the tables from database) to make the program "speek" with the database in the most efficient way.  
**Result:** As a result, I got three assemblies: UI, Repositories and Entities, and each of them had its own responsibilities during program runtime.  

**Situation:** At the end of the development I faced some problems.  
**Task:** The problems was about proper immediate refreshment of all UI elements connected to objects, which I modified in database.   
**Action:** I cope with this problem by creating the refresh-methods with set of needed commands for each table, and using them every time, the connected with certain table data is changed.  
**Result:** So after implementation of that method everything worked stable.