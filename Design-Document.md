## Introduction:  
This document describes the system's component and the relation between them. In order to achieve a full description of the system UML diagrams is used. 

## Software architecture:  
![](https://github.com/sarahbe/-SWE573-SoftwarePractice/blob/master/deployment%20diagram.png)


### Member  
The member is the main user of the system and he can have different roles as the following: 

 
| Role          | Rights        | 
| --------------|:-------------:| 
| Member        | can add review volunteer and apply for any other role | 
| Administrator | has more authority than member  | 
| Super User    | Has full permission, and can grant a member an administrative role     |
| Seller        | a member with selling right      |
| Stocker       | a member with stocking right     |  

The following use-case diagram illustrates each role in detail:  

![](https://github.com/sarahbe/-SWE573-SoftwarePractice/blob/master/Usecase.png)

The structure of the users in the system is described in the following class diagram:  

![](https://github.com/sarahbe/-SWE573-SoftwarePractice/blob/master/UserClass.png)  

A new user to the system should follow these steps to be a member:   

![](https://github.com/sarahbe/-SWE573-SoftwarePractice/blob/master/Activity%20Diagram.png)

### Products And Producers:  
Adding a new product or producer is done by admins. The following classes are related with the product and producer elements:  

![](https://github.com/sarahbe/-SWE573-SoftwarePractice/blob/master/productclass.png)

### Sale:
The following classes are related with sales operations:  

![](https://github.com/sarahbe/-SWE573-SoftwarePractice/blob/master/salesdiagram.png)

and the sales operation is done as the following:  

![](https://github.com/sarahbe/-SWE573-SoftwarePractice/blob/master/Sequence%20Diagram.png)




