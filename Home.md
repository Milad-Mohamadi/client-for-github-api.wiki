# **AngularJS assignment**

**Its target is to implement some features of GitHub Using GitHub API including:**

1.  Authentication
2.  Observe and search each user’s repositories list
3.  Providing the possibility of filtering each person’s projects based on the repository type such as public, private, fork, and etc.   
4.  the possibility of searching all GitHub   
5.  Observing project details in the above-mentioned parts including the number of fork, watch, and language    
6.  The possibility of forking a project    
7.  The possibility of creating and observing the issue for projects having the capability    
8.  Creating gist for each user and seeing it    
9.  Implementing a bilingual login page(English and Persian)

**AngularJS V1.7.9 is used for developing this project. The project script part is implemented with ES6. BOOTSTRAP and SASS V4.4.1 is used to style HTML pages.**
 

# **Getting Started**

To get started you can simply clone the angularJS-assignment repository and install the dependencies.

## Prerequisites

### Install Node.js
 In order to install dependencies (such as the test tools and AngularJS itself) and run the preconfigured local web server, you will also need [Node.js v6+](https://nodejs.org/).

Check the version of Node.js that you have installed by running the following command:

    node --version

### Install Git
need git to clone the angular-seed repository. You can get git from [here](https://git-scm.com/).

Clone the angularJS-assignment repository using git:

    git clone https://github.com/lococoder1101/angularjs-assignment.git

    cd angularjs-assignment

## **Install Dependencies**

     npm install 

 to install project dependencies.
## Run the Application
**You can simply do:**

    npm start

and then  Navigate to [http://127.0.0.1:8080/](http://127.0.0.1:8080/)

## **Build**


    npm run build
    
to build the project. The build artifacts will be stored in the dist/ directory.

## **Run project on IP**

After connecting to GitHub API I realized that my Postman request was successful and I get a response with 201 status but while an Ajax call running from the web the server denied my request so that using [http://localhost/](http://localhost/)[:8080](http://127.0.0.1:8080/) was impossible. So the project is set to run with IP in web pack config.

If 8080 port is reserved on your system, you can change your port in dev server block in webpack.conig.js.

## ****Authentication****
**GitHub is using two methods for authentication:**

One of them is using **OAuth Authorizations API**.
Developers have to set something in their GitHub including setting web address and redirecting address and etc Until they receive a client ID and secret ID and then by using these obtain the access token. They have to send this token in each request header.

The other method is using username and password but **Password authentication to the API** will be removed on November 13, 2020. The importance of the technical part and lack of time made me use this method.
In this method username and password is sent with base64 format in the request header,  then token and username are stored in the cookie.

## ****Repositories:****
-   The main page users see after login is their repository list
-   In this page, the possibility of searching in repositories and filtering them base on type is provided    
-   The users can find useful information such as the number of forks, watch and descriptions and etc.    
-   They can see user information In the sidebar.    
-   By clicking on each project they’re also able to observe and track projects files and directories    
-   They can search entire GitHub and creat issues for them (if it’s possible), or fork them
## ******Gist**:****

If it’s needed The users can store, see, and edit their files On the Gists page. In this version, just one file can be attached to each gist.