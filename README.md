Garbage Management System

A role-based full-stack web application designed to streamline urban waste collection and management.
This project enables Admins, Drivers, and Users to interact through dedicated portals with dynamic dashboards and real-time updates.

 Features
 Admin Portal

Manage Users, Drivers, Complaints, and Reports

Monitor Bin status (filled/empty) and collection schedules

Add, update, and delete static content dynamically

View system analytics and logs

 Driver Portal

Access assigned routes and bins

Update bin collection status in real time

View daily tasks and schedules

User Portal

Register and log complaints about uncollected garbage

Track complaint status and response time

View collection schedules and notifications

Tech Stack
Category	Technologies Used
Frontend	HTML, CSS, JavaScript, Bootstrap
Backend	Core PHP
Database	MySQL
Server	Apache (XAMPP / LAMP)
⚙️ Installation & Setup
Prerequisites

PHP >= 7.4

MySQL

XAMPP / LAMP server environment

Web browser (Chrome, Firefox, etc.)

Steps

Clone this repository:

git clone https://github.com/your-MdSajjad08/garbage-management-system.git


Move the project folder to your local server directory:

htdocs/garbage-management-system


Create a database named garbage_management in phpMyAdmin.

Import the SQL file located in the database/ folder.

Update the database credentials in config.php:

$conn = mysqli_connect("localhost", "root", "", "garbage_management");


Run the application in your browser:

http://localhost/garbage-management-system/

🔐 User Roles & Demo Credentials
Role	Username	Password

Admin	admin@gmail.com =	admin
Password = password

Driver	driver@gmail.com
	driver123
User	user@gmail.com
	user123

 Future Enhancements

Integration with IoT sensors for real-time bin monitoring

Mobile app for users and drivers

Notification system via SMS/Email

Data analytics dashboard for waste tracking

Contributing

Contributions are always welcome!
To contribute:

Fork the repository

Create a new branch 

Commit your changes

Submit a pull request
