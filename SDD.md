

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

![Screenshot 2024-05-17 201836](https://github.com/Abdelrhman-AbuSabra/Blog-This/assets/163840816/c1fc8f6c-1e47-48af-900a-72ef716e13a8)

![Screenshot 2024-05-17 202023](https://github.com/Abdelrhman-AbuSabra/Blog-This/assets/163840816/2eb8eb43-ee09-433f-8299-8739fa2d6f3f)

![Screenshot 2024-05-17 202119](https://github.com/Abdelrhman-AbuSabra/Blog-This/assets/163840816/27858d38-dfff-4687-b333-da8cb42eef44)

![Screenshot 2024-05-17 202440](https://github.com/Abdelrhman-AbuSabra/Blog-This/assets/163840816/14d334e4-73ff-432a-b6b5-7bc5d9835a9f)

![Screenshot 2024-05-17 202609](https://github.com/Abdelrhman-AbuSabra/Blog-This/assets/163840816/1b7283a0-7996-4393-a78a-d289a7c09726)

![Screenshot 2024-05-17 202717](https://github.com/Abdelrhman-AbuSabra/Blog-This/assets/163840816/b2cc56aa-9aa6-4c95-85c4-441e2b96515f)

![Screenshot 2024-05-17 202943](https://github.com/Abdelrhman-AbuSabra/Blog-This/assets/163840816/932b3ccb-503a-40b3-b4a4-8b7a0ceeb860)




### 3 Design Patterns and Principles
**Design Pattern**: MVC (Model-View-Controller) is an architectural design pattern that encourages improved application organization through a separation of concerns, it divides an interactive application into three components Model, View and Controller:
* Model is responsible for managing the data of the application. It receives user input from the controller.
* View means the presentation of the model in a particular format.
* Controller responds to the user input and performs interactions on the data model objects.

![model-view-controller](https://github.com/Abdelrhman-AbuSabra/Blog-This/assets/163840816/caf99b39-dce7-4a1b-a891-42bb48295766)


***




### 4 Data Design

![Schema](https://github.com/Abdelrhman-AbuSabra/Blog-This/blob/main/Images/ERD2.png)


***

### 5 User Interface design

## TBD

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



component,class, sequence diagram ch5-2
Erd way more 

erd catergory table, Comments table many to many

component MVC inside each block blocks(inside model SQL configure)
