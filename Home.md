# Introduction

In this pandemic situation of the “COVID-19” virus, people are suffering from all over the world. Getting medical treatment in this severe situation is very difficult, especially for minors in Bangladesh. Because of the “COVID-19” virus, people cannot get in contact with other people and it is also increasing very fast. Finding blood in this pandemic situation is nearly impossible. Some too many people are looking for blood and, in this lockdown, reaching out to all of them is not possible right now. So, if we can help them by creating a Blood Bank Management System, an online-based application so that we can help everyone in time. 

# 1.1 Purpose

Blood Bank Management System is designed and suitable for several Blood Banks either operating as individuals’ organizations or part of organizations covering all blood banking processes from donor’s recruitment, donor management, mobile session component preparation, screening covering all tests, bloodstock inventory maintenance, patient registration, cross-matching, patient issues etc.
 
# 1.2 Intended Audience

Anybody can use this blood bank management system for donors as well as those who need blood e.g., Public, Hospitals, Blood Banks, etc.

# 1.3 Intended Use

The purpose of the blood bank management system is to simplify and automate the process of searching for blood in case of emergency and maintain the records of blood donors, recipients, blood donation programs and blood stocks in the bank.


# 1.4 Product Scope

This application is built in such a way that it suits all types of blood banks in future. so every effort is taken to implement this project in this blood bank, on successful implementation in this blood bank, we can target other blood banks in the city.
Main modules of the project: 

This project has the following modules, to manage all the requirements of the blood bank.

 
* Home
* About Us
* Donor Registration
* Stock Details
* Contact us
* Login-User/Admin (Signup)
* Donors blood cards generate
* Campaign.
* Recipient details.
* Payment Gateway.
 
 
# 1.5 Risk Definition

* Too many server requests are not controllable for the server.
* Too many users at the same time can cause server traffic.
 
 
 
# Chapter 2
# Overall Description
We are going to build a web-based application that will provide very useful medical services. This Blood Bank Management System Project has functionalities of enlisting blood givers and through which individuals requiring blood can look and contact them after donors are registered. This website gives highlights of the admin board through which the admin can contact all givers list, all blood banks needed during donations through admin. Additionally, this system has a contact page where all contact details are accessible if a blood emergency happens and the website is inaccessible.


# 2.1 User Classes and Characteristics
1. System Owner: The Blood Bank Management System.
2. System Users:
* Administrators: Has full privilege over the system's functions.
* Public: Can view the blood donation events and donate or can make requests for donation (Donor and Recipients fall under this category).

# 2.2 User Needs
Anybody can use this BBMS (Blood Bank Management System) to Donor as well as those who need blood e.g., Public, Hospitals, Blood Banks, etc.
* Routine blood transfusion;
* Transfusion for special requirements (for example, cytomegalovirus (CMV) seronegative blood, irradiated blood or antigen-negative blood);
* Emergency issue of blood;
* Management of returned and unused blood units.


# 2.3	 Operating Environment

The operating environment for the Blood Bank Management System is as listed below:
* Operating system: Any kind of OS which supports browsing.
* Database: MySQL
* Platform: Python, Django Framework.

# 2.4 Constraints

* We have to develop the application in Python language.
* The developed system must work in the client’s operating environment, which is Windows.
* We have to finish the project within 2 months.

# 2.5 Assumptions
* Users can read and write English.
* Users have devices that support internet service.
* Users have an internet connection.
* Users are familiar with web browsing and can interact with the website.

 
# Chapter 3

# Requirements

# 3.1 Functional Requirements

1. As a user<br>
I want to test my blood for blood donation to get an idea about any symptoms of the blood<br>
So that I can decide if I am eligible or not for blood donation.<br>
### Confirmation:
* User has to answer some questions in yes or no format regarding blood test.
* If any symptoms detected the system will alert the user for not giving the blood.
* If any symptoms are not detected the system will permit blood donation to the user.

2. As a user<br>
I want to login<br>
So that I can donate or get blood in case of an emergency.<br>
### Confirmation:
* The system will provide security features through username-password matching.
* The system will ask some security questions if the user logs in after more than 3 months (email confirmation, birth date confirmation, and contact number confirmation) to verify the user.
* The system will auto generate code for every login.

3. As a user<br>
I want to register as a donor.<br>
So that I can donate blood.<br>
### Confirmation:
* This System allows the healthy public to register as donors.
* The user has to put his/her Name, Gender, NID, Date of birth, Blood type, contact number, Email address, home address etc. to create an account.
* The system will send a notification through the user's email so that the user can be verified.
* After verifying the email of the user, it will show a message “Successfully Registered” to the user.

4.As a user<br>
I want to check the Bloodstock details.<br>
So that I can request blood.<br>
### Confirmation:
* Users can search specific blood by Blood group and donor’s address.
* Users can view all types of available bloodstock.
* Users can book blood depending on availability.




5.As a user<br>
I want a blood donation card.<br>
So that it will remind me until the next blood donation date if I want to donate blood for the next time.<br>
### Confirmation:

* Users can see the Last and next blood donation dates.
* User can also see the amount of blood he/she donated last time.

6.As a user<br> 
I want to join the blood donation campaign.<br>
So that the users can donate blood.<br>
### Confirmation:

* During a campaign, users can donate blood to the nearest blood donation campaign.
* User can contribute as a volunteer.

7.As a user<br>
I want to buy some blood for a patient, that's why I need to pay.<br>
### Confirmation: 

* Users can pay through bKash, Rocket, Visa Card, Nagad.
* Any failed transition user will be able to get a refund of his/her money securely. 


8.As a user<br>
In case of an emergency, I need blood. That's why I need to contact the blood bank.<br>

### Confirmation:

* Users can Contact any time via email, contact No (7/24hrs) with the blood bank.
* In case of emergency, the user can get blood as soon as possible (approximately 30 minutes) depending on the location.


# 3.2 Non-Functional Requirements
### Performance Requirements:

* The system must not accumulate high numbers of users without any fault.
* Response to any kind of interaction must take no longer than 3 seconds to appear on the screen.

### Security Requirements:

* The system will use a secure database.
* Normal users can just read or write information but they cannot edit or modify existing information.

### Error Handling:

* OS must handle expected or unexpected errors in ways that prevent loss in information and long downtime period.

### Safety Requirements:

* System use must not cause any harm to human users.



# Appendix A
## Glossary
<h3>SRS</h3>A software requirements specification (SRS) is a description of a software system to be developed. The software requirements specification lays out functional and non-functional requirements, and it may include a set of use cases that describe user interactions that the software must provide to the user for perfect interaction.<br>

<h3>NID</h3><br>The National Identity Card (NID) is a compulsory identity document issued to every Bangladeshi citizen upon turning 18 years of age. The NID is a government-issued photo ID just like the Bangladeshi Driver’s license, which is also a bio-metric, microchip embedded, smart identity card. The NID is required by Bangladeshi citizens for multiple essential public services, such as obtaining utility connections, as well as private services, such as opening bank accounts, in Bangladesh.