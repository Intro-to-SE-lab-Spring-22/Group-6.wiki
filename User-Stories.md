# User Stories
## Story 1 - Account Management
As a user of this web app, I would like to be able to create an account that is unique to me. I would like to be able to log into this account after I've created it, as well as log out of the account once I am no longer using it to keep others from accessing my account.
* Feature Type: Core
* Priority: High
* Risk: High
* Story Points: 7
* Task Breakdown:
1. Add functionality to verify user is logged in
2. Add functionality to create a new user
3. Add functionality to allow a user to log in
4. Add functionality to allow a user to log out

Acceptance Testing:
* Account creation
1. User clicks on "Sign Up" button
2. User is redirected to account creation page
3. User fills out input fields and clicks on "Sign Up" button
4. If all input fields are valid, user is added to database
* Account login
1. User enters username and password and clicks on "Log In" button
2. If username and password are valid, a session is created and user is redirected to their home page
3. If username or password are not valid, user is not logged in
* Account logout
1. User clicks on "Log Out" button
2. Session is cleared and user is redirected to log in page
## Story 2 - Post Management
As a user of this web app, I would like to be able to create posts that I can share to my timeline. These posts should be able to contain text so that I can share a status. Additionally, I should be able to upload an image alongside the text. In the event that I want to change something with my post, I should have the option to edit what I have posted.
* Feature Type: Core
* Priority: High
* Risk: Medium
* Story Points: 10
* Task Breakdown:
1. Add functionality to create posts and store them in the database
2. Add functionality to edit a post and update the entry in the database

Acceptance Testing:
* Post creation
1. User clicks on "Compose" button
2. User is redirected to post creation page
3. User types content into textbox and, optionally, uploads an image and clicks "Save" button
4. Post is saved in the database
5. User is redirected to post viewing page for newly created post
* Post editing
1. User clicks on the edit button on one of their own posts
2. User is redirected to post editing page
3. User alters content in the textbox or uploads a new image and clicks "Save" button
4. Post is updated in the database
5. User is redirected to post viewing page for edited post
## Story 3 - Friends
As a user of this web app, I should be able to find friends who also use the web app and send friend requests to them. I should also be able to receive friend requests from others. When a friend request is accepted, I should be able to interact with my friends' accounts, and likewise for my friends with my account.
* Feature Type: Core
* Priority: Medium
* Risk: Low
* Story Points: 5
* Task Breakdown:
1. Add functionality to send a friend request
2. Add functionality to accept friend request and store relationship in database
3. Add functionality to populate page with posts from friends

Acceptance Testing:
* Sending friend request
1. User clicks "Add Friend" on unfriended user's page
2. Friend request is added to the database
3. Button on user page is updated to "Cancel Friend Request"
4. User who received the friend request can accept it by vising the sending user's user page
* Canceling friend request
1. User clicks "Cancel Friend Request" on requested friend's page
2. Friend request is added to the database
3. Button on user page is updated to "Add Friend"
4. User who received the friend request can no longer accept the canceled request
* Accepting friend request
1. User clicks "Accept Friend Request" on sender's user page
2. Friendship is added to database
3. Pending friend request is removed from the database
4. Buttons on respective user's user pages is changed to "Remove Friend"
* Remove friend
1. User clicks "Remove Friend" on friend's user page
2. Friendship is removed from the database
3. Button on respective user's user pages is changed to "Add Friend"
## Story 4 - Post Interaction
As a user of this web app, I should be able to interact with my friends' posts. If I have a thought to share about their post, I should be able to leave a comment under their post. If I like a post, I should be able to express that with a like button on the post. 
* Feature Type: Core
* Priority: Medium
* Risk: Medium
* Story Points: 7
* Task Breakdown:
1. Add functionality to like/unlike posts
2. Add functionality to comment on a post and store comment in the database
3. Add functionality to like a comment

Acceptance Testing:
* Liking an unliked post
1. User clicks on unshaded like button
2. Like relationship is added to the database
3. Like count display increments by 1 and like icon is shaded
* Unliking a liked post
1. User clicks on shaded like button
2. Like relationship is removed from the database
3. Like count display decrements by 1 and like icon is unshaded
* Adding a comment
1. User types into the new comment box below a post's display and clicks the "Add Comment" button
2. Comment is added to the database, tied to the related post
3. New comment is displayed under the related post on the post-viewing page
## Story 5 - Search functionality
As a user of this web app, I should be able to search for my friends so that I can visit their user pages. I should also be able to search for users that I am not yet friends with so that I may send them a friend request.
* Feature Type: Core
* Priority: Medium
* Risk: Low
* Story Points: 4
* Task Breakdown:
1. Add functionality to search the database for users
2. Add functionality to display results of the search
3. Add functionality to redirect users to a user page when clicking on a search result
Acceptance Testing:
* Searching from anywhere except the search page
1. User clicks on the search text box at top of the screen
2. User fills the box with a search query
3. User clicks submit button
4. Screen displays search results
* Searching from the search page
1. User clicks on the search text box at top of the screen
2. User fills the box with a search query
3. Search results are displayed on the screen and updated with each new letter as user types.