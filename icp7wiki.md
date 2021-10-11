# This task is about developing a MEAN stack application for Library Management.
## ICP 7
ICP GROUP 19
Name-- Anudeep reddy Thippireddy

email- atf9d@umsystem.edu

Partner details

Name-Rohith reddy chananagari prabhaker
Email- rcfkf@umsystem.edu

githublink-- https://github.com/anudeepreddythippireddy/icp1/tree/main/Webprogramming%20fall%202021/ICP7/Source

Video link-- https://youtu.be/R1cKE4oZUEo


## Database manodb connection:
First, install MongoDB on my local system and create a database where you want to store the data for your application. I have used the default local folder for storing the data.

Using MongoDB Compass, we can access the data and also apply CRUD operations directly from there. Steps to Connect:

Install MongoDB using https://www.mongodb.com/try/download/community
Follow the default steps to install
Open the MongoDB folder > Server > 4.4 > bin
Double click on mongod.exe to connect to the database -> Open the MongoDB Compass and enter the connection path that we use in our node(app.js). -> Click on connect and then we can see the DB and the collections.

![](https://github.com/anudeepreddythippireddy/icp1/blob/main/Webprogramming%20fall%202021/ICP7/Source/documents/Screenshot%20(202).png)
![](https://github.com/anudeepreddythippireddy/icp1/blob/main/Webprogramming%20fall%202021/ICP7/Source/documents/Screenshot%202021-10-10%20204222.png)
![](https://github.com/anudeepreddythippireddy/icp1/blob/main/Webprogramming%20fall%202021/ICP7/Source/documents/Screenshot%20(197).png)

Node js is a server-side scripting language and it provides a run time environment for the javascript. It is built using the Google chrome v8 engine, and it's powerful for server-side scripting.

The node is used to connect to the database and accepts all the requests one-by-one from a client and based on the path, the response is sent to the client.

Adding books is done using the details taken from the user and making an API call to add the book to the database.
![](https://github.com/anudeepreddythippireddy/icp1/blob/main/Webprogramming%20fall%202021/ICP7/Source/documents/Screenshot%20(203).png)
The details of the book are fetched on ngOnInit() lifecycle method and shown to the user and the user can edit the details and hit on save to update the details of that book.
![](https://github.com/anudeepreddythippireddy/icp1/blob/main/Webprogramming%20fall%202021/ICP7/Source/documents/Screenshot%20(204).png)

The output is as follows
![](https://github.com/anudeepreddythippireddy/icp1/blob/main/Webprogramming%20fall%202021/ICP7/Source/documents/Screenshot%20(199).png)
![](https://github.com/anudeepreddythippireddy/icp1/blob/main/Webprogramming%20fall%202021/ICP7/Source/documents/Screenshot%20(200).png)
![](https://github.com/anudeepreddythippireddy/icp1/blob/main/Webprogramming%20fall%202021/ICP7/Source/documents/Screenshot%20(201).png)