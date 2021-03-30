# User Stories
## Login

As an unauthorized user, I want to be able to login to the website via a form, so that I can access my private information.

### Questions
- Will the user enter a username or an email address to login?
    - User will login via email and password
- What routes should we use for login?
    - User will login via / route
- Where should the user be redirected after login?
    - User will be redirected to the /homepage
- Will we allow OAuth authentication via a third party?
    - Not yet -- maybe in a future story
- What happens if the user doesn't exist yet?
    - Display the message Invalid Login :( please try again.
- What happens if the user enters the wrong password?
    - Display the message Invalid Login :( please try again.
- Should this story include allowing a user to reset their password?
    - Not yet -- maybe in a future story
- Should logging in use session-based or use token-based authentication?
    - We will use session-based auth for now

### Acceptance Criteria
1. Given that I'm a logged-out user and
    - When I'm on any route
    - Then there will be a login button that will pop up the form with an email and password field and a "Login" button to submit the form.
2. When I try to fill out the form with an invalid email and password combination and press Enter or press the "Login" button
    - Then at the top of the form, I will see a red message Invalid Login :( please try again.
3. When I try to fill out the form with an email that doesn't exist in the system and press Enter or press the "Login" button
    - Then at the top of the form, I will see a red message Invalid Login :( please try again.
4. When I try to fill out the form with a valid email and password and press Enter or press the "Login" button
    - Then I will be redirected to the homepage at the / route.
5. Given that I am a logged-in user
    - When I refresh the homepage at the / route
    - Then I will still be logged in
6. Given that I am a logged-out user
    - When I try to navigate to the homepage at the / route
    - Then I will be redirected to the / route

## Signup

#### As an unauthorized user, I want to be able to sign up for the website via a signup form, so that I can access SineCloud.

### Questions
- Will the user enter a username and an email address to signup?
- Will we confirm their password during signup?
- What routes should we use for signup?
- Where should the user be redirected after signup?
- Will we allow OAuth authentication via a third party?
- What happens if the user with the username or email already exists?
- What happens if the user enters the wrong password confirmation?

### Acceptance Criteria
1.  Given that I'm a user who has not signed up yet and
    - When I'm on the /signup route
    - Then there will be a signup form with an email, username, and password field and a "Sign Up" button to submit the form.
2. When I try to fill out the form with an email or username that already exists with a valid password and press Enter or press the "Sign Up" button
     - Then at the top of the form, I will see a red message User with that email or username already exists.
3. When I try to fill out the form with a password shorter than 6 characters and press Enter or press the "Sign Up" button
     - Then at the top of the form, I will see a red message Password must be at least 6 characters long.
4. When I try to fill out the form with a valid email, username, and password and press Enter or press the "Sign Up" button
    - Then I will be redirected to the homepage at the / route.
5. Given that I am a user that just signed up
    - When I refresh the homepage at the / route
    - Then I will still be logged in


## Demo User
As a first-time user who just wants to demo SineCloud, I want to be able to try out the site with a demo user login via a single button click on the login and signup form, so that I can access SineCloud without having to go through the trouble of creating a new account.

### Questions 
- Can demo users view songs? 
- Should the demo user be able to discover new songs?
- Should the demo users be able to post comments about songs? 

### Acceptance Criteria
- When I choose the demo user option
        - Then I will be redirected to the Home page with login "demo"
        - I will be logged in as a demo user
- Given that I am a demo user
    - Then I will be able to access and view pre-populated songs by genre.
    - Them I will be able to discover new songs on the Home Page.
    - Then I will be able to post persisting comments about songs under the name "demo".
    - Then I will have all features of a logged-in user under "demo".

## Logout

As a logged-in user, I want to log out via a button on the navigation bar so that I can hide my account information from the rest of the users on this device.

### Questions
- Can someone access my information after I am logged out?
### Acceptance Criteria
- When I click the logout button
    - Account information is hidden from the browser
    - Remove the session login status
    - Redirect to login/home page


## Songs

As a user, when I access the home page there is a populated list of songs. I want to be able to click on a song and be taken to a page containing details about the Song.

### Questions
- What songs am I able to view?
- What happens when I click on a Song?
- How do we populate without an API?
    - We will create information through another source (ie SoundCloud or Spotify api) and seed the database by hand or by the api.
- What will I be able to see on a Song page?

### Acceptance Criteria
- Given that I am a logged-in user,
    - Then I am redirected to the home page where I can see songs by genre
    - I will be able to search for songs by the search bar on the navbar at the top of the page

- Given that I am a logged-in user, when I click on a `Song`
    - Then I am redirected to the Song page /songs/id
    - I will be able to see the name of the song, description, artist name, comments, and play the song
    - I will be able to add comments about the song

- Given that I am a logged-out user,
    - I will only be able to view the home page to see the songs

## Profile

As a user, when I access the profile page, I want to be able to see my uploaded sings, my playlists and liked songs.

### Questions
- How can I upload new songs?
- How can I create playlists?
- How can I add songs to playlists?
- How can I like songs?

### Acceptance Criteria
- Given that I am a logged-in user,
    - Then I will only be able to upload new songs by clicking on the upload button on the navbar.
    - I will be able to create playlists on my profile page
    - I will be able to add songs to my playlist from the song page
    - I will be able to like a song from the song page

***

[Home](./home)     -     [Feature List](./feature-list)        -      [Frontend Routes](./frontend-routes)     - [API Routes](./api-routes)  - [Database Schema](./database-schema)