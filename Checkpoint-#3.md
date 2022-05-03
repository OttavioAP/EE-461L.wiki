R3-1 Describe how the app is scalable across all aspects of the project.

The app is scalable across all three aspects of the project: database, backend, and frontend UI.

For database, we currently have three collections: there are hardware sets, projects and users. For hardware sets, there are two documents, and each one contains information about the capabity and availability of the hardware type. If we want to expand the application and have more hardware types in the future, we can add documents that contains the basic information of the new hardware in the hardware sets collection. If we want to contain more information about each hardware set, we can add more attributes in each document. In the project collection, it currently contains all the projects that are created by users. Each document has attributes such as project name, project description, project ID, hardware set 1 and hardware 2. If we wish to add more information about each project, we can add the corresponding attributes under each project document. For example, we can also store the project creation time, last modified time, and also the creator of the project by storing the user id. For users collection, we store information about all of the users that has been registered within our application. Currently, we only store the encoded username and password. However, if we wish to store more information about each user, we can add more attributes under each user document as well. For example, we can store an array under each user for all of the projects that he/she has joined.

For backend, we currently organized all of our backend APIs in a single file called app.py. It handles the connection to the database, and all of the requests routes that come from the frontend. It currently contains 10 APIs that cover all the essential functionality of the entire application. It is scalable since we can add more API calls to fullfill any new functionalities that we wish to provide for the user. For example, one of the function we can add is to allow users to have a certain amount of credits to spend on hardware resources, as well as viewing how much credits they have used. We first need to add a new attribute under user document called total credits left, and give it an initial value in the database. Then we need to add a couple of backend APIs to actually implement the functionality. One of such API can be a GET request so it uses that specific user’s user id, search in the database and return the fetched credit amount. Another API can be a POST request so everytime users allocate some hardware resources, it needs to go to the database and update that user’s credit by subtracting the allocated amount. 

For frontend UI, we currently have four pages: login page that allows users to login and register, main page that displays all the projects and form for project creation, project page that allows users to allocate hardware for that project, as well as a dataset page which displays a list of fetched dataset with their metadata and download link. Each page’s code is organized in their corresponding folder that contains a js file and a css file, and the routing is set in the routes.js. In the future, if we wish to add more pages other than the current existing four page, we can set the route to that page in routes.js, and create a new folder in the frontend folder to include the page implementation code. For styling of the frontend page, we utiliza a package called react-bootstrap. Some of the components that are used often in the application are form, button, table, navbar. If the stakeholder wish to modify the look and the feel of the application, they are free to select any component from the react-bootstrap library. For each component, there are also a wide range of style they can choose from. For example, the form component we used in our application is the most basic one. User can add a disable boolean attribute on an input to prevent user interactionp. If the user wish to add more input textbox in the form, they can achieve it by adding more <Form.Label> and <Form.Text>. Another example is if user wished to change the color or the feel of the application, they can provide their own css file to modify the style of the interface; or they can just use the convenient react-bootstrap library to select different style by using the variant attribute.


R3-2: User documentation. 
Welcome to Our Project Management Website!
1. Sign up or log in.
a) New user needs to sign up to use our system. User should type in the username and password  and click on “Register”.
 
After user successfully registered, a message should pop out.

b) Now, user can log in by clicking “Log in”.
 
c) Returning users can simply log in to their account to continue with our system. An error message would pop out if either the username or the password is incorrect.

2. Create new projects.
a) User would be able to create new projects on the “Main” page. Project name, description and project ID are required when creating a new project.
 
After user successfully creates a new project, a message would pop out.
 
b) By clicking on “Show Existing Project”, user can see a list of projects. User needs to click “Join” to join in at least one of the projects before working on it. 
	
c) The availability of each hardware set is shown at the top of the project page. The amount of each hardware set allocated by this project is also shown.
 
d) Users can enter the amount and click on “check out” or “check in” to get or give back the hardware pieces they need.
 	
		A message would pop out if user successfully check out the hardware pieces.
 
Warning: User cannot check out the amount more than the hardware set availability. Check in more than the amount allocated by the project is also not allowed. A warning would pop out if user try to do either of those.
 
e) By clicking the “Back to Main Page”, user can go back to the main page.

