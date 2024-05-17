##  1. Introduction
Creating your own blog website can be quite challenging and paying someone to do it could get very expensive, epically if you're not a very tech savvy person. **Blog this** is the our solution to this problem. **Blog this** is a blog hosting website aimed at people who want to want an easy to use, stylish and highly customizable website to post their blogs on!

A blog in this context means: A web page that has one or more blog post; which consist of a body of texts. That's owned and added to by a user.
## 2. Actors and roles
The website has two types of actors:
#### Unregistered user: individuals who visit the website, but are not signed in. 
#### User: A User is an individual who creates an account, and signs in to the website. they can create their own blog and edit, as well as view other people's blogs and comment on their posts.

## 3. Use Cases
### Use Case diagram:
<img src="https://github.com/Abdelrhman-AbuSabra/Blog-This/blob/main/Images/Screenshot%202024-05-09%20214355.png">

### Use case specifications:

#### 1.View blogs
description: The user views all blogs, and clicks on blogs to view that blog's blog posts.

Actors: User

Flow: 
1. User enters website URL through web browser
2. The system returns a webpage containing all blogs
3. By clicking on a blog, The user can return to the home page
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