## 01: Create My Own Account - Cassie
**Issue:** Users have given feedback saying that they would like to be able to create a unique account for our site.

Concerns:
 - Database Storage
   - Will need some way to store account information in our system, potentially through a database
 - Security
   - Will need to ensure the security and safety of users' accounts and any private information

Approach: Our approach will be to set up a feature that allows users to make an account and login to said account. This account information will be stored with a unique user id in a relational database. We can use the model aspect of Django to implement this structure.

Additions: We will also add options that allow the user to customize their profile, such as setting their profile picture and creating a bio.

## 02: Add and Remove Friends - Levi
**Issue:** It has been brought to our attention that being able to follow and unfollow friends would be a nice feature.

Concerns:

 - Database Storage:
   - We will need a way to store who each user is friends with, so potentially using foreign keys in a database or a specific database for each user. Also there does not need to be ab limit on the amount of friends a user can have
 - Spamming
   - We need a way to not allow users to constantly spam another user with follows/unfollows, maybe use a limit of follows/unfollows to the same user within a certain amount of time
 - Security
   - We will need to apply the ability to only view a user's posts while they are friends, if they unfollow or are not followed, they need to be restricted from viewing that specific user's posts and only be able to view their profile

Approach: Our approach will be to link each user with their friends in the database once a user follows another user. Each user will have a database table called "'userID'_friends" where each userID is the specific user who's friends are being stored.

Additions: The user will also now have the ability to direct message a friend.

**this approach is subject to change

## 03: Post items on your account
**Issue:**

Concerns:

Approach:

Additions:

## 04:
**Issue:**

Concerns:

Approach:

Additions:
