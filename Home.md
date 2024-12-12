# Final Release Report: WealthWiz
**By Joe Fantasia, Finbar McCarron, John Djourp and Nick Spencer**
## 1. Final Artifact Links:
### 1.1: Final Abstract:
WealthWiz is a mobile application that helps users learn about personal finance through 
a gamified user experience that aims to “sneak in learning”. Through fun puzzles, daily 
streaks, an item store, mini games and more, WealthWiz makes learning about personal finance 
feel like a game rather than a chore. Modeled after apps like Duolingo and Brilliant, WealthWiz 
targets a younger and broader user base than traditional financial education methods by 
teaching through fun and interactive methods catered to deliver an enjoyable & effective 
learning experience.
### [1.2: Final Poster](https://github.com/CSC4790-Fall2024-Org/final-presentation-2024/blob/main/poster/WealthWizPoster.JPG)
### [1.3: Lightning Talk:](https://github.com/CSC4790-Fall2024-Org/final-presentation-2024/blob/main/lightning-talk/WealthWiz%20Lightning%20Talk.pptx)
### [1.4: Project Management:](https://github.com/orgs/CSC4790-Fall2024-Org/projects/10/views/1)
### [1.5: Final Demo Video:](https://villanova-my.sharepoint.com/:f:/r/personal/fmccarro_villanova_edu/Documents/WealthWiz%20Final%20Demo%20Video?csf=1&web=1&e=OLgOpr)

## 2. Requirements
### 2.1: Key User Stories:

| User Story | Status |
| ------------- | ------------- |
| As a user, I want fun/interactive gamified courses, so that I stay engaged with the app  | Met *Shallow Trench |
| As a user, I want to create an account by signing up with my email, so that I can track my progress and return to it anytime | Met *Shallow Trench |
| As a user, I want to see/keep track of my learning streak, so that I am encouraged to use the app regularly | Met |
| As a user, I want access to a glossary of financial terms, so that I can look up unfamiliar words during lessons | Deferred |
| As a user, I want lessons that teach more complex financial lessons, so that those who are familiar with finance basics can still improve their financial literacy | Deferred |

### [2.2: Requirements Analysis Artifact:](https://github.com/CSC4790-Fall2024-Org/WealthWiz---release-2/wiki/Assessment-of-Stakeholders)
Links to our "Assessment of Stakeholders" Artifact from Release 1

## 3. Scope Adjustments
Throughout our project, we had a few major scope adjustments that we made. Relatively quickly into development, we realized that our original plan of developing multiple financial courses was not realistic in a semester, so we decided to focus on one course. While we wanted to provide our users with a range of topics they could learn from, we realized that achieving that would be unrealistic in our time frame. Another scope adjustment that we made was with the target market of WealthWiz. When we first developed our vision for the app, we wanted it to be targeted for college and high school students, but around the time of release 2 changed that to simply a younger and non-finance focused market. We did not want to make someone too specific, so we had different development priorities in mind. Finally, we originally planned for 3 learning modules in our course, but realized we could develop more, so we created more content for our first course than originally intended. 


## [4: Risks](https://github.com/CSC4790-Fall2024-Org/WealthWiz---release-2/wiki/Risk-Identification-and-Mitigation-Plan)

## 5. Design
### 5.1: Design Narrative
WealthWiz begins by prompting the user to either log in or register for an account. After going through one more page for each option, the data imputed by the user gets sent to the Firebase authentication service backend to provide authentication services to the user-imputed data. This interaction is either a authentication check (for the log-in), or a new data entry in the authentication and Firestone database. That information is then sent back to the application, either denying or permitting entry into the further pages. The user is then taken to a home screen, where they can either click into the item shop & friend look-up screens, or click into our first course. When the user clicks into the first course, they are taken to a course home page with the ability to complete one module. Each time the home page or any module page is loaded, there is a data sent to and from our Firestore database of how much progress that particular user/account has made on that specific course. The user can navigate between their available modules, course home page, account homepage, and subsequent general pages as they please. 



### 5.2: Design Diagram
<img src="https://github.com/user-attachments/assets/d5815066-e938-470d-8ed6-e3f3e178a04c"/>



## 6. Implementation
### [6.1: Development Environment](https://github.com/CSC4790-Fall2024-Org/WealthWiz---release-2/wiki/Tech-Stack)
### 6.2: Implementation Challenges
Issue #1: Git Merges.
Arguably the biggest implementation issues we faced was merging our progress in GitHub. These issues arose for two main reasons: miscommunication and poor planning. In terms of miscommunication, one situation occurred where there were uncommitted changes to the "dev" environment, and a teammate had began developing in "dev" before the recent changes were pushed. This created a misalignment in progress, and several merge conflicts. In terms of poor planning, there were a few moments where two people would be developing the same screen in the project, and this would also create more merge conflicts. These issues were later mitigated by being more diligent about pushes, strengthening communication, and delegating tasks more effectively. 

