##  1. Introduction
Creating your own blog website can be quite challenging and paying someone to do it could get very expensive, epically if you're not a very tech savvy person. **Blog this** is the our solution to this problem. **Blog this** is a blog hosting website aimed at people who want to want an easy to use, stylish and highly customizable website to post their blogs on!

A blog in this context means: A web page that has one or more blog post; which consist of a body of texts. That's owned and added to by a user.
## 2. Actors and roles
The website has two types of actors:
#### Unregistered user: individuals who visit the website, but are not signed in. 
#### User: A User is an individual who creates an account, and signs in to the website. they can create their own blog and edit, as well as view other people's blogs and comment on their posts.

## 3. Use Cases
### Use Case diagram:
<img src="https://github.com/Abdelrhman-AbuSabra/Blog-This/blob/main/Images/Use%20case%203.png">

***

### Use case specifications:

### 1.View blogs
description: The user views all blogs, and clicks on blogs to view that blog's blog posts.

Actors: User

Flow: 
1. User enters website URL through web browser.
2. The system returns a the "Home" page, which contains all blogs.
3. By clicking on a blog, The user can views that blog's blog posts.

Pre-requisites: 

None

Post-requisites:

None

***

### 2.Sign Up
description: The user registers an account to the system.

Actors: User

Flow: 
1. User enters website URL through web browser.
2. The system returns the "Home" page.
3. The User clicks the "Log In" button on the top right.
4. The user clicks on "Create new account".
5. The System displays the registration page, Then the user enters their information.
6. The system signs the user up, and automatically logs them in.
7. The system takes the user to their profile page.

Pre-requisites: 

None

Post-requisites:

User is registered into the database, and are taken to their profile page.

***

### 3.Log in
description: The user logs in into the system.

Actors: User

Flow: 
1. User enters website URL through web browser.
2. The system returns the "Home" page.
3. The User clicks the "Log In" button on the top right.
4. The user enter their information, then press "Log in".
5. The System displays the user's profile page.

Pre-requisites: 

User must have an account, which obtained by signing up to the website

Post-requisites:

User is logged in, and are taken to their profile page.

***

### 4.Create blog post
description: The user create a blog post, which is displayed on their profile.

Actors: User

Flow: 
1. The user clicks "Create new post" on their profile page.
2. The system takes the user to the "blog post creation page".
3. The User adds the post content, then clicks "Publish post" when done.
4. The System takes the user to the "blog post page".

Pre-requisites: 

User must have an account, and log in into the website

Post-requisites:

Blog post is posted on user's profile, and can be viewed by other users.

***

### 5.Delete blog post
description: The user deletes a blog post, which removes it from their profile.

Actors: User

Flow: 
1. The user clicks on the post from their profile page.
2. The system takes the user to the post page.
3. The User clicks on the "delete post" button, which is only available to the post's user.
4. The System deletes the post, then takes the user to their profile page.

Pre-requisites: 

User must have an account, and log in into the website, and have one or more posts previously created.

Post-requisites:

Blog post is deleted from user's profile, and can no longer be viewed by other users.

***

### 6.edit blog post
description: The user edits a blog post, which updates a post from the user's profile.

Actors: User

Flow: 
1. The user clicks on the post from their profile page.
2. The system takes the user to the post page.
3. The User clicks on the "edit post" button, which is only available to the post's user.
4. The System takes the user to the "Create post" page, but with the post content already filled.
5. The users edits the content, then clicks on "Post blog" button.
6. The system takes the user to the "blog post" page, which has been updated.

Pre-requisites: 

User must have an account, and log in into the website, and have one or more posts previously created.

Post-requisites:

Blog post content is updated.

***

### 7.Comment on blog post
description: The user posts a comment on a blog post, which is viewable by all system users.

Actors: User

Flow: 
1. The user clicks on any post, which could be from other users or their own.
2. The system takes the user to the post page.
3. The User enters the text into the "Comment box", then clicks on the "Post comment" button.
4. The system posts the comment, and refreshes the page.

Pre-requisites: 

User must have an account, and log in into the website.

Post-requisites:

comment is posted and displayed under the post, which can be seen by all system users. 
***
## 4. context diagram

![Screenshot (20)](https://github.com/Abdelrhman-AbuSabra/Blog-This/assets/163840816/6f179eca-4154-42d6-8f6a-46c0e368b41e)


## 5. Functional Requirements 
1. The user shall be able to register their account by filling the registration form that include user name, email-id and password.
 
2. The user shall be able to log in by filling the login form that include user name and password.

3. The user shall be able to see their blog posts by clicking the "My blogs" button on the home page.

4. The user shall be able to create a blog post by clicking on the "Create new post" button on the blog page and fill the form that include title, description, and content.
 
5. The user shall be able to view a blog by clicking on a blog from the my blogs list.

6. The user shall be able to edit their blogs by clicking on the "Update blog" button on the blog's page and fill the form that include title, description, and content.

6. The user shall be able to delete the blog by clicking on the "Delete blog" button on the blog's page.
   6.1 The website shall redirect the User to a confirmation page.
   6.2 If The user confirms the deletion, The website shall redirect the user to the blogs page and delete the blog.
   6.3 If the User rejects the deletion, the website shall redirect the user to the original blog.
### 6. Quality attributes
1. The website shall be responsive, as in able to adapt the website elements to different types devices.

2. The website shall be secure, as in all user data shall be encrypted. 

3. The website shall be available at all times.

4. The website shall be usable and easy to learn and use.

### 7. Assumptions
1. The user is familiar with basic web operations such as signing up, logging in, posting blogs, etc.
2. The user has access to stable internet connection and a device that's able to run a modern web browser, such as chrome, fire fox, edge etc.

context , use case depcreption