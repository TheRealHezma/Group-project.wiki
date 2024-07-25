### **TaskWave is an easy to use and feature-rich kanban board style system. It allows teams to collaborate and track tasks, projects and progress all in one place.**

# Signup
### **As an unauthorized user, I want to be able to signup to use the app via a modal that allows me to create a username and password to login**
### _Questions_
* How will an unregistered and unauthorized user be able to become an authorized user?
    * An unregistered and unauthorized user will be able to sign up for the website via a sign-up form modal.
* What information will the user provide to sign up?
     * The user will provide an email address, first name, last name, and preferred password on a clearly laid-out form.
* What happens if the user provides invalid data?
     * If the user provides invalid data, the form will display error messages for each invalid field and repopulate with the valid data. This allows the user to easily correct the errors and continue the signup process.
# Login
### **As an unauthenticated user, I want to be able to login to the website via a form, so that I can access my account and boards.**
### _Questions_
* Will the user enter a username or an email to login?
    * Users will log in using an email or username and password combination.
* What routes should an unauthorized user use for login?
    * Unauthorized users will use the /login route to access the login page.
* Where should the user be redirected after login?
    * Upon successful login, users will be redirected to the /homepage.
* What happens if the user doesn't exist yet?
    * Display the message Invalid Login please try again or signup if you haven't registered.
* What happens if the User enters the wrong password?
    * If a user enters an incorrect password, the system will indicate that the validation failed and repopulate the form with the previously entered valid entries.
* Should this story include allowing a user to reset their password?
    * Not yet -- maybe in a future story.
### _Acceptance Criteria_
1. If I am a user not signed up
    * I will only have visibility of the homepage
    * I will see a prompt to signup or login and a button with a demo account
2. If I am a user who is signed up
     * I will be able to login from the homepage
# Demo User
### **As a first-time user who just wants to try out TaskWave, I want to be able to login as a demo user with a single button click on the login and signup form, so that I can explore the site features without having to signup.**
### _Questions_
* Will the user be able to create a board?
    * Yes, in order to demonstrate the features this is necessary.
* Will the user be able to create lists?
     * Yes, the user will be able to create lists for demo purposes.
* Will the user be able to create cards on lists?
     * Yes, the user will be able to create cards on lists for demo purposes.
* Will the user be able to invite other members to the board?
    * Since it is a Demo user, no.
* What routes should we use for the Demo user?
    * The Demo user will have access to the “/“ homepage.
    * The Demo user will have access to a Demo “/users/demo” profile page.
* Will the user be able to view other boards?
   * No, the Demo user will not be able to view other boards.
* Will the user be able to create lists?
    * Yes, demo user will be able to create cards on the demo boards.
* Will the user be able to comment on boards?
    * Only on the board they created or that exist on the demo account.
* Will the user be able to create cards?
    * Yes, demo user will be able to create cards on the demo boards.

# Boards
## Create Board
### **As an authorized user, I want to be able to create a new board so that I can organize my project or workflow.**
### _Questions_
* Will a user be able to create a new board?
     * Yes, any authorized user can create a new board.
* Will a user be able to view any board they created?
    * Yes, a user, when logged in, will be able to view any boards they have created.
### _Acceptance Criteria_
1. If I am a user that is signed-in
    * When I am at the "users/username" route
    * I should see either:
         * A header, background and a "Create Your First Board" button if I have zero boards
         * A list of boards I have created and/or are a member of
2. When I click "Create Your First Board"
    * I will be shown a form to create a board
    * When I create and save the board it will be visible in my profile page
    * When I click on the board it will open and display on the page
3. When I refresh the page
     * Then I should still be logged in
## Update/Delete Board
**As a board owner, I want to be able to edit and delete a board I created.**
### _Questions_
* Will a board owner be able to edit a board they created?
    * Yes a board owner can edit a board they created.
