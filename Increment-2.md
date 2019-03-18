# CSEE 5540 0001 Special Topics Spring 2019
<br><br>

## PROJECT INCREMENT -1 

### Team members:
* Xie, Tiancheng class ID: 25
* Doss, Corey Jason class ID: 8
* Sun, Chen class ID: 23
* Dhabbah, Khalid class ID: 6

## Increment Content
1.	Detail Design of Features (using tools)
2.	Testing 
3.	Implementation 
4.	Existing Design/Services/REST API
5.	Deployment
6.	Project Management
7.	Bibliography 

<br><br>

## Detail Design of Features

* For the increment 2, we have concluded what we have learnt in the increment 1 and generate new idea from what we have learnt during increment 2.
    - For the front-end framework we would prefer using Angular as the main one. 
    - For the back-end support, we would like to use flask as the model API which connects python to the Angular.
    - Using Docker as the framework for testing whether API can be deployed or not.
* From the past few weeks, we have learned the following things
    - How to use Express.js to support modifying the database
    - To use node.js for CRUD operations.
    - MEAN stack fundamental knowledge.
    - MVC design pattern

* Architecture:

![](https://cdn-images-1.medium.com/max/800/1*1bmoE9B6U6qr1LXKVBxGVA.png)

<br>

* User story
* As a user I would like to search the model I want in the site and then upload my own data to get the accuracy result.

## Unit Testing
* For each part in the project, we have separate responsibility on each team members. Tian will focus on the model deployment debugging, Chen is the UI tester, Corey will be the reporter. After the scrum meeting, each member has to show their achievement on their own part, discuss with the teammate to see if he has come with any obstacle or not.
<br>


<br><br>

## Implementation

* For Increment 2, the first time we try to deploy the model on our website, we connect the testing machine learning model to the our UI, which is the simplest one called Iris. The APIs is built by Flask, a light weight framework for API interface. It returns us some great output which indicates a correct direction to the final product. It will be shown in the snip of the code.
<br>

* Furthermore, we are trying to covert the special case to a lot more complicated cases. It means we will have to generalise the model we are using, spread it out to the deep-learning models and add up more features on them. We will hope to see more output in the Increment 3.
<br>

* source code:
* Github Link:  https://github.com/cjdw94/CS-5551-Project-4
* Link: https://blog.csdn.net/u011311291/article/details/79963831
<br><br>

## Services
* The following graph contains Iris service which will apply on the project but can be other services.
<br>

![](https://github.com/a190884810/CS5551/blob/master/increment%201/图片%203.png?raw=true)
<br>

* In addition, we will also consider some APIs of web-service in the spreadsheets.

## Deployment
* Snip of the deployment on the mobile-phone

* The interface of the app
* Containing 5 tab pages
<br>

![](https://github.com/a190884810/CS5551/blob/master/increment%201/图片%204.png?raw=true)
<br>

* Login page
<br>

![](https://github.com/a190884810/CS5551/blob/master/L4/screenshot/Snip20190224_23.png?raw=true)
<br>

* Register Page
<br>

![](https://github.com/a190884810/CS5551/blob/master/L4/screenshot/Snip20190224_24.png?raw=true)
<br>

* Showing loading
<br>

![](https://github.com/a190884810/CS5551/blob/master/L4/screenshot/Snip20190224_25.png?raw=true)
<br>

* Successfully log in
<br>

![](https://github.com/a190884810/CS5551/blob/master/L4/screenshot/Snip20190224_27.png?raw=true)
<br>

* The home page for testing
<br>

![](https://github.com/a190884810/CS5551/blob/master/L4/screenshot/Snip20190224_28.png?raw=true)
<br>
<br>

## Project Management
<br>
### status report
<br>

* work completed:
    - The basic elements in the web with angular and mobile-application with ionic
    - Research of potential APIs
    - Direction of the future
* Responsibilities
    - Everyone is working good. No evaluation needs to be explicitly made, when everyone was working so hard in the team
    - No explicit split, but we got contributions from every member.
* Time taken (#hours)
    - Flex time management
    - Online contact 2hr/week
* Work to be completed:
    - There is still a long way to go, that is just the beginning
    - Responsibility 
          - As the leader, I will manage all my members to move forward and make progress.
          - Khalid will help Tian more on model deployment
          - Chen will focus on APIs stuff
          - Corey will focus on the provider and the global unit-testing
    - Time to be taken is hard to be estimated.

<br><br><br>

## Bibliography
### Link
* https://umkc.app.box.com/s/fx9eawmxsjadybwx8yowhteokit4wz6u
* https://github.com/a190884810/CS5551/wiki/Lab-4/_edit
* https://zhuanlan.zhihu.com/p/40323985
* https://github.com/tensorflow/tfjs-examples
* https://zhuanlan.zhihu.com/p/38201637
* https://js.tensorflow.org/tutorials/
* https://www.tensorflow.org/lite