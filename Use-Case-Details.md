# Title: Login

## Actor:Admin,User,Donor
## Scenario:

* Admin can view the login page.
* User can view the login page.
* Donors can view the login page.
## Exception: 
* Handling unregistered users & redirecting them to the register page.
## Precondition:
* Admin has a device with internet connectivity.
* Users have a device with internet connectivity.
* Donors have a device with internet connectivity.
* Admin are registered.
* Users are registered.
* Donors are registered.
## Postcondition:
* Successful: Admin, Users, Donor login to the site.
* Unsuccessful: Due to network error or internet connectivity, Admin, users, Donors are unable to log in.
## Exception:
* Redirect the unregistered users to the register page.
# Tittle:Donor details information
## Actor:Admin,User 
# Scenario:
* Admin can view the Donor details information page.
* User can view theDonor details informationpage.
## Exception:
* Loading too many donors can cause server traffic.
## Precondition:
* Admin have a device with internet connectivity
* Users have a device with internet connectivity
## Postcondition:
* Successful: Admin, Users can view the page. Admin can modify the page remotely.
* Unsuccessful: Due to network error or internet connectivity, Admin, users are unable to log in.
## Exception:
* Stay in the same page if possible.
# Tittle: Stock Details
## Actor:Admin,User
## Scenario:
* Admin can view the stock details page.
* User can view the stock details page.
## Exception:
* Admin can modify the stock details page.
## Precondition:
* Admin has a device with internet connectivity and needs to log in first.
* Users have a device with internet connectivity& need to log in first.
## Postcondition: 
* Successful: Admin, Users can view the page. Admin can modify the page remotely.
* Unsuccessful: Due to network error or internet connectivity, Admin, users are unable to log in.
## Exception:  
* Handling frequent data requests can slow down the server.
# Tittle: Special Covid-19 Services
## Actor: Admin, User
## Scenario:
* Admin can view the Special Covid-19 Services page.
* Users can view the special Covid-19 Services page.
* User can view the services and purchase products.
## Exception:
* Admin can modify the stock details page.
## Precondition:
* Users have a device with internet connectivity.
* Users are familiar with web browsing.
* Users are registered.
* Users are logged in.
## Postcondition:
* Successful: Users can purchase the products.
* Unsuccessful: Due to network error or heavy traffic, users can’t contact the service providers. Users can get an error message asking to try again in some time.
## Exception:
* Stay in the same page if possible.
# Tittle: Contact Us
## Actor:Admin,User, Donor
## Scenario:
* Users/Donors has put his/her name, Email address, Phone number, to request emergency services through massage with the admin.
* Users/Donors has to select which service he/she needed (Blood).➢Admin can see the message and reply to them.
## Exception:
* Handling too many user requests at the same time can slow down the server.
## Precondition:
* Users/Donors have a device with internet connectivity.
* Users/Donors are familiar with web browsing.
* Users/Donors are registered.
* Users/Donors are logged in.
* Users/Donors have the service providers' contact numbers.
## Postcondition:
* Successful: Users can get emergency services.
* Unsuccessful: Due to network error or heavy traffic, users can’t contact the service providers.
## Exception:
* Stay in the same page if possible.
# Tittle: Payment Gateway
## Actor:Admin,User
## Scenario:
* Admin can view the payment Gateway page.
* User can view thePayment Gatewaypage.
## Exception:
* Handling too many user requests at the same time can slow down the server.
## Precondition:
* Admin/User have a device with internet connectivity.
* Wrong input can redirect to the login page.
## Postcondition:
* Successful: Users can make payments.
* Unsuccessful: Due to network error or heavy traffic, users can’t pay.
## Exception:
* Stay on the same page if possible.
