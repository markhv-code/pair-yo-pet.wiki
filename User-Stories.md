# User Stories

- [Authorization](https://github.com/markhv-code/pair-yo-pet/wiki/User-Stories#authorization)
- [Sign Up](https://github.com/markhv-code/pair-yo-pet/wiki/User-Stories#sign-up)
- [Nav Bar](https://github.com/markhv-code/pair-yo-pet/wiki/User-Stories#nav-bar)
- [Browse All Pets](https://github.com/markhv-code/pair-yo-pet/wiki/User-Stories#browse-all-pets)
- [View Specific Pet](https://github.com/markhv-code/pair-yo-pet/wiki/User-Stories#view-specific-pet)
- [Create a Pet](https://github.com/markhv-code/pair-yo-pet/wiki/User-Stories#create-a-pet)
- [Messaging](https://github.com/markhv-code/pair-yo-pet/wiki/User-Stories#messaging)

# User Story Stretch Goals

- [BestFriends](https://github.com/markhv-code/pair-yo-pet/wiki/User-Stories#BestFriends)


## Authorization

As an unauthorized user, I want to be able to login to the website via a form, so that I can access my private information.

### Questions

- How will a user login?
  - User will login via email or username and password
- What routes should we use for login?
  - POST: log in user
  - DELETE: log out user
  - GET: restore session user
- Where should the user be redirected after login?
  - Splash Page 
- What will be different on the home view for the logged in user vs not logged in?
  - Navbar will give user access to view user stats
- What happens if the user doesn't exist/enters bad credentials?
  - Display the message "Invalid credentials. Please try again."
- How will we protect from cross-site request forgery?
  - We will use the `csurf` package
- Will we allow OAuth authentication via a third party?
  - Not yet -- maybe in a future story
- Should this story include allowing a user to reset their password?
  - Not yet -- maybe in a future story

### Acceptance Criteria

**Given** that I'm a logged-out user and

1. **When** I'm on the `/` route and click "Log In"
   - **Then** there will be a login form with an email or username and password field and a "Log In" button to submit the form.
2. **When** I try to fill out the form with an invalid email and password combination and the "Login" button
   - **Then** at the bottom of the form, I will see a message "Invalid credentials. Please try again."
3. **When** I try to fill out the form with a valid email and password and press the "Log In" button
   - **Then** I will be rerouted to my personal profile stats
4. **When** I try to click "get started"
   - **Then** I will be redirected to a dashboard with all posts 
5. **When** I try to click "connect"
   - **Then** I will be redirected to logIn or SignUp 

**Given** that I am a logged-in user

1. **When** I refresh a page
   - **Then** I will still be logged in and stay on that page

## _Sign Up_

As an **unauthorized user**, I want to **be able to sign up for the website via a signup form**, so that I can **access my personal stats**.

### Questions

- Will the user enter a username and an email address to signup?
  - User will enter a username and email address to signup.
- Will we confirm their password during signup?
  - User will confirm the password through a confirm password field.
- What route should we use for signup?
  - The form will use a method of `POST` with an action of `/api/user`
- Where should the user be redirected after signup?
  - Profile/Stats Page
- What happens if the user with the username or email already exists?
  - Display error
- What happens if the user enters the wrong password confirmation?
  - Display error
- How will we protect from cross-site request forgery?
  - We will use the `csurf` package
- How will we protect from cross-site request forgery?
  - We will use the `csurf` package
- Will any extra information be requested?
  - We will request user location (city and state)


### Acceptance Criteria

**Given** that I'm a logged-out user and

1. **When** I'm on the `/` route and click "Sign Up"
   - **Then** there will be a sign-up form with an email or username and password field and a "Sign-Up" button
2. **When** I try to fill out the form with any invalid or non-unique information
   - **Then** at the bottom of the form, I will see corresponding errors.
3. **When** I try to fill out the form with a valid username, email and password and press the "Sign-Up" button
   - **Then** I will be redirected to my profile page, the modal login form will disappear, and the nav bar will update.

## _Nav Bar_

As a **logged-in or logged-out user**, I want to **see a Nav Bar** at the top of the page, so I can **navigate between pages and logout**.

### Questions

- What will the nav bar allow the user to do?
  - Navigate between pages and logout
- What links will there be in the nav bar?
  - Logged in:
    - Search, Messages, Create Party, Profile
  - Logged out:
    - Search, Messages, Create Party
- What will be displayed on the user profile dropdown?
  - Username, email, messages, notifications, logout
- How will the nav bar allow a user to logout?
  - There will be an option to logout on the profile dropdown
- When a user clicks the logout button, what page will they be redirected to?
  - Splash Page

### Acceptance Criteria

**Given** that I am a **logged-in user**

1. **When** I click logout
   - **Then** the navbar will be updated, and I will be redirected to the Splash Page
2. **When** I click on "Search"
   - **Then** I will be redirected via the href on the anchor tag to `/search`.
3. **When** I click on "Profile" 
   - **Then** I will be redirected via the href on the anchor tag to `/users/:UserId(\\d+)`
4. **When** I click on "Messages" in the profile dropdown
   - **Then** I will be redirected via the href on the anchor tag to `/messages` where the id is the current user
   - I will see a list of the people I have messaged 
5. **When** I click on a users name in the list of people messaged
   - **Then** I will be directed to `/messages/:UserId(\\d+)` where userId is the other user I am messaging.

## _Search_

As a **logged in or logged out user** I want to **see a list of all the current site users and any topic related to a given question**

### Questions

- How many users will be visible on screen at a time?
  - All users will be listed by time username was created
- How will users narrow down the search criteria?
  - filter search to people in their area
- What information will users be able to see on users list?
  - that users current username 
- What route is used to view users?
  - A `GET` request to `/api/users`

### Acceptance Criteria

**Given** that I am a **logged-in or logged out user**

1. **When** I use the option to view users
   - **Then** a list of all users shows up ordered by creation date until you add a filter near me.
2. **When** I click on a specific user
   - **Then** I will be redirected to a create connection page

## _Create a Question_

As a **registered user or non-registered user**, I want to **post a question**, so that I and others can **view and answer that question**.

### Questions

- What route will be used to get to the "Question" form?
  - User will be directed to a "Create a Question" form via the `/questions/new` route
  - The form will use a method of `POST` with an action of `/api/questions`
- What fields will be shown on the form?
  - question input field 
  - hashtag input field 
- What happens when a user enters invalid credentials?
  - Display errors
- Where will we redirect a user after creating a question?
  -
- What happens if a pet already exists with the same name?
  - pets can have the same name
- How will we protect from cross-site request forgery?
  - We will use the `csurf` package

### Acceptance Criteria

**Given** that I am a **logged-in user**

1. **When** I fill in the pet profile form with valid information
   - **Then** the new pet appears listed
2. - **When** I add invalid or missing information to the form and attempt to submit
   - **Then** the form validations fail and return me to the form with an error message.

## _Messaging_

As a **logged-in-user** I want to be able to **message** another user, so that I can **coordinate playdates with other pets**.

### Questions

* Who can a user message?
  * Any other user by clicking on the "send message" button on the users profile 
* How would the user see messages they have already sent/received
  * Via the profile dropdown menu

### Acceptance Criteria

**Given** I am a user that’s signed in.
  1. **When** I message another user. 
      * **Then** that message will appear in the other users messages.



# User Stories Stretch Goals
## _BestFriends_

As a **logged-in-user** I want to be able to **BestFriend** a pet, so that I can keep a record of my pets **BestFriends** 
### Questions

* How would the page let the user know a pet has a “BestFriend”?
  * Detail view can contain a list of best friends  
* How would the app update the database with the new friendship?
  * We will use flask to create a new entry in our bestfriends table 

### Acceptance Criteria

**Given** I am a user that’s signed in.
  1. **When** I click **add as BestFriend** 
      * **Then** a drop down option will appear for which of my pets will have the selected pet as a best friend. 
