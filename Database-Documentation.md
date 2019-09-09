# Database Instructions

**We are using mySQL database in our project. Follow the steps given below for the installation and configuration**

- First Install the mySQL community edition along with the workbench from the following link.
https://dev.mysql.com/downloads/

- Create an instance with a user credential and make sure to set the password policy to Standard (Otherwise you might have issues with the backend api)

- Creating a schema is easy, Open the mySQL workbench and in the left panel, just right click and create schema.

![](https://github.com/tejavictory/GDP-Team-2/raw/master/Database%20Documentation/Schema.jpg)

- For database authentication, you might need to change the content in the .env file (You must create this yourself since it won't be available on the repo.)

- We are actually seeding the data with fake information using a faker module. In order to change the seed data, you need to modify the content in the factory js and the seed files in the seeds folder. After its done, just use the command "adonis seed". That will seed the tables with the data.
