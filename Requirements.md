# Requirements

## Definitions

* **Visitor**: A person who enters to site.
* **User**: A user who has account on the system.
* **Teacher**: A user who has teacher role.
* **Learner**: A user who has learner role.
* **Topic**: A general category of a discussion created by a teacher for learners to explore
* **Glossary**: Collection of distinctive explanations regarding to the elements described within the Topic
* **Learning-Path**: A consecutive collection of Quizzes created by a teacher
* **Quiz**: A collection of questions created by a teacher as a step of a Learning-Path

## Requirements

* **Visitors** should be able to see nothing but header and descriptions of the random **topics** on home page.
* **Visitors**should be able to create a new user account as **teacher** or **learner**.
* There should not be more than one **user** account for an email address.
* **Users** should be able to login the system with email and password.
* **Users** should be required to login in order to add, see, edit the contents and take **quizzes** according to their account type.
* **Teachers** should be able to create a **Topic**.
* **Topics** should have title, description and labels.
* **Teachers** should be able to edit existing **Topics**.
* **Teachers** should be able to search title and labels from wiki data content by using related APIs and see the results.
* **Teachers** should be able to add content from search results to the **topic**.
* **Teachers** should be able to delete the content from the **topic**. 
* **Teachers** should be able to add a Learning-Path related to the **topic**.
* **Teachers** should be able to edit and delete an existing **Learning-Path**.
* **Teachers** should be able to add a Quiz to the **Learning-Path**.
* **Quizzes** should have success criteria. 
* **Teachers** should be able to edit and delete the **Quiz**.
* **Teachers** should be able to add questions to the **Quiz**
* **Teachers** should be able to edit and delete the **questions**.
* **Teachers** should be able to add answer sheet including n options to the **questions**.
* **Questions** should be able to have more then one correct answer.
* **Teachers** should be able to edit and delete answer sheet.
* **Teachers** should be able to create a **Glossary** regarding the specified keywords and labels.
* **Learners** should be able to search keywords from **topic** titles and labels.
* **Learners** should be able to browse and explore any **topic** through glossaries, labels and search results. 
* **Learners** should be able to follow any **topic** that they are interested in.
* **Learners** should be able to add comments to **topic** that they are interested in.
* **Learners** should be able to take-on a **Learning-Path** of any **topic**.
* **Learners** should be able to see results of the **quizzes** that they took.
* **Learners** should not be able to enter to the next **quiz** without passing the current **quiz**.
* **Learners** should be able to repeat a **quiz** if he/she fails.
* **Learners** should not be able to pass a **quiz** without reaching success criteria of the **quiz**.
* **Teachers** should be able to click on a **Topic** and see the details of a **Topic** such as its short-description and **Glossary**