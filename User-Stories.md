_User stories are ordered in order of priority_
## 01: Create A Unique Account - Cassie
**Issue:** As a private person, I would like the ability to create my own unique account where I can post whatever I want without it being seen by a lot of people. I'm also creative and would like some options to customize my profile for fun.

Concerns:
 - Database Storage
   - Will need some way to store account information in our system, potentially through a database
 - Security
   - Will need to ensure the security and safety of users' accounts and any private information

Approach: Our approach will be to set up a feature that allows users to make an account and login to said account. This account information will be stored with a unique user id in a relational database. We can use the model aspect of Django to implement this structure.

Additions: We will also add options that allow the user to customize their profile, such as setting their profile picture and creating a bio.  
(This addition will be prioritized over US3 & US4)

Progress & Testing:
- Set up an account registration page :heavy_check_mark:
- Implemented user accounts that can be signed into with a valid username and password :heavy_check_mark:
- Set up user profile that displays the username and posts made by user :heavy_check_mark:
- Implemented a feature which allows users to edit their account information :heavy_check_mark:
- Added user feature where user can change profile picture :heavy_check_mark:

## 02: Post items on your account - Ethan
**Issue:** Users have given feedback that they would like to be able to share posts with their friends.

Concerns:
* Database Storage: We will need to store posts in the database

Approach: Users will find a button to 'Create Post'. This will present the user with a textbox that they can fill out before clicking 'Post'. These posts will be saved in the database along with a timestamp and the ID of the posting user. The post will then appear on the user's friends' timelines.

Additions: We will later like to add options for different types of posts besides text posts.  
(This addition will be prioritized over US3 & US4)

Progress & Testing:
- Set up function which allows user to make a post by going to make a post page, giving the post a title, and typing in the text they want to post :heavy_check_mark:
- Implemented the ability for users to add hashtags and images to their post :heavy_check_mark:
- Record and display the date of when the post was made :heavy_check_mark:
- Display posts made by a user under their profile :heavy_check_mark:

## 03: Add and Remove Friends - Levi
**Issue:** It has been brought to our attention that being able to send and accept friend requests would be a nice feature.

Concerns:

 - Database Storage:
   - We will need a way to store who each user is friends with, so potentially using foreign keys in a database or a specific database for each user. Also there does not need to be ab limit on the amount of friends a user can have
 - Spamming
   - We need a way to not allow users to constantly spam another user with follows/unfollows, maybe use a limit of follows/unfollows to the same user within a certain amount of time
 - Security
   - We will need to apply the ability to only view a user's posts while they are friends, if they unfollow or are not followed, they need to be restricted from viewing that specific user's posts and only be able to view their profile

Approach: Our approach will be to link each user with their friends in the database once a user follows another user. Each user will have a database table called "'userID'_friends" where each userID is the specific user who's friends are being stored.

Additions: The user will also now have the ability to direct message a friend.
(This addition will take last priority)

Progress & Testing:
- Implemented a search function which allows user to search for other users :heavy_check_mark:
- If users exist and are found through the search function, user can now click to view their profile :heavy_check_mark:
- To protect privacy, implemented a feature where user posts are not visible unless you are friends with that user :heavy_check_mark:
- Created a function which allows user to send friend requests to other users :heavy_check_mark:
- Created a function which allows user to accept or decline friend requests from other users :heavy_check_mark:

## 04: View and Comment on Friends Posts -Landon
**Issue:** Users have asked for the ability to view friends' posts

Concerns:
- How will we make it to where we can only view friends post but not every post? 
- Pulling posts from the database that we stored
- How to make the posts available chronologically from most recent post downwards?

Approach: Users will have a posts tab that they can click. This tab will open a feed structure to display posts by friends most recent posts first. The user can then interact with the post itself.

Additions: Different post interactions like liking, commenting, and sharing a post to your timeline needs to be added needs to be added.
(This addition will take priority over the addition in US3)

Progress & Testing:
- Implemented a feature to display posts on the homepage, can only be viewed if you follow the user who made the post :heavy_check_mark:
- Implemented a feature which allows user to comment on or like their friend's post, can be viewed by clicking 'More details' under the post :heavy_check_mark:
- Implemented a feature which allows users to repost posts made by their friends :heavy_check_mark:

## 05: Search for a Post - Cassie
**Issue:** As a person who likes to show my friends the funny posts I see, I want the ability to search for posts so that it doesn't take me so long to find them later.

Concerns:
- How will we prevent the search from pulling up user account results? 
- Is it possible for the program to recognize different aspects of a post?

Approach: We will compare the user input from the search bar to the contents of every post available to the user who is making the search.

Progress & Testing:
- Tried to implement our approach and use the original search bar to find results :x:

New Approach: We will create a separate search bar from the one which is used to search for users.

- Implemented a separate search bar which recognizes post names and pulls up posts with names that match the query :heavy_check_mark:
- Extended the capabilities of the search bar so it will now pull up posts by hashtags, name, and written post contents :heavy_check_mark:

## 04: Liking a Post Without Refreshing the Page - Cassie
**Issue:** As a person with little patience, I find it a bit annoying that every time you like a post, the site takes you to the top of the page. I would like for this to be adjusted so that I don't have to scroll back down to where I was every time after liking a post.

Concerns:
- Is this request within the capabilities of Django?
- How much time do we have to implement this feature? Will there be enough time?

Approach: Look into additional techniques and web technologies which could be used to implement this feature.

Progress & Testing:
- Identified AJAX as a resource we can use to implement this feature :heavy_check_mark:
- Researched how to apply AJAX to our website :heavy_check_mark:

