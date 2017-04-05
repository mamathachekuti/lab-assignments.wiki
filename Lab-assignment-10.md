## Name: Mamatha Chekuti

## Class ID: 11

## Team Number: 13

### Questions:

1. Create REST services for CRUD operation in MongoDB

2. Use this REST services and create Web Application which should have following features:

   • User can sign up or login

   • After signup/login, in next page display all the users and details ofuser

   • Provide options for update	or delete user data

3. Deploy your application on to Amazon	instance and share

### Software Tools Used:

Amazon Web Services, MongoDB, Webstorm, Node.JS, Html, CSS

### Main Objective and Description:

* This application is mainly to perform CRUD operations in Mongo DB with REST Service. 

* Application contains Login page where the Admin has to login with valid details. After login list of students are fetched from Mongo DB and displayed on Home Screen. Admin can also add new student details. 

* Apart from this admin can update the student details and can delete the existing student. 

* This application is deployed in Amazon AWS with WAR file given below. 

RAR FILE: https://github.com/mamathachekuti/lab-assignments/blob/master/Assignment_10/source/MongoRestApplication.zip

Once the application is deployed successfully in AWS a link is generated. Through which any one can access to the application.

![](https://github.com/mamathachekuti/lab-assignments/blob/master/Assignment_10/documentation/aws1.GIF)


![](https://github.com/mamathachekuti/lab-assignments/blob/master/Assignment_10/documentation/aws.GIF)


![](https://github.com/mamathachekuti/lab-assignments/blob/master/Assignment_10/documentation/aws2.GIF)


### ADMIN LOGIN SCREEN:

* LOGIN PAGE

![](https://github.com/mamathachekuti/lab-assignments/blob/master/Assignment_10/documentation/final%20login.JPG)


* ### LOGIN PAGE WITH VALID DETAILS:

![](https://github.com/mamathachekuti/lab-assignments/blob/master/Assignment_10/documentation/login%20details.JPG)

Initially the connection is made to MongoDB by specifying the respective Collection Name.(Mongo URL: mongodb://user1:user1@ds151450.mlab.com:51450/database1). If there are no details then null values are displayed in Home screen.Once admin is logged in successfully, the admin can view student details which are fetched from MongoDB.

### DATABASE SETUP:

To add student details, admin has to successfully login to the application. The admin has to enter student details and on submission of the form, the details are stored in Mongo DB and the same is displayed in Home screen

### Registering student details:

Student 1:

![](https://github.com/mamathachekuti/lab-assignments/blob/master/Assignment_10/documentation/registering.JPG)

Details stored in MONGODB:

![](https://github.com/mamathachekuti/lab-assignments/blob/master/Assignment_10/documentation/with%201%20registeration.JPG)

### Registeration of another Student:

![](https://github.com/mamathachekuti/lab-assignments/blob/master/Assignment_10/documentation/2nd%20registering.JPG)

MONGODB of two students added:

![](https://github.com/mamathachekuti/lab-assignments/blob/master/Assignment_10/documentation/user%202%20mlab.JPG)

Home Screen to view the details of the additional students on clicking "VIEW DETAILS"

![](https://github.com/mamathachekuti/lab-assignments/blob/master/Assignment_10/documentation/home%20with%20added%20users.JPG)

### DELETION:

The admin can delete the student from the Home Screen and the result is reflected in MONGODB and home screen as well.

![](https://github.com/mamathachekuti/lab-assignments/blob/master/Assignment_10/documentation/to%20delete.JPG)

Output on clicking "delete"

![](https://github.com/mamathachekuti/lab-assignments/blob/master/Assignment_10/documentation/success%20deletion.JPG)

On successfull deletion:

![](https://github.com/mamathachekuti/lab-assignments/blob/master/Assignment_10/documentation/after%20deletion.JPG)

### UPDATION:

One of the student name is updated i.e saisena named is changed to sai.

![](https://github.com/mamathachekuti/lab-assignments/blob/master/Assignment_10/documentation/update%20information.JPG)

On successfull updation: 

![](https://github.com/mamathachekuti/lab-assignments/blob/master/Assignment_10/documentation/updated.JPG)

### AMAZON URL:

 URL: Sample-env-1.niarpy8vve.us-west-2.elasticbeanstalk.com 

### REFERENCES:

http://stackoverflow.com

https://mlab.com

https://aws.amazon.com/










