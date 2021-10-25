## WIKI FOR ICP 8

## ICP 8

*  ICP Group 19
* Name : Anudeep reddy Thippireddy
* Email : atf9d@umsystem.edu

## My partner 

* Partner Name : Rohith reddy Chananagari Prabhakar
* Partner Email: rcfkfm@umsystem.edu
* Partner Repository: https://github.com/UMKC-APL-WebMobileProgramming/ICP8-Rohit998

## My Report ,Source code and video links :

* Github Link: [PRIVATE REPO](https://github.com/UMKC-APL-WebMobileProgramming/ICP8-anudeepreddythippireddy)

* Video Link: [VIDEO](https://umsystem.hosted.panopto.com/Panopto/Pages/Viewer.aspx?id=694fd884-8733-4312-a6c8-adcc00c15471)

* Wiki Link: [wiki link](https://github.com/anudeepreddythippireddy/icp1/wiki/icp8-wiki)

<br>
<br>

### Developing simple login applications for android
<br>
Following URL works as guide for installing Android Studio <br>
Install Android Studio [Android Studio](https://developer.android.com/studio/index.html)
<br>


### Task-01
For the task1 i have Created a basic login applicationCreate the 'Login' button on the login screen When clicked on the 'Login' button, the screen should navigate to the welcome screen if the login credentials are valid. Otherwise, the app should display an appropriate message to the user.Create the 'LOGOUT' button on the welcome screen.When clicked on the 'LOGOUT' button, the screen should navigate to the login screen 




*Code Snippets:* <br>

here following snippet shows where to give permissions to enable internet in AndroidManifest.xml and also to link up the navigation page to the main page.
![](https://github.com/UMKC-APL-WebMobileProgramming/ICP8-anudeepreddythippireddy/blob/main/Documentation/Screen%20Shot%202021-10-25%20at%201.05.50%20PM.png)

Following code snippet refers to the MainActivity.java where the we have written the logic. i.e, to navigate to the next page when Login button is clicked after entering the correct credentials.![](https://github.com/UMKC-APL-WebMobileProgramming/ICP8-anudeepreddythippireddy/blob/main/Documentation/firstimage%20.png)

Following code snippet refers to the NewActivity.java where this contains the logic for the second page which will be navigated by user once after clicking login page. This contains logic to logout from the account.!![](https://github.com/UMKC-APL-WebMobileProgramming/ICP8-anudeepreddythippireddy/blob/main/Documentation/secondimage.png)

Following code snippet displays the layout design of the main page. Here, we can edit all the properties of the html components like button, textbox, textfield, etc., As this task belongs to login activity, we will have an option to select the "Login Activity" page layout while creating new application. However, there will be only few default page layouts which are generally used in android applications.![](https://github.com/UMKC-APL-WebMobileProgramming/ICP8-anudeepreddythippireddy/blob/main/Documentation/fourth.png)

Following page is related to "new_activity" page where we have setup for navigation when user logins with correct credentials.![](https://github.com/UMKC-APL-WebMobileProgramming/ICP8-anudeepreddythippireddy/blob/main/Documentation/fifth.png)
### Output Screens of Mobile Application
Following image displays the initial login page without credentials
![](https://github.com/UMKC-APL-WebMobileProgramming/ICP8-anudeepreddythippireddy/blob/main/Documentation/sixth.png)
Following image displays the login page when credentials entered
![](https://github.com/UMKC-APL-WebMobileProgramming/ICP8-anudeepreddythippireddy/blob/main/Documentation/seventh.png)
Following image displays the navigated page once after entering correct login credentials and clicking LOGIN button. This page displays *Login Successful* message.
![](https://github.com/UMKC-APL-WebMobileProgramming/ICP8-anudeepreddythippireddy/blob/main/Documentation/eight.png)
Following page displays the initial login page when LOGOUT button is clicked.
![](https://github.com/UMKC-APL-WebMobileProgramming/ICP8-anudeepreddythippireddy/blob/main/Documentation/NINTH.png)