* Will a board owner be able to delete a board they created?
     * Yes a board owner can delete a board they created.
### _Acceptance Criteria_
1. Given that I am a logged-in user and the board owner/creator
    * When I update a board I will be shown a form to make changes and save
    * When I save it, my changes will be visible
    * When I delete a board
    * I will be prompted a second time before deletion
    * After I click confirm
    * The board and all of its content will be deleted
## Add members to board and grant permissions
### **As an authorized user and creator of a board, I want to be able to add team members so that they can access the board.**
### _Questions_
* Will a user be able to add team members that are signed up to their board as collaborators?
    * Yes, a board owner will be able to add team members to their board using the username of signed up users.
* Will a board owner be able to add team members that haven't signed up yet to their board as collaborators?
    * No, a board owner will not be able to add team members unless they have signed up for an account first.
### _Acceptance Criteria_
1. As a logged-in user and board owner/creator
    * When I add a member to my board by registered username
    * The user will be listed as a member and they will have access to the board and its content
### **As an authorized user and creator of a board, I want to be able to control the permissions of other team members so that I can delegate some of my authority.**
### _Questions_
* Will a board creator be able to grant and revoke permissions of other team members of a board?
    * Yes, a board creator will be able to grant and revoke permissions.
### _Acceptance Criteria_
1. As a logged-in user
    * When the board owner/creator assigns members to cards, they will have editing permissions on that card
## User Access to Boards
### **As an authorized user and member of a board, I want to be able to access and view the board so that I can be in the loop on task assignments and progress.**
### _Questions_
* Will an authorized user be able to access and view a board and its content when logged in?
    * Yes, an authorized user who is given access by the board owner will be able to access and view a board and its content when logged in.
* Will an authorized user be able to edit or delete a board?
    * No, only the board creator can edit or delete a board.
### _Acceptance Criteria_
1. If I am a user who is not signed up
    * I will not be able to view any boards nor their content
2. If I am a user that is not a member of a board or the creator of a board
    * I will not be able to view the board nor its content
3. If I am a logged-in user
    * I will be able to view any board that I created or that I am a member of in addition to its content
# Lists
## Create a List
### **As an authorized user and creator of a board, I want to be able to create custom lists on my board so that I can monitor and control work flow.**
### _Questions_
* Will a board creator be able to create lists to be named and arranged as they want?
    * Yes, a board creator will be able to create lists within a board they created as well as name and organize them as they want.
* Will a user be able to create lists to be named and arranged as they want?
    * A user will be able to create lists only if they are given permission by the board creator.
### _Acceptance Criteria_
1. If I am not a registered user, not logged in or not the creator of the board
    * I will not be able to create new lists
2. If I am logged in and the board owner/creator
    * I will be able to create new lists on the board
## View Lists
### **As an authorized user I want to be able to view the lists within a board where I am a member so that I can understand the work flow and see what the progress is.**
### _Questions_
* Will an authorized user be able to view the lists within a board that they are a member of?
    * Yes, an authorized user can see the lists on any board that they have been added to.
### _Acceptance Criteria_
1. If I am not a registered user, not logged in or not a member of the board
    * I will not be able to view lists
2. If I am logged in and the board owner/creator or a member
    * I will be able to view lists on the board
## Edit and Delete Lists
### **As an authorized user and creator of a board, I want to be able to edit or delete lists on a board that I created.**
### _Questions_
* Will a creator of a board be able to edit or delete lists on a board they created?
    * Yes, a creator of a board will be able to edit or delete lists on a board they created.
* Will any member be able to delete a list?
   * No, only the owner can delete a board.
### _Acceptance Criteria_
1. If I am not registered, logged-in and the board creator/owner
    * I will not be able to edit or delete lists
2. If I am logged-in and the board creator/owner
    * When I edit a list
    * My edits will be visible when saved
    * When I delete a list
    * I will be prompted to remove any cards first
    * I will be prompted to confirm the deletion
    * Upon confirming, the list will no longer be visible on the board
# Cards
## View Card and Details
### **As a user, I want to be able to view all cards on a board/list so that I can understand the workflow and collaborate with the team.**
### _Questions_
* Will an authorized user be able to view all cards on a board they are added to?
    * Yes, a logged in user who is added to a board will be able to view all cards on the board.
* Will an authorized user be able to view comments and card details?
    * Yes, as a logged in user and member of the board the user will be able to click on a card and be redirected to the info modal/view of the specific card so I can see the comments and details on the card.
### _Acceptance Criteria_
1. As a logged-in user and a member or creator/owner of a board
     * I will be able to view all cards on a board
     * I will be able to click on a card and see the expanded view/content of the board including comments
## Create a Card
### **As a user, I want to be able to create a card on an associated board/list. After creating card, I should be redirect to board page so I can see all of the cards associated to the board/list. **
### _Questions_
* Will a logged in user be able to create a card on a board/list where they are a member?
   * Yes, logged in users can create cards on a board/list where they are a member.
### _Acceptance Criteria_
1. If I am not registered, logged-in and the board creator/owner or a member
    * I will not be able to edit or delete lists
2. If I am logged-in and the board creator/owner or a member of the board
    * When I create a card
    * I will be the card owner/creator and have full permissions on the card
    * The card and its content will be visible on the board to me and all members
3. If I am logged-in and added to the card by the owner
    * I will be able to add, modify or delete content on the board
    * I will not be able to delete the card
## Edit and Delete Card
### **As a user, I should be able to edit or delete a card so it is removed from a board/list and no longer shows up for any users.**
### _Questions_
* Will a logged in user be able to update a card on a board where they are a member?
   * Only if the user is the board owner or has the appropriate permissions.
### _Acceptance Criteria_
1. As a logged-in user and the creator/owner of the card
    * When I update or delete a card
    * The changes will be reflected or if deleted, the card and its content will be removed
# Comments
## View Comments
### **As a user, I want to be able to view all comments on a card.**
### _Questions_
* Will users be able to see/read all comments within a board.
   * Yes, if the user is a member of the board and logged in, they will be able to see all comments.
## Create a Comment
**As a user, I want to be able to create comments on a card if logged-in. **
* Will users be able to create comments?
   * Yes, users will be able to create comments on a board where they are a member.
### _Acceptance Criteria_
1. As a logged-in user and the creator/owner or member of the board
    * I will be able to create comments in any card on the board
## Edit and Delete Comments
### **As a user, I want to be able to update or delete a comment. **
### _Questions_
* Will a user be able to edit or delete a comment?
   * Yes, if the user is the owner of a comment, they will be able to edit or delete it.
### _Acceptance Criteria_
1. As a logged-in user and the creator/owner of the comment
    * When I edit or delete the comment
    * My changes will be visible or if deleted, the comment will be removed
# Card Tasks
## View Tasks
### **As a user, I want to be able to view all tasks on a card.**
### _Questions_
* Will a user be able to view all tasks on a card?
   * Yes, a user can view all tasks.
## Create a Task
### **As a user, I want to be able to create tasks on a card.**
### _Questions_
* Will a user be able to create tasks on a card?
   * Yes, if the user is the board owner, card owner or assigned to the card they can create tasks on a card.
### _Acceptance Criteria_
1. As a logged-in user and board creator/owner or card member
    * When I create new tasks on a card
    * The task will be added and visible in the task list
## Edit and Delete Tasks
### **As a user, I want to be able to update or delete a task.**
### _Questions_
* Will a user be able to edit or delete tasks on a card?
    * Yes, a user will be able to edit or delete tasks on a card if they are the board owner or card owner.
### _Acceptance Criteria_
1. As a logged-in user and board creator/owner or member of the card
    * When I edit or delete tasks
    * My changes will be visible or if deleted, the task will be removed


