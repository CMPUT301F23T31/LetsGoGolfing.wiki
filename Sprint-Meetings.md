# Project Meetings

## 2023-10-25
**Attending Members:**  
- Levi Thomas  
- Ky Nguyen  
- Lubomyr Soroka  
- Jordan Isaac  
- Jaden Mailman  
- Vedant Talati  

**Assigned User Stories:**  
- **Levi Thomas:** US 02.01.01, US 02.01.02, US 02.01.03, US 02.01.04  
- **Ky Nguyen:** US 03.01.01, US 03.01.02, US 03.01.03  
- **Lubomyr Soroka:** US 02.02.01, US 02.02.02, US 02.02.03  
- **Jordan Isaac:** US 01.01.01, US 01.01.02, US 01.01.03, US 01.01.04, US 01.01.05  
- **Jaden Mailman:** Making XML design for each fragment  
- **Vedant Talati:** US 06.01.01, US 06.01.02, US 06.01.03  

**Additional Notes:**  
We decided to use the bottom navigation template.

**Review:**  
- **Levi:** Created ListView and ItemAdapter and integrated with HomeViewModel  
- **Ky:** Finished Tags Model  
- **Jordan:** Implemented Add Item and Edit Item backend, UI for Add Item and View Item Details  
- **Lubomyr:** Started on backend for Total Estimated Value  
- **Jaden:** Completed rough drafts of all XML pages in UI mocks  
- **Vedant:** Completed User Profile backend, Integrated User Profile with Firebase  

---

## 2023-11-01
**Attending Members:**  
- Levi Thomas  
- Ky Nguyen  
- Lubomyr Soroka  
- Jordan Isaac  
- Jaden Mailman  
- Vedant Talati  

**Assigned User Stories:**  
- **Levi Thomas:** US 02.01.01 Integrate Firebase with Item List  
- **Ky Nguyen:** US 03.01.01 Create add tags and define tags UI  
- **Lubomyr Soroka:** US 02.02.01 link frontend and backend for total estimate value  
- **Jordan Isaac:** US 01.03.01 Link add and edit item backend with frontend, US 01.04.01 Implement Delete Item Backend  
- **Jaden Mailman:** Finish XML for pages that will be seen during demo  
- **Vedant Talati:** US 06.01.01 Create and link frontend to user profile backend, Helped Jordan with list item management

**Additional Notes:**  
The MVVM architecture is very difficult for us to work with and everyone is on a different level of understanding. We are going to keep with it for now but it will likely cause issues in the future.

---

## 2023-11-08 Review
**Levi:** Integrated View Item list with firebase and Jaden's UI  
**Ky:** Got stuck creating Tags UI and navigation under MVVM  
**Lubomyr:** Unable to create UI elements for Total Estimated Value under MVVM  
**Jordan:** Got stuck with Navigation between delete, add, edit and view items under MVVM  
**Jaden:** Unable to manage navigation map between XML files. Needs more research  
**Vedant:** Cannot figure out navigation between User Profile and Home page. Or passing information between ViewModels under MVVM

---

## 2023-11-08 Planning
**Attending Members:**  
- Levi Thomas  
- Ky Nguyen  
- Lubomyr Soroka  
- Jordan Isaac  
- Jaden Mailman  
- Vedant Talati  

**Important Note:**  
We are unable to continue with using MVVM. Nobody is experienced enough to communicate about it and progress is grinding to a halt. We are starting from the Basic Views Template on another branch and will be migrating what is salvageable from the MVVM branches into Basic Views. The majority of our commits and branches will be opened and closed in the next three days. We have decided to move US 02.04.01 and US 04.01.01 from Half-way Checkpoint to Final Checkpoint Milestone with permission from TA. To the TA's that are marking this, we apologize for the chaos that will follow.

**Assigned User Stories:**  
- **Levi:** View and Edit Item Details  
- **Jordan:** Migrate Features from MVVM  
- **Jaden:** Fix and Implement UI functionality for Selecting and deleting items  
- **Ky:** Update UI Mockups, Write Tests and Documentation for new Non-MVVM functionality.  
- **Lubomyr:** Create UML for Non-MVVM, Create Sub-issues  
- **Vedant:** Implement Tags and User Profile for Non-MVVM Functionality.

---

## 2023-11-23
**Attending Members:**  
- Levi Thomas  
- Ky Nguyen  
- Lubomyr Soroka  
- Jordan Isaac  
- Jaden Mailman  
- Vedant Talati  

**Assigned User Stories:**  
- **Levi:** Refactor ViewDetails, Refactor MainActivity, Month Date Glitch, US 01.02.05, US 01.03.05, US 02.04.01, US 02.05.01
- **Jordan:** Refactor ManageTagsActivity, Refactor MainActivity, US 03.05.01, US 03.04.01, US 02.07.01, US 02.06.01
- **Jaden:** US 04.01.01, US 04.03.01, US 05.01.01, US 05.02.01
- **Ky:** US 04.01.01, US 04.03.01, US 05.02.01, US 05.01.01
- **Vedant:** Refactor MainActivity, Refactor AddItemActivity, US 03.05.01, US 03.04.01, US 02.07.01, US 02.06.01, US 02.05.01, US 02.04.01
- **Lubomyr:** US 03.03.01, Testing Issues

**Notes:**
All User Stories have been assigned. Right now the main concern is refactoring and fixing the code base, if you search the tag "code base" in our issues, you'll see the four we need to be working on. For now they have been assigned to Jordy, Levi, and Vedant, but anyone can take a look at them and feel free to offer suggestions for fixes. Once refactoring is done we will merge whatever we've done onto main and then go on from there. With that said, you can definitely start your own branch off main whenever you want, don't need to wait for the refactoring.

Important things to remember: 
- Branch off of main before you do your work
- Assign branches to user stories as you go, super important since it got messy last time.
- Internal deadline Nov 29th (Wednesday)

## 2023-11-30
**Attending Members:**  
- Levi Thomas  
- Ky Nguyen  
- Lubomyr Soroka  
- Jordan Isaac  
- Jaden Mailman  
- Vedant Talati  

**Notes:** Almost every feature is implemented. We are now going to start refactoring, writing more tests, writing javadocs and updating the wiki. We will be wiping the database and hopefully that doesnt break things.