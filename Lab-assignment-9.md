# Name: Mamatha Chekuti
### ClassID: 11
### Team No: 13

### Questions:
Using Node.js Express Framework, complete the following tasks.
1. Create a Private REST service that is Mashup of at least two public REST services. 
2. Use this private web service in your web/mobile/hybrid application
3. Try to use a different web service and create some good use case 
4. Application should have good UI/UX.


The two public REST services used are:
* Clarifai
* Uclassify

### The first REST services:

The server.js successfully running

![](https://github.com/mamathachekuti/lab-assignments/blob/master/Assignment_9/Documentation/running%20program.JPG)

On executing the server.js file the following file is seen:

![](https://github.com/mamathachekuti/lab-assignments/blob/master/Assignment_9/Documentation/1.JPG)

Clarifai API key will take the input image url and classify it according to the topics related to it such as the image is whether related to humans, sports, personality description and so on as below.First, Change the path to the file you want to run and enter the image Address in the placeholder. click on get tags:

![](https://github.com/mamathachekuti/lab-assignments/blob/master/Assignment_9/Documentation/home%20page.JPG)

On entering the image URL, the following result is displayed:

![](https://github.com/mamathachekuti/lab-assignments/blob/master/Assignment_9/Documentation/pictice%20with%20tags.JPG)


### The second REST service:Uclassify

 Uclassify REST services is used in which it will analyse the Gender Based on your input. As the output from the above code will return keywords related to the image and this Uclassifier will be analyzing the category whether it is a female or male.

The output from this REST service will be the JSON data and this need to be changed. This can be done by using the additional Plugin " Cross origin resource sharing". We have to enable it by the following way to get the output.

![](https://github.com/mamathachekuti/lab-assignments/blob/master/Assignment_9/Documentation/enabling.JPG)

For the given input the output is as follows:

![](https://github.com/mamathachekuti/lab-assignments/blob/master/Assignment_9/Documentation/gender1.JPG)

Another input is taken which gives the following output:

![](https://github.com/mamathachekuti/lab-assignments/blob/master/Assignment_9/Documentation/gender3.JPG)

Taking another input gives the corresponding output:

![](https://github.com/mamathachekuti/lab-assignments/blob/master/Assignment_9/Documentation/gender4.JPG)