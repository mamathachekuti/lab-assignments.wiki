# Name:Mamatha Chekuti
## Class ID: 11
## Team No: 13

### Question:Extend your application created in Lab tutorial 7 with the following:
* Use at least one cordova plugin related to the project  
* Use Yslow to analyse the performance of all the htmls 
* Deploy the application to the android device

A hybrid has been created with OMDB and text to speech API while cordova plugin has been implemented with GeoLocation.

The main page consists of login and register buttons.

![](https://github.com/mamathachekuti/lab-assignments/blob/master/Assignment_8/documents/welcome.png)

On clicking the register button the user is redirected to the registration page where the user enters the details, On successfull registration the user on clicking the login button the user is redirected to the login page page in which the user uses their credentials to login and the firebase is updated with the new registered user details than that of login date.

![](https://github.com/mamathachekuti/lab-assignments/blob/master/Assignment_8/documents/registration.png)


![](https://github.com/mamathachekuti/lab-assignments/blob/master/Assignment_8/documents/login%20without%20details.png)


![](https://github.com/mamathachekuti/lab-assignments/blob/master/Assignment_8/documents/login.png)


![](https://github.com/mamathachekuti/lab-assignments/blob/master/Assignment_8/documents/firebase.JPG)


The user is redirected to the home page in which the user enters the movie name. The movie name along with the details is displayed (OMDB api) and it is also pronounced (text to speech API)

![](https://github.com/mamathachekuti/lab-assignments/blob/master/Assignment_8/documents/output%20of%20movie.png)


On clicking "Hear Soundtracks" user can listen to the songs of that particular movie and the movie can also be purchased from online by selecting "Buy this movie". 

![](https://github.com/mamathachekuti/lab-assignments/blob/master/Assignment_8/documents/output2a.png)


![](https://github.com/mamathachekuti/lab-assignments/blob/master/Assignment_8/documents/Output2b.png)


On clicking on "Get Location" user can get their current location using Geolocation cordova plugin.


![](https://github.com/mamathachekuti/lab-assignments/blob/master/Assignment_8/documents/output%20with%20loc.PNG)

The current location of the user is acquired

![](https://github.com/mamathachekuti/lab-assignments/blob/master/Assignment_8/documents/map.JPG) 

A performance testing has been implemented using yslow:

Welcome page:

![](https://github.com/mamathachekuti/lab-assignments/blob/master/Assignment_8/documents/welcome%20yslow.png)

Registration page:

![](https://github.com/mamathachekuti/lab-assignments/blob/master/Assignment_8/documents/regis%20yslow.png)


Login page:

![](https://github.com/mamathachekuti/lab-assignments/blob/master/Assignment_8/documents/login%20yslow.png)


Home page:

![](https://github.com/mamathachekuti/lab-assignments/blob/master/Assignment_8/documents/Screenshot%20(398).png)


![](https://github.com/mamathachekuti/lab-assignments/blob/master/Assignment_8/documents/Screenshot%20(414)%20(1).png)










 