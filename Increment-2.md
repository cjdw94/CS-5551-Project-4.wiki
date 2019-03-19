# CSEE 5540 0001 Special Topics Spring 2019
<br><br>

## PROJECT INCREMENT -2 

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

* For the increment 2, we have concluded what we have learnt in the increment 1 and generate a new idea from what we have learnt during increment 2.
    - For the front-end framework, we would prefer using Angular as the main one. 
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
* As a user I would like to search the model I want in the site and then upload my own data to get the accurate result.

## Unit Testing
* For each part in the project, we have separate responsibility on each team members. Tian will focus on the model deployment debugging, Chen is the UI tester, Corey will be the reporter. After the scrum meeting, each member has to show their achievement on their own part, discuss with the teammate to see if he has come with any obstacle or not.
<br>


<br><br>

## Implementation

* For Increment 2, the first time we try to deploy the model on our website, we connect the testing machine learning model to our UI, which is the simplest one called Iris. The APIs is built by Flask, a lightweight framework for API interface. It returns us some great output which indicates a correct direction to the final product. It will be shown in the snip of the code.
<br>

* Furthermore, we are trying to covert the special case to a lot more complicated cases. It means we will have to generalize the model we are using, spread it out to the deep-learning models and add up more features on them. We will hope to see more output in the Increment 3.
<br>

* source code:
* Github Link:  https://github.com/cjdw94/CS-5551-Project-4
* Link: https://blog.csdn.net/u011311291/article/details/79963831
<br><br>

## Services
* The following graph contains Iris service which will apply on the project but can be other services.
<br>

https://github.com/cjdw94/CS-5551-Project-4/blob/master/image_2/Snip20190317_11.png?raw=true
<br>

* For this increment we mainly concern about the model deployment instead of some other detail processing.

## Deployment
* code snip for the UI interface

* Webpage outlook
* Containing the introduction of the website, the login/out service and the model selection in the menu navigation bar.
<br>

![](https://github.com/cjdw94/CS-5551-Project-4/blob/master/image_2/Snip20190318_15.png?raw=true)
<br>

* Sign in/Sign up page
<br>

![](https://github.com/cjdw94/CS-5551-Project-4/blob/master/image_2/Snip20190318_16.png?raw=true)
<br>

![](https://github.com/cjdw94/CS-5551-Project-4/blob/master/image_2/Snip20190318_17.png?raw=true)

<br>

* Footer of the website
<br>

![](https://github.com/cjdw94/CS-5551-Project-4/blob/master/image_2/Snip20190318_18.png?raw=true)
<br>

* Drop down bar
<br>

![](https://github.com/cjdw94/CS-5551-Project-4/blob/master/image_2/Snip20190318_19.png?raw=true)
<br>

* Flask server setting
<br>

![](https://github.com/cjdw94/CS-5551-Project-4/blob/master/image_2/Snip20190318_19.png?raw=true)
<br>

* Testing an easy model on the flask interface, get the accuracy of the model
<br>

![](https://github.com/cjdw94/CS-5551-Project-4/blob/master/image_2/Snip20190317_3.png?raw=true)
<br>

* Run the model trained above to get the prediction result
<br>

![](https://github.com/cjdw94/CS-5551-Project-4/blob/master/image_2/Snip20190317_4.png?raw=true)
<br>

* Init the model after running the file
<br>

![](https://github.com/cjdw94/CS-5551-Project-4/blob/master/image_2/Snip20190317_5.png?raw=true)
<br>

* The UI design for the model page
* Binding the value from the user input to deliver it to the backend server
<br>

![](https://github.com/cjdw94/CS-5551-Project-4/blob/master/image_2/Snip20190317_7.png?raw=true)
<br>

* Input binding in the prediction region
<br>

![](https://github.com/cjdw94/CS-5551-Project-4/blob/master/image_2/Snip20190317_8.png?raw=true)
<br>

* Using the pie chart to visualise the output we got
<br>

![](https://github.com/cjdw94/CS-5551-Project-4/blob/master/image_2/Snip20190317_9.png?raw=true)
<br>

* Iris service
* After observing the change of the data binder, it will pass the value from the observer to the server for model processing.
<br>

![](https://github.com/cjdw94/CS-5551-Project-4/blob/master/image_2/Snip20190317_11.png?raw=true)
<br>

* Defining the model of the Iris class properties/attributes.
<br>

![](https://github.com/cjdw94/CS-5551-Project-4/blob/master/image_2/Snip20190317_13.png?raw=true)
<br>

### Deploying into the web

* The Main page include basic UI for users
<br>

![](https://github.com/cjdw94/CS-5551-Project-4/blob/master/image_2/Snip20190318_23.png?raw=true)
<br>

* Sub page for feature
<br>

![](https://github.com/cjdw94/CS-5551-Project-4/blob/master/image_2/Snip20190318_25.png?raw=true)
<br>

* Model bar, currently include the test model
<br>

![](https://github.com/cjdw94/CS-5551-Project-4/blob/master/image_2/Snip20190318_27.png?raw=true)
<br>

* The Test model page connect with the backend model by Flask
<br>

![](https://github.com/cjdw94/CS-5551-Project-4/blob/master/image_2/Snip20190318_20.png?raw=true)
<br>

* Modify the parameter to refine the accuracy of the training model
<br>

![](https://github.com/cjdw94/CS-5551-Project-4/blob/master/image_2/Snip20190318_21.png?raw=true)
<br>

* Plug in the data you have into the prediction panel, it will return the prediction result in the pie bar
<br>

![](https://github.com/cjdw94/CS-5551-Project-4/blob/master/image_2/Snip20190318_22.png?raw=true)
<br>

## Project Management

<br>

### status report

<br>

* work completed:
    - The framework of deploying a simple model on the website and getting feedback from it
    - UI built
    - Progress win
* Responsibilities
    - Tian and Khalid are focusing on the deep learning part (backend), Chen and Corey is working on the Frontend
    - Having met each week, Chen is documenting each scrum meeting's work.
* Time taken (#hours)
    - Fix time commitment for attending the team project meeting every week.
    - Discuss online for daily work.
* Work to be completed:
    - After the first model, we will transplant the deep learning models provided by the instructor into the current program. We may focus more on the characteristic of deep learning models, and try to retrieve more feedback from the deployment. Like using a cloud database to store the data and get something shown up.
    - Responsibility 
          - Leader Tian will keep assigning work and supervise the progress of the project
          - Khalid will learn more about the database and deep learning model
          - Chen will follow up the deep learning model
          - Corey will adjust the frontend part
    - Time to be taken is hard to be estimated.

<br><br><br>

## Bibliography
### Link
* https://blog.csdn.net/u011311291/article/details/79963831
* https://segmentfault.com/a/1190000015640618
* https://github.com/tensorflow/tfjs-examples
### Related work
* https://github.com/cjdw94/CS-5551-Project-4/blob/master/individual%20report_2/cdoss_individ_it_2_report.md
* https://github.com/cjdw94/CS-5551-Project-4/blob/master/individual%20report_2/report.docx