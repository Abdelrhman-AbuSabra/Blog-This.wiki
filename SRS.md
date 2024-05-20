##  1. Introduction
Creating your own blog website can be quite challenging and paying someone to do it could get very expensive, epically if you're not a very tech savvy person. **Blog this** is the our solution to this problem. **Blog this** is a blog hosting website aimed at people who want to want an easy to use, stylish and highly customizable website to post their blogs on!

A blog in this context means: A web page that has one or more blog post; which consist of a body of texts. That's owned and added to by a user.
## 2. Actors and roles
The website has two types of actors:
#### Unregistered user: individuals who visit the website, but are not signed in. 
#### User: A User is an individual who creates an account, and signs in to the website. they can create their own blog and edit, as well as view other people's blogs and comment on their posts.


![Screenshot 2024-05-20 182445](https://github.com/Abdelrhman-AbuSabra/Blog-This/assets/163840816/caf55ea2-3858-4075-a2fd-7f8e87f2d902)

## 3. System Context

![Screenshot 2024-05-20 182445](https://github.com/Abdelrhman-AbuSabra/Blog-This/assets/163840816/caf55ea2-3858-4075-a2fd-7f8e87f2d902)


## 4. Use Cases
### Use Case diagram:
<img src="https://github.com/Abdelrhman-AbuSabra/Blog-This/blob/main/Images/Use%20case%204.png">

***

### Use case specifications:

### 1.View blogs
<table>
  <tr>
    <td>#1</td>
    <td>View blogs</td>
  </tr>
  <tr>
    <td>description</td>
    <td>
      The user views all blogs, and clicks on blogs to view that blog's blog posts.
    </td>
  </tr>
  <tr>
    <td>Actors</td>
    <td>
      User
    </td>
  </tr>
  <tr>
    <td>Flow</td>
    <td>
        <ol>
        <li>User enters website URL through web browser.</li>
        <li>The system returns the "Home" page.</li>
        <li>
          By clicking on a blog, The user can view that blog's blog posts.
        </li>
        </ol>
    </td>
  </tr>
  <tr>
    <td>Pre-conditions</td>
    <td>
        None
    </td>
  </tr>
  <tr>
    <td>Post-condition</td>
    <td>
        None
    </td>
  </tr>
</table>

***

### 2.Sign Up

<table>
  <tr>
    <td>#2</td>
    <td>Sign Up</td>
  </tr>
  <tr>
    <td>description</td>
    <td>
      The user registers an account to the system.
    </td>
  </tr>
  <tr>
    <td>Actors</td>
    <td>
      User
    </td>
  </tr>
  <tr>
    <td>Flow</td>
    <td>
        <ol>
        <li>User enters website URL through web browser.</li>
        <li>The system returns the "Home" page.</li>
        <li>The User clicks the "Log In" button on the top right.</li>
        <li>The user clicks on "Create new account".</li>
        <li>
          The System displays the registration page, Then the user enters their
          information.
        </li>
        <li>The system signs the user up, and automatically logs them in.</li>
        <li>The system takes the user to their profile page.</li>
      </ol>
    </td>
  </tr>
  <tr>
    <td>Pre-conditions</td>
    <td>
        None
    </td>
  </tr>
  <tr>
    <td>Post-condition</td>
    <td>
        User is registered into the database, and are taken to their profile page.
    </td>
  </tr>
</table>

***
### 3.Log in
<table>
  <tr>
    <td>#3</td>
    <td>Log In</td>
  </tr>
  <tr>
    <td>description</td>
    <td>
      The user logs in into the system.
    </td>
  </tr>
  <tr>
    <td>Actors</td>
    <td>
      User
    </td>
  </tr>
  <tr>
    <td>Flow</td>
    <td>
        <ol>
        <li>User enters website URL through web browser.</li>
        <li>The system returns the "Home" page.</li>
        <li>
            The User clicks the "Log In" button on the top right, Which takes the user to the login page
        </li>
        <li>
          The user enter their information, then press "Log in".
        </li>
        <li>The System displays the user's profile page.</li>
      </ol>
    </td>
  </tr>
  <tr>
    <td>Pre-conditions</td>
    <td>
        User must have an account, which obtained by signing up to the website
    </td>
  </tr>
  <tr>
    <td>Post-condition</td>
    <td>
        User is logged in, and are taken to their profile page.
    </td>
  </tr>
</table>

***

### 4.Create Blog
<table>
  <tr>
    <td>#4</td>
    <td>Create Blog</td>
  </tr>
  <tr>
    <td>description</td>
    <td>
      The user creates a blog, which is displayed on their profile page.
    </td>
  </tr>
  <tr>
    <td>Actors</td>
    <td>
      User
    </td>
  </tr>
  <tr>
    <td>Flow</td>
    <td>
        <ol>
        <li>the User Clicks on the "profile" That's on the head bar, The system takes the user to the prfile page</li>
        <li>
            The User clicks on "Create New Blog", then the system takes the user to the blog creation page
        </li>
        <li>
          The user enter the blog information, then press "Create Blog".
        </li>
        <li>The System creates the blog,then takes the user to their prfile page.</li>
      </ol>
    </td>
  </tr>
  <tr>
    <td>Pre-conditions</td>
    <td>
        User must have an account, and log in into the website
    </td>
  </tr>
  <tr>
    <td>Post-condition</td>
    <td>
        Blog is displayed on user's profile page.
    </td>
  </tr>
</table>

***

### 5.Create blog post
<table>
  <tr>
    <td>#5</td>
    <td>Create Blog post</td>
  </tr>
  <tr>
    <td>description</td>
    <td>
      The user create a blog post, which is displayed on a User Blog.
    </td>
  </tr>
  <tr>
    <td>Actors</td>
    <td>
      User
    </td>
  </tr>
  <tr>
    <td>Flow</td>
    <td>
        <ol>
        <li>User Clicks on the "Profile" button on the header bar, Then the system takes the user to the profile page</li>
        <li>The User clicks on a blog, then they're taken to that blog's page</li>
        <li>
            The User clicks "Create new blog post", then the system takes them to the "Post Creation" page
        </li>
        <li>
          After the user fills the post form, They click on "Publish post"
        </li>
        <li>The System Uploads the post to that blog, then takes the user to the Post's page</li>
      </ol>
    </td>
  </tr>
  <tr>
    <td>Pre-conditions</td>
    <td>
        User must have an account, and log in into the website, and have one or more Blogs previously created.
    </td>
  </tr>
  <tr>
    <td>Post-condition</td>
    <td>
        Blog post is published, and can be viewed on the blog's page.
    </td>
  </tr>
</table>

***

### 6.Delete blog post

<table>
  <tr>
    <td>#6</td>
    <td>Delete Blog post</td>
  </tr>
  <tr>
    <td>description</td>
    <td>
      The user deletes a blog post, which removes it from their Blog.
    </td>
  </tr>
  <tr>
    <td>Actors</td>
    <td>
      User
    </td>
  </tr>
  <tr>
    <td>Flow</td>
    <td>
        <ol>
        <li>The user clicks on the Blog from their Profile page, Then the system takes them to the Blog's page</li>
        <li>The user clicks on the post from their Blog page, Then the system takes them to the Post's page</li>
        <li>The User clicks on the "delete post" button, which is only available to the post's user.</li>
        <li>
            The System deletes the post, then takes the user to their profile page.
        </li>
      </ol>
    </td>
  </tr>
  <tr>
    <td>Pre-conditions</td>
    <td>
        User must have an account, and log in into the website, and have one or more Blogs previously created, and one or more blog posts prevously created.
    </td>
  </tr>
  <tr>
    <td>Post-condition</td>
    <td>
        Blog post is deleted from user's Blog, and can no longer be viewed by other users.
    </td>
  </tr>
</table>

***

### 7.edit blog post
<table>
  <tr>
    <td>#7</td>
    <td>Edit Blog post</td>
  </tr>
  <tr>
    <td>description</td>
    <td>
      The user edits a blog post, which updates a post from the user's profile.
    </td>
  </tr>
  <tr>
    <td>Actors</td>
    <td>
      User
    </td>
  </tr>
  <tr>
    <td>Flow</td>
    <td>
        <ol>
        <li>The user clicks on the Blog from their Profile page, Then the system takes them to the Blog's page</li>
        <li>The user clicks on the post from their Blog page, Then the system takes them to the Post's page</li>
        <li>The User clicks on the "edit post" button, which is only available to the post's user.</li>
        <li>
            The System takes the user to the "Create post" page, but with the post content already filled.
        </li>
        <li>
            The users edits the content, then clicks on "Post blog" button.
        </li>
        <li>
            The system takes the user to the "blog post" page, which has been updated.
        </li>
      </ol>
    </td>
  </tr>
  <tr>
    <td>Pre-conditions</td>
    <td>
        User must have an account, and log in into the website, and have one or more Blogs previously created, and one or more blog posts prevously created.
    </td>
  </tr>
  <tr>
    <td>Post-condition</td>
    <td>
        Blog post content is updated.
    </td>
  </tr>
</table>

***

### 8.Comment on blog post

<table>
  <tr>
    <td>#8</td>
    <td>Comment on Blog post</td>
  </tr>
  <tr>
    <td>description</td>
    <td>
      The user posts a comment on a blog post, which is viewable by all system users.
    </td>
  </tr>
  <tr>
    <td>Actors</td>
    <td>
      User
    </td>
  </tr>
  <tr>
    <td>Flow</td>
    <td>
        <ol>
        <li>The user clicks on any post, which could be from other users or their own.</li>
        <li>The system takes the user to the post page.</li>
        <li>TThe User enters the text into the "Comment box", then clicks on the "Post comment" butto</li>
        <li>
            The system posts the comment, and refreshes the page.
        </li>
      </ol>
    </td>
  </tr>
  <tr>
    <td>Pre-conditions</td>
    <td>
        User must have an account, and log in into the website.
    </td>
  </tr>
  <tr>
    <td>Post-condition</td>
    <td>
        comment is posted and displayed under the post, which can be seen by all system users. 
    </td>
  </tr>
</table>

***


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
## 6. Quality attributes
1. The website shall be responsive, as in able to adapt the website elements to different types devices.

2. The website shall be secure, as in all user data shall be encrypted. 

3. The website shall be available at all times.

4. The website shall be usable and easy to learn and use.

## 7. Assumptions
1. The user is familiar with basic web operations such as signing up, logging in, posting blogs, etc.
2. The user has access to stable internet connection and a device that's able to run a modern web browser, such as chrome, fire fox, edge etc.
