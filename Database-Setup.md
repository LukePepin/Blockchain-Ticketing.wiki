Initial Setup for MySQL and the Users, Tickets, Events tables where users foreigners tickets and tickets foreign events:


Go here and download the latest version, the one with 2.1M Downloads is fine:
https://dev.mysql.com/downloads/installer/

You can stick with the default options but choose a password because we need it to connect to the DB after installation. After finishing it’s installed but to access you have to add it to Path.

To access mysql through your terminals you have to add it to your Path in systems Environment Variables. Find it by typing “env” in windows search. The Environment Variables will be accessible in the Advanced tab and on the bottom right. Add route to the mysql.exe folder

![image](https://github.com/user-attachments/assets/49260a7e-dc80-40fb-a90e-82aaec712dfe)

![image](https://github.com/user-attachments/assets/d04c58c0-8f88-4131-a51d-7d59e1d4f69a)

![image](https://github.com/user-attachments/assets/18ae9a19-fd4c-4fc9-8d5d-6142275de8b1)


So after getting that done you can access it in your terminal. 

![image](https://github.com/user-attachments/assets/95842816-00ad-4eaa-a4dc-d79d6b19cd80)

We are going to create the database in the terminal but we can access it using VsCode later.
CREATE DATABASE blockchainticketing;

![image](https://github.com/user-attachments/assets/3b5dea43-7b69-466e-a4b2-40f6a9fa6106)

Download these two extensions on VsCode: SQLTools and SQLTools MySQL/MariaDB/TiDB
After you should see the SQL Tools on the left side and click Add New Connection and choose MySQL

![image](https://github.com/user-attachments/assets/f411d2d0-dac4-4073-9163-58a9c0a8345d)

You can choose whatever for these except Connect using, server address, username.
Connection name is the name of the connection from the database you created and vscode I believe. Connection passes through this to give access. Use the name of the database you created as the database and now we can access the database.

![image](https://github.com/user-attachments/assets/99bbc901-5bca-4c6c-801c-37906467fdac)

We are now connected and we can create the different tables such as user, tickets, events. I only created users the tickets and events so far

This code here in the sql session 
```
-- Users can own many Tickets and the Tickets belong to one Event.
-- @block
CREATE TABLE Users(
    netId VARCHAR(255) PRIMARY KEY,
    privilege INT
    pointTotal INT
);


-- @block
CREATE TABLE Events (
    eventId INT PRIMARY KEY AUTO_INCREMENT,
    eventName VARCHAR(255),
    eventDate DATETIME,
    totalTickets INT, -- the cap/limit for tickets per event.
    eventLocation VARCHAR(255),
    ticketsOpen DATETIME -- the date the tickets are first available to claim
);


-- @block
SHOW TABLES;
```