Issue #2: Figma->Locofy->React.
From a technical standpoint, one of the biggest implementation issues was converting Figma designs to workable code. Locofy saved us a lot of time by speeding up the design process and generating helpful UI templates. However, there were a lot of issues in how the graphics would be positioned and displayed on the actual screen of the mobile device. To fix these issues, we ended up having to restructure a large portion of our UI, and follow better design processes in Figma so that the code would translate more seamlessly from Figma to JavaScript/CSS that would be usable in our React project.

Issue #3: Firebase technicalities.
In terms of Firebase implementation in our code, one major issue we faced was differentiating level progress as an immutable value from "coins" as a dispensable value. The "progress" value in Firebase would increment based on how many questions were correct per module. This variable would be used as a condition for allowing the the user to continue when completing a module and "unlocking" levels on the road map. Initially this was also used to determine how many coins a user would have since a user would get 100 coins per questions. The issue with this approach is that, when the user spends coins in the item shop, it would deduct from their level-completion progress. Therefore, we needed to create a completely separate Firebase variable named "coins" that would be incremented separately.

### 6.3: Code Samples
Here are two code snippets to demonstrate the implementation of "coins" and "progress" with Firebase

```
const updateUserProgress = async (progress, coinsEarned = 0) => {
    const user = auth.currentUser;
    if (user) {
      const userDocRef = doc(db, "users", user.uid);

      try {
        const newCoins = coins + coinsEarned; //create a constant newCoins and set it to coins and increment it by coinsEarned
        setCoins(newCoins);

        await setDoc(
          userDocRef,
          { progress: { module2: progress }, coins: newCoins }, //update coins value in firebase dynamically
          { merge: true }
        );
      } catch (error) {
        console.error("Error updating progress:", error);
      }
    }
  };
```
```
  const updateCorrectCount = (isCorrect, setIsCorrect) => {
    if (!isCorrect || isCorrect === null) {
      setIsCorrect(true);
      const newCorrect = correct + 1;
      setCorrect(newCorrect);
      const coinsEarned = 1 //creating a constant for how many coins is earned when a question is correct
      updateUserProgress(newCorrect, coinsEarned); //adding a coinsEarned parameter
    }
  };
```

### 6.4: User Interface
<img src="https://github.com/user-attachments/assets/aded2cda-e6ad-45fe-bab5-9f9b7a973af6" width="250" height="540"/>
<img src="https://github.com/user-attachments/assets/4dc4e938-49d9-474e-8901-4edfd1738383" width="250" height="540"/>
<img src="https://github.com/user-attachments/assets/b616f428-1850-4803-8b69-56f1e658462e" width="250" height="540"/>
<img src="https://github.com/user-attachments/assets/d4ec033c-e688-4043-973e-4c885d5bcb4f" width="250" height="540"/>
<img src="https://github.com/user-attachments/assets/772d1e20-449d-41ba-b2fa-6243752525ca" width="250" height="540"/>
<img src="https://github.com/user-attachments/assets/2ccb8007-a526-457c-95c1-e161c9e63e9b" width="250" height="540"/>

## 7. Testing
### [7.1: Test Scenarios](https://github.com/CSC4790-Fall2024-Org/WealthWiz---release-2/wiki/Release-3-%E2%80%90-Test-Scenario's)
### [7.2: Alpha Test Results](https://github.com/CSC4790-Fall2024-Org/WealthWiz---release-2/wiki/Release-3-%E2%80%90-Alpha-Test-Results)
### 7.3: Known Issues
No known Bugs.

## 8. Future Plans for the Project
Looking to the future, we would love to continue WealthWiz. While we know we have a very long day to go before a potential release, we truly believe in the mission of our app and think it could help many people become more financially literate. While we all have busy schedules and a lot going on this year and beyond, we have discussed continuing to develop another app and eventually try to translate the app into a releasable medium.

## 9. Project Retrospective
**A. Reflection**
* One thing that went well was the amount of progress that we were able to make this semester, especially the second half. We completed many tasks that at first seemed too ambitious. 
* One thing that could be improved was the pace of our work flow. Often times we would spend way more time on the project in the days leading up to the realize than during the other sprints in the semester. This caused some things to be rushed, so we could have improved the consistency with our work and not procrastinate as much.
* Some of the lessons that we learned are: the importance of planning ahead, creating a blueprint and plan of the project before development (seen in our course/module planning and Figma UI design

**B. Curriculum**
* We found that many of the topics in 2053 were especially useful, as the class taught us how to create an Expo go project, code in VS Code, and develop our UI and CSS/JavaScript in the react native framework. The concepts of Agile development, importance of planning, and delegation from 4700 really helped us create our app and accomplish our goals.
* Some additional topics that may be helpful to include in some of the earlier software development courses is more information on the backend aspect of application development. We all found that we struggled with this because we felt like we did not learn how to link a project to the backend like we did for front-end development. I think learning those skills in SWE or platform could be very benificial

**C. Advice**
* Our advice to the next group of students is to pick a topic/problem that you relate to and are personably be motivated to solve. We found success on our project because we all related to the mission of our app and were passionate about the subject matter. This allowed us to make great progress on our development and have an enjoyable development process. It also allowed us to generate new ideas that simply came about due to our related experiences and passion for the area!