3. Download datasets.
a) User can visit the datasets page by clicking “Datasets” on the top of each page. The datasets page contains five different datasets.
 
b) Each dataset has a short description, and user can visit the original dataset website by clicking on the link listed in the table.
 
c) User can easily download the data sheet as a zip folder by clicking on the “Download Dataset” button.

4. Log out. User can easily log out by clicking the “Log out” on the top of each page.
 
User should still be able to log in with the correct username and password next time.
 
R3 - 3: Demonstrate test coverage (unit tests for JavaScript and Python code)

Manual testing was our primary means of testing since we had not covered python testing at the time of working on checkpoint 2.

The encryption function was tested manually by observing our MongoDB server via MongoDB Compass as shown below:



As you can see, information such as username and password are all encrypted. We then took this information and ran it outside of the application to test the decryption process. This is simple to do in any IDE (Jupyter Notebook, VS Code, etc.) as shown below:



This is but one example, but we did similarly with many of the other python functions used in our application in order to make sure we had working methods before app deployment. The homework specifically was a great resource for such testing as it had very applicable information for the final assignment.

To expand upon this idea with the information we have learned since, it would be worthwhile in the future to integrate our test functions directly into the application. Given the above example, this is easily implemented by comparing our user-input to the decrypted string we fetch from the MongoDB Compass server. If they do not align then we know something in our program has failed and we can show a corresponding output.

When we were not testing functions outside of the application, we often tested on the local machine to make sure that outputs were correct. Simple examples of this included running many test cases on the login page including trying to login with a nonexistent user, or incorrect user information. For example, if I try to login using the user information shown above (username: “abby”, password: “password”) but I misspell the username, we can see corresponding proper output:



In this example, since the username is spelled wrong, the application recognizes that there is not user “abbyy” within the MongoDB server and therefore the user does not exist. If we instead input the password incorrectly we also get correct corresponding outputs, as shown below.



This was a good means of unit testing our functions as within the application it was quick and easy to see if an output was incorrect. We used extensive tests to make sure that all outputs aligned with proper functionality before deployment on heroku.

This was an especially effective strategy for our hardware set information as we could look at how MongoDB responded to user commands in real-time.

For example, right now we can see the availability of both hardware sets via the MongoDB Compass.



But if we create a new project and allocate, for example, 5 hardware sets from each we can see that update on both the MongoDB Compass and application! 


We can also for example test features that should give the user an error prompt such as trying to check out more than the available amount of hardware sets.



We also use a software called Postman to ensure all of our backend APIs are returning the correct status code, the correct form of response and the correct interaction with database. For example, for our “/createproject” API, we first provide our request body with all the information in json format, and then we send the request on postman and verify if we get a response back in json format and a return status code of 200. We did this for every single APIs to ensure they are working correctly before we connect them with the frontend.


R4 Continuous improvement. Describe how your team used concepts of refactoring to improve the code since completion of Phase2.

Throughout our development of our project, the concepts of refactoring were used to improve code readability and structuring without affecting functionality. After the completion of an independent block or section of code, our team worked to refactor while integrating this new code into the main body of code for our project.

Key aspects of our refactoring approach are as follows:

Separating our frontend code into multiple files according to which page of the website it corresponds to.

As seen in the image above, we have separate folders for the Datasets page, the Login page, the Main page, and the Projects page. Inside each of these folders are the JavaScript and CSS files related to that page. This subdivision of one monolithic file into many smaller ones helped with code readability and made it easier to edit the pages individually. 

Ensuring that code style was clean and consistent throughout all files.

As part of our refactoring efforts, we cleaned up our files by instating a clean style that had a high level of readability. This style ensures that braces, indentation, and spacing are all used with purpose and confusion is minimized.


Information-focused variable and function names.
 

We ensured that all of our variable names reflected exactly what data they were storing, and all of our function names reflected exactly what they were doing.


Although we did use the methodology of refactoring along the way, there is still much more that could be done. Some of our files are still slightly large compared to others, and some form of further subdivision might help to make things even clearer for anyone looking at or editing the codebase in the future. In addition, comments are relatively sparse in our code, and an inclusion of at least one comment per function would help drastically with readability and editability.
