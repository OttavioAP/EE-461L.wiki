## R1-1: Project Plan. 

The team name is Wormipedes, and our team members are Tyler Ferrari, Ottavio Peruzzi, Qingyang(Abby) Hu, Anjie Shen, and Bilal Quraishi. We decided to use JIRA to track our progress, GIT to collaborate on the implementation, Google Drive to document additional information. We break down our checkpoint 1 tasks into four subtasks: project plan(3 story points), features onboard(6 story points), high-level sketch(3 story points), and choice of tools and approach(4 story points). We decided to use tools we learned during the class, such as Python, React.js, MongoDB, PyTest, Heroku Cloud Deploy.

Here is our JIRA Board link:
https://wormipedes.atlassian.net/jira/software/projects/HSP/boards/1

## R1-2: All Features on board. 

1. User Story

Part 1: Login/Register
* As a user, I want to be navigated to a log-in page where in the center of the screen I am able to enter both a user-id and password to log in to my account.
* As a new user, I want to be able to click on a “create new account” button located below the log-in credentials on the log-in page.
* As a new user who has clicked on the “create new account button” I want to be greeted with a pop-up that allows me to enter a new user-id and password for which my account will be given upon creation. I would also like this pop-up to have a “finalize new account” button so that I may finalize the creation of my account
* As a new user who has just created an account, I want to log in to my new account by entering my recently created user-id and password into the log-in page and clicking a “log-in button” near the center of the page
* As a returning user, I want to be able to log in to my existing account by entering my user-id and password into the log-in page and clicking a “log-in button” near the center of the page
* As a user who has just logged in, I would like to be navigated to a home page from which I can navigate through the website
* As a user, I would like a button on the log-in page labeled “forgot my password” which would navigate me to a page where I may use email verification to receive my old password or create a new one (optional)
* As a user, I would like to be told in red text below the log-in information boxes if the user-id / password I have entered is not correct (ie does not exist within the database of signed-up users) so that I am not confused if I am not logged into my account
* As a user, I would like a loading icon on all of the buttons so that I may know if my inputs are going through
* As a user, I would like my password to be displayed as ‘*’ symbols so that somewhat looking at my computer screen does not see my password
* As a user, I would like a button below the password entry box labeled “show password” which would allow me to toggle the visibility of my password on the log-in page (change from ‘*’ to the actual character and vice-versa)

Part 2: Project creation and view
* As a user, I want to have a home page that allows me to navigate through the website using various tabs at the top of the page including (but not limited to) “account information”, “existing projects”, “help”, “home” tabs
* As a user, I want to have a "create new project" button visible on the home and existing project page which, when clicked will create a pop-up where I might enter the credentials of my new project
* As a user who has clicked the create new project button, I want to be able to see the name of the project in the top-left corner of the resulting pop-up which is initialized to ‘Untitled Project’ which I may change
* As a user who has clicked the create new project button, I want to be able to decide and assign the capacity of hardware sets that shall be available for my new project, this should be done via an input box where users must put a positive number of hardware sets near the top of the pop-up
* As a user, I want to be informed with a popup if any details I provide while creating a new project are invalid or need to be changed as well as what the detail that needs to be changed is
* As a user, I want to be able to open an existing project and edit its hardware allocations through a clean and easy-to-use interface
* As a user, I want to be able to see all of my existing projects and be able to access and edit any of them
* As a user, I want to be able to delete any of my projects and be notified of any errors that occur while trying to do this (optional)
* As a user, I want my projects to only be able to be deleted or modified by me (and possibly others who I have granted project access)

Part 3: Hardware sets
* As a user, I want to be able to clearly see the most up-to-date total capacity and current availability for HW1 and HW2
* As a user, I want to be able to view the amount of HW1/HW2 that I currently have checked out, and be given the option to check in all or some of what I have checked out.
* As a user, I would like to be able to view how many credits I have used on hardware resources and view my current balance (optional)
* As a user, I would like to check out some amount of both HW1 and HW2 at the same time if available
* As a user, I want to be able to specify the amount of HW1/HW2 that I want to check out, and I want to be notified if the amount I want is unavailable

Part 4: Datasets
* As a user, I want to be able to access some public datasets if I want -> display area (text) which shows a bulleted list of datasets available on the public dataset (link+metadata/description)
* As a user, I want to see the public datasets listed as a bulleted list
* As a user, I wish I can go directly to those public datasets through the links provided for more information
* As a user, I would like to see a description of each dataset just next to it
* As a user, I would like to view metadata for each dataset, like file size and other useful information
* As a user, I would like to have the option to download the datasets I want

Part 5: Logout
* As an existing user, I want to be able to log out of my account easily, through the press of a button in the top right corner of the webpage
* As an existing user, I want to be notified that I have successfully logged out after logging out of my account
* As a returning user, I want to be able to log in again using the same center login area described above in Part 1
* As a user, I want to be sure that my username and password won’t be visible to others accessing the site from the same computer after I log out
* As a user, I want to make sure my password is saved and secured (by encrypting) after logging out


2. Technical debt
At the start of the project when you do not have any code, there will be no technical debt.

3. Research items
MongoDB
https://docs.mongodb.com/manual/tutorial/getting-started/

Jest
https://jestjs.io/docs/getting-started

React.js
https://reactjs.org/tutorial/tutorial.html

Python Flask
Python Flask Tutorial: Full-Featured Web App Part 1 - Getting Started
https://www.digitalocean.com/community/tutorials/how-to-make-a-web-application-using-flask-in-python-3

Heroku
https://devcenter.heroku.com/start

Some public datasets we may use in our projects
www.physionet.org
www.deepsig.ai
www.genesys-lab.org

## R1-3: High-level sketch.
![image](https://user-images.githubusercontent.com/43937633/154166908-f48bcba8-27a3-48b1-9d3c-f7bfc2691bea.png)



## R1-4: Choice of tools and approach 
1. Choice of tools
Programming language: Python
Database: MongoDB
Testing: Jest
Frontend: React.js
Backend: Flask
Cloud Deployment: Heroku
2. Approach (Implementation Delegation)
Database: Ottavio
Backend: Tyler & Anjie
Frontend: Bilal & Abby

We are familiar with our own individual IDE programs and will be collaborating through GitHub. We will also be meeting both in person and using discord. 
