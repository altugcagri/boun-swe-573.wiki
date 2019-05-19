# Requirements

## Definitions

* **Visitor**: A person who enters to site.
* **User**: A user who has account on the system.
* **Topic**: A general category of a discussion created by a user for others to explore
* **Glossary**: Collection of distinctive explanations of Topics
* **Content**: A Specific category of a discussion created by a user under a Topic for others to explore
* **Learning-Path**: A consecutive collection of Contents and Questions within the Topic Created by the User
* **Question**: Related with specific Content and created by users as a step of a Learning-Path for others to explore

## Requirements

### 1. Non-functional Requirements

1.1. Back-end shall use the following database system: PostgreSQL

1.2. Back-end shall be written in Java 

1.3 Developed application should be deployed to web

1.4 System language shall be English

1.5 System shall have continuous integration / continuous development implementation through CircleCI

1.6 Static Code analysis shall be done through Sonar Cloud

1.7 As an acceptance criteria there should not be security Bugs on Sonar Cloud.

1.8 As an acceptance criteria there should be 80 percent of code coverage on Back-end codes.

1.9 System development shall be followed via Github

### 2. Functional Requirements

#### 2.1. User Authentication Requirements

2.1.1. **Visitors** should be able to see nothing but header and descriptions of the random **topics** on home page.

2.1.2. **Users** shall be required to login in order to use the platform

2.1.3. There should not be more than one **User** account for an email address.

2.1.4. **Users** should be able to login the system with email and password.

#### 2.2. Entity Requirements

2.2.1. **Glossary** should have topics which can be explored by all users.

2.2.2. **Topics** should have title, description and labels.

2.2.3. **Topics** should have **Learning-Path** which is not a real object.

2.2.4. **Learning Paths** should have a **Contents**.

2.2.5. **Contents** should have title, description and/or **Questions**.

2.2.6. **Questions** should have options as **Choices**.

2.2.7. **Questions** should have one correct answer among the **Choices**.

#### 2.3. User Requirements

2.3.1. **Users** should be able to create a **Topic**.

2.3.2. **Users** should be able to edit existing **Topics**.

2.3.3. **Users** should be able to search title and labels from wiki data content by using related APIs and see the results.

2.3.4. **Users** should be able to add labels from search results to the **Topic**.

2.3.5. **Users** should be able to create a Learning-Path related to the **Topic**.

2.3.6. **Users** should be able to edit and delete an existing **Learning-Path**.

2.3.7. **Users** should be able to add a **Content** to the **Learning-Path**.

2.3.8. **Users** should be able to edit and delete the existing **Content** 

2.3.9. **Users** should be able to add a **Question** to the **Content**.

2.3.10. **Users** should be able to edit and delete the existing **Question**.

2.3.11. **Users** should be able to add choices including n options to the existing **Question**.

2.3.12. **Users** should be able to edit and delete choices.

2.3.13. **Users** should be able to save **Topics** and related **Contents** for future edits.

2.3.14. **Users** should be able to edit the saved **Topics** and related **Contents**.

2.3.15. **Users** should able to publish saved **Topics**.
 
2.3.16. **Users** should be able to search keywords from **Topic** titles from **Glossary**.

2.3.17. **Users** should able to see only published **Topics** from the **Glossary**.

2.3.18. **Users** should be able to browse and explore any **Topics** through **Glossaries**.. 

2.3.19. **Users** should be able to enroll only published **Topics** that they are interested in.

2.3.20. **Users** should be able to take-on a **Learning-Path** of any **Topic**.

2.3.21. **Users** should be able to see results of the **Learning-Path** that they took.
