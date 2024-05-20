

## 1 INTRODUCTION
### 1.1 Purpose
This software design document describes the architecture and design of the system and it's targeted at some stakeholders such as:
* Developers
* Quality Assurance 
* System Architects

***

### 1.2 Scope 

This document is designed for the development team, so that they can easily understand the design and architecture of the system. 

***

## 2 System Architecture 

### Architecture Overview:

The system will be represented by the MVC architectural pattern, With model holding the data representation and database connection, The view holding the Templates that will be returned to the user, and controller holding the web routings. 

### Component Diagram:

![Component diagram](https://github.com/Abdelrhman-AbuSabra/Blog-This/blob/main/Images/Screenshot%202024-05-09%20220259.png)


### Class Diagram:
 
![Screenshot (24)](https://github.com/Abdelrhman-AbuSabra/Blog-This/assets/163840816/8cf0eeff-ed2b-4d2a-9aae-44d3bed5baa1)

***
### Sequence Diagram:

## Create Account:
![Screenshot 2024-05-17 201836](https://github.com/Abdelrhman-AbuSabra/Blog-This/assets/163840816/c1fc8f6c-1e47-48af-900a-72ef716e13a8)

## Login:
![Screenshot 2024-05-17 202023](https://github.com/Abdelrhman-AbuSabra/Blog-This/assets/163840816/2eb8eb43-ee09-433f-8299-8739fa2d6f3f)

## Create Blog:
![Screenshot 2024-05-17 202119](https://github.com/Abdelrhman-AbuSabra/Blog-This/assets/163840816/27858d38-dfff-4687-b333-da8cb42eef44)

## Delete Blog:
![Screenshot 2024-05-17 202440](https://github.com/Abdelrhman-AbuSabra/Blog-This/assets/163840816/14d334e4-73ff-432a-b6b5-7bc5d9835a9f)

## Create Blog Post:
![Screenshot 2024-05-20 183610](https://github.com/Abdelrhman-AbuSabra/Blog-This/assets/163840816/4ee580b3-0d32-49eb-934b-9aee111480c5)

## Delete Blog Post:

![Screenshot 2024-05-20 184641](https://github.com/Abdelrhman-AbuSabra/Blog-This/assets/163840816/8b6896e2-b277-488a-acb1-75617c205cbc)

## Edit Blog Post:
![Screenshot 2024-05-17 202609](https://github.com/Abdelrhman-AbuSabra/Blog-This/assets/163840816/1b7283a0-7996-4393-a78a-d289a7c09726)

## Comment:
![Screenshot 2024-05-17 202717](https://github.com/Abdelrhman-AbuSabra/Blog-This/assets/163840816/b2cc56aa-9aa6-4c95-85c4-441e2b96515f)

## Search Blog:
![Screenshot 2024-05-17 202943](https://github.com/Abdelrhman-AbuSabra/Blog-This/assets/163840816/932b3ccb-503a-40b3-b4a4-8b7a0ceeb860)




### 3 Design Patterns and Principles
**Design Pattern**: MVC (Model-View-Controller) is an architectural design pattern that encourages improved application organization through a separation of concerns, it divides an interactive application into three components Model, View and Controller:
* Model is responsible for managing the data of the application. It receives user input from the controller.
* View means the presentation of the model in a particular format.
* Controller responds to the user input and performs interactions on the data model objects.

![MVC3_3_31](https://github.com/Abdelrhman-AbuSabra/Blog-This/assets/163840816/999eead3-73b4-4362-bcc0-bd9cf2fa95c9)


**Design Principles**: 1. The **SOLID** principles establish practices for developing software with considerations for maintaining and extending it as the project grows. Adopting these practices can also help avoid refactor code and develop Agile or Adaptive software.

* **S** - Single-responsibility Principle : A class should have one and only one reason to change, meaning that a class should have only one job.
* **O** - Objects or entities should be open for extension but closed for modification.
* **L** - Every subclass or derived class should be substitutable for their base or parent class.
* **I** - A client should never be forced to implement an interface that it doesn’t use, or clients shouldn’t be forced to depend on methods they do not use.
* **D** - Entities must depend on abstractions, not on concretions.

2. The **DRY** principle is a best practice in software development that recommends software engineers to do something once, and only once, very discrete chunk of knowledge should have one, unambiguous, authoritative representation within a system.  





***




### 4 Data Design

![Schema](https://github.com/Abdelrhman-AbuSabra/Blog-This/blob/main/Images/ERD%203.png)


***

### 5 User Interface design

## WireFrame

## Home Page:
<img src = "https://github.com/Abdelrhman-AbuSabra/Blog-This/blob/main/Images/Wire%20Frame/Home%20Page%20(Not%20logged%20IN).png" width="960" height="540" >

***

## Login Page:
<img src = "https://github.com/Abdelrhman-AbuSabra/Blog-This/blob/main/Images/Wire%20Frame/Log%20in.png" width="960" height="540" >

***

## SignUp Page:
<img src = "https://github.com/Abdelrhman-AbuSabra/Blog-This/blob/main/Images/Wire%20Frame/Sign%20Up.png" width="960" height="540" >

***

## Profile Page:
<img src = "https://github.com/Abdelrhman-AbuSabra/Blog-This/blob/main/Images/Wire%20Frame/Profile%20page.png" width="960" height="540" >

***

## Post Page:
<img src = "https://github.com/Abdelrhman-AbuSabra/Blog-This/blob/main/Images/Wire%20Frame/Post%20Page.png" width="960" height="540" >

***

## Post Creation Page:
<img src = "https://github.com/Abdelrhman-AbuSabra/Blog-This/blob/main/Images/Wire%20Frame/Post%20creation%20page.png" width="960" height="540" >

***

## UI Prototype

## Home Page:
<img src = "https://github.com/Abdelrhman-AbuSabra/Blog-This/blob/main/Images/UI%202/Home%20page%401x.png" width="960" height="540" >

***
## Log In Page:
<img src = "https://github.com/Abdelrhman-AbuSabra/Blog-This/blob/main/Images/UI%202/Log%20in%401x.png" width="960" height="540" >

***

## Sign Up Page:
<img src = "https://github.com/Abdelrhman-AbuSabra/Blog-This/blob/main/Images/UI%202/Sign%20Up%401x%20(1).png" width="960" height="540" >

***

## Profile Page:
<img src = "https://github.com/Abdelrhman-AbuSabra/Blog-This/blob/main/Images/UI%202/Profile%20page%202%401x.png" width="960" height="540" >

***

## Blog Page:
<img src = "https://github.com/Abdelrhman-AbuSabra/Blog-This/blob/main/Images/UI%202/Blog%20Page%401x.png" width="960" height="540" >

***

## Post Page:
<img src = "https://github.com/Abdelrhman-AbuSabra/Blog-This/blob/main/Images/UI%202/Post%20page%401x%20(1).png" width="960" height="540" >

***

## Blog Creation Page:
<img src = "https://github.com/Abdelrhman-AbuSabra/Blog-This/blob/main/Images/UI%202/Blog%20creation%20page%401x%20(1).png" width="960" height="540" >

***

## Post Creation Page:
<img src = "https://github.com/Abdelrhman-AbuSabra/Blog-This/blob/main/Images/UI%202/Post%20creation%20page%20%401x%20(1).png" width="960" height="540" >

***
### 6 Dependencies

## External Libraries: 
* Django web Framework
* Djoser User framework
* SQL Server framework
## Services:
* Authentication API
* Social Media API
* Image and Multimedia API

