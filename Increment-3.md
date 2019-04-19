# CSEE 5540 0001 Special Topics Spring 2019
<br><br>

## PROJECT INCREMENT -3 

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


<br><br>

## Detail Design of Features

* For the increment 3, we concluded all techs we have used in increment 2 to get the project finalised. Instead of using a simple machine learning model in increment 2. We deployed a list of model in our project to rich the model library in our website.
    - In front end part, we create the observable function for delivering the data to the backend for all models.
    - For the back-end support, we complete the API encapsulation and get the precise result which will be useful for user. 
    - The list of deployed model would be uploaded on the GitHub.
* Models we did research and deploy from the last few weeks.
    - DenseNet121
    - InceptionV3
    - MobileNet
    - Nasnet
    - ResNet50
    - VGG16
    - xception


* User story Enhancement
* As users, we would like to see the precise prediction of our image recognition.

## Unit Testing
* One important part is how to send the target image to a trained model and make sure the model catch it successfully. We did data preprocessing of the image form the front-end, try a lot of built-in functions in Keras library in python, which Khalid contributed a lot on it. And writing down debug and testing functions to test the API we created on postman. At last it worked.
<br>


<br><br>

## Implementation

* For Increment 3, we developed what we have gotten in increment 2 on both back-end and front-end part. After we have done the API in Back-end, the main task is almost done. Therefore, we try to adjust the code in angular to give users a better UI functionality at the next stage and deploy it at the heroku.
<br>


* Github Link:  https://github.com/cjdw94/CS-5551-Project-4

<br><br>

## Services
* Here is the front-end code for catching data from the user. Read the image and parse them for later using.
<br>

![](https://github.com/cjdw94/CS-5551-Project-4/blob/master/image_2/4.png?raw=true)
<br>

* Using Ajax tech to retrieve prediction result in Json type and present at the front end
<br>

![](https://github.com/cjdw94/CS-5551-Project-4/blob/master/image_2/5.png?raw=true)
<br>

* Back-end part, image preprocessing, and fit the image data into the prepared model.
<br>

![](https://github.com/cjdw94/CS-5551-Project-4/blob/master/image_2/6.png?raw=true)
<br>

## Deployment

* Webpage outlook
* Outlook of the model selection page, it would be developed to a better UI in the final increment :)
<br>

![](https://github.com/cjdw94/CS-5551-Project-4/blob/master/image_2/1.png?raw=true)
<br>

* Uploading the User images
<br>

![](https://github.com/cjdw94/CS-5551-Project-4/blob/master/image_2/2.png?raw=true)
<br>


* Get the prediction result on the website
<br>

![](https://github.com/cjdw94/CS-5551-Project-4/blob/master/image_2/3.png?raw=true)
<br>



## Project Management

<br>

### Status report

<br>

* work completed:
    - Models deployment
    - Precise prediction result presented
    - Progress win
* Responsibilities
    - Tian and Khalid are focusing on the deep learning part (backend), Chen and Corey is working on the Frontend
    - Having met each week, Chen is documenting each scrum meeting's work.
* Time taken (#hours)
    - Fix time commitment for attending the team project meeting every week.
    - Discuss online for daily work.
* Work to be completed:
    - Finalize the whole project, deploy it on the heroku, rich a bit the UI design, bonus for adding model specification for specific cases.
    - Responsibility 
          - Leader Tian will finalise everything and distribute tasks
          - Khalid will give a deep head on UI development
          - Chen will assist Khalid
          - Corey will do the deployment on heroku.
    - It will be finished in 1-2 weeks.

<br><br><